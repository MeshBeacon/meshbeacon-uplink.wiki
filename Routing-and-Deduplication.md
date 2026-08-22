# Routing and Deduplication

`clusterduckd` routes and de-duplicates mesh traffic the same way any CDP
node does, using `DuckRouter` — see
[routing/DuckRouter.h](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/routing/DuckRouter.h) /
[.cpp](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/routing/DuckRouter.cpp).

## 1. Routing table

The routing table is a hash map keyed on **destination device UID** (`Duid`),
where each key maps to a `std::list<Neighbor>` — one entry per observed
next-hop path to that destination:

```
routingTable:
  "MAMA_A" -> [ Neighbor(nextHop=LINK_1, score=90, lastSeen=T),
                Neighbor(nextHop=LINK_2, score=72, lastSeen=T-30s) ]
  "MAMA_B" -> [ Neighbor(nextHop=MAMA_A, score=85, lastSeen=T) ]
  ...
```

* **`insertIntoRoutingTable(deviceID, nextHop, signalInfo)`** — evicts stale
  entries first (see below), then either creates a new destination key or,
  for an existing one, removes any older record for the *same* next-hop
  before appending the fresh one — this keeps alternative paths via
  different next-hops while avoiding duplicate entries for one next-hop.
* **`getBestNextHop(targetDeviceId)`** — sorts the neighbor list for the
  destination by descending `SignalScore` and returns the best candidate's
  device ID, or `std::nullopt` if the destination isn't known.

### `Neighbor` / `SignalScore`

[`Neighbor.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/routing/Neighbor.h)
wraps a next-hop candidate: `DeviceId`, `routingScore` (from `SignalScore`),
`lastSeen` timestamp, `snr`, `rssi`, `freq_hz`, and `sf` — the latter two
letting the router account for which channel/spreading-factor the neighbor
was heard on. [`SignalScore.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/routing/SignalScore.h)
is the raw input struct (`rssi`, `snr`, a derived `signalScore`, `freq_hz`,
`sf`) computed from each received packet's radio metadata.

## 2. TTL-based eviction

Rather than an arbitrary fixed-size cap (the original design,
`CullRoutingTable(maxSize=3)`, discarded routes once a 3-entry limit was hit
regardless of age or quality), `evictStaleEntries(ttl_ms = 300000)` (default
5 minutes) is called from every `insertIntoRoutingTable()`, and removes any
`Neighbor` whose `lastSeen` age exceeds the TTL. Destinations left with no
remaining records are dropped entirely. Because eviction piggybacks on
every insert, the table stays bounded without a dedicated background thread
or timer.

Tuning guidance (from the source comments):

* **Dense/high-traffic networks** — lower the TTL (e.g. 60 000 ms) to keep
  only recently active routes.
* **Sparse/low-duty-cycle networks** — raise the TTL (e.g. 600 000 ms) to
  retain routes across long quiet periods.

## 3. Network-state FSM

```
 SEARCHING ──── network found ───► PUBLIC
 PUBLIC    ──── signal lost   ───► SEARCHING
 PUBLIC    ──── explicit disc ───► DISCONNECTED
 DISCONNECTED ─ retry         ───► SEARCHING
```

| State | Meaning |
|---|---|
| `SEARCHING` | No CDP network found yet; broadcasting `RREQ` probes. |
| `PUBLIC` | Joined a CDP network; normal packet forwarding. |
| `DISCONNECTED` | Explicitly disconnected; not attempting to rejoin. |

`setNetworkState()` only acts on an actual state change and delegates to
`networkTransition()`, which logs the transition (`[ROUTER] Public network
joined.` / `[ROUTER] Successfully disconnected from CDP network.`). As noted
in [Duck Roles](Duck-Roles-and-CDP-Library), `PapaDuck::begin()` forces
`PUBLIC` immediately — the gateway never runs the `SEARCHING` phase.

## 4. Deduplication: two-phase Bloom filter

[`bloomfilter.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/routing/bloomfilter.h) /
`.cpp` implement a **two-phase Bloom filter** used to recognize
already-seen `MUID`s (message IDs) so a Duck doesn't re-relay the same
message endlessly around the mesh:

* Default parameters: `DEFAULT_NUM_SECTORS` = 312, `DEFAULT_NUM_HASH_FUNCS` =
  2, `DEFAULT_BITS_PER_SECTOR` = 32, `DEFAULT_MAX_MESSAGES` = 100.
* Two underlying bit arrays (`filter1`, `filter2`) are kept, with
  `activeFilter` tracking which one is currently being written to. Once the
  active filter has recorded `maxMsgs` messages, the *other* filter becomes
  active and is cleared — this "aging out" of old entries in phases avoids
  the false-positive rate climbing unboundedly the way a single
  never-cleared Bloom filter would, without needing to track exact set
  membership.
* **`bloom_check(msg, msgSize)`** — returns 1 if the message *may* have been
  seen before (checked across both filters), 0 if it is definitely new.
* **`bloom_add(msg, msgSize)`** — marks a message as seen (writes to the
  active filter, hashed `numHashes` times with per-hash seeds via
  `djb2Hash`).
* **`assignUniqueMessageId(CdpPacket&)`** — generates a fresh `MUID` for an
  outbound packet and adds it to the filter so the packet isn't treated as a
  duplicate of itself if it loops back.

Every Duck role's `handleReceivedPacket()` consults the filter before
relaying/consuming a packet, and adds the packet's `MUID` afterward.

## 5. Route discovery: `RouteJSON` (RREQ/RREP)

[`RouteJSON.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/routing/RouteJSON.h)
implements route-request/route-reply payloads as JSON (using the vendored
`ArduinoJson` library — see [utils/ArduinoJson.h](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/utils/ArduinoJson.h)),
carried as the `DATA` section of `rreq`/`rrep` packets:

```json
{"origin": "<hex duid>", "destination": "<hex duid>", "path": ["<hex duid>", ...]}
```

* Constructing with `(targetDevice, sourceDevice)` builds a fresh RREQ
  document.
* Constructing with a received packet's raw `DATA` bytes deserializes an
  existing RREQ/RREP and exposes `getOrigin()`, `getDestination()`, and
  `getPath()` (the accumulated hop list).
* `addToPath(duid)` appends the current node's UID as the packet is relayed,
  building up the discovered path hop-by-hop.
* `convertReqToRep()` flips a received RREQ into the corresponding RREP once
  the destination is reached, to be routed back along the recorded path.

On the gateway side, `Init.cpp`'s `processMessageFromDucks()` specifically
detects `rreq`/`rrep` topics and republishes the parsed `origin`,
`destination`, and `path` array as structured JSON fields (rather than the
raw `Message` string) on MQTT, falling back to using the sender's device ID
as a single-element path if parsing fails.
