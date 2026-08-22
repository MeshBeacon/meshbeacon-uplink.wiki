# Duck Roles and the CDP Library

The full ClusterDuck Protocol C++ library is vendored under
[clusterduck/src](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/clusterduck/src)
rather than pulled in as an external dependency, so that the gateway can
extend/adapt it (e.g. swap in the SX1302 HAL as the radio backend, add
protobuf payload decoding, add the MQTT bridge) without forking a separate
upstream project.

## 1. `Duck<RadioType>` — shared base class

[`Duck.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/Ducks/Duck.h)
is a class template parameterized on the radio implementation
(`RadioType = DuckLoRa` by default — see [ClusterDuck Bridge](ClusterDuck-Bridge)
for how `DuckLoRa` is backed by the SX1302 HAL in this repo). It provides the
behavior common to every Duck role:

* **`main()`** — the per-loop-iteration entry point: services radio interrupt
  flags, checks free memory, and either handles a received packet (if the
  router's network state is `PUBLIC`) or drives network-join logic
  (`attemptNetworkJoin()`), automatically forming a new CDP network after
  `NET_JOIN_DELAY * 5 + 5000` ms (~80 s) if none is found. `DetectorDuck`
  bypasses this entirely and jumps straight to `PUBLIC`.
* **`sendData(topic, data, targetDevice = PAPADUCK_DUID)`** (string or byte
  buffer overloads) — the public API used to originate application traffic:
  1. Rejects reserved topics (`< reservedTopic::max_reserved`).
  2. Builds a `CdpPacket` addressed to `targetDevice`.
  3. Looks up a route via `router.getBestNextHop()`. If a route exists (or
     the destination is the PapaDuck/broadcast address), assigns a unique
     message ID via the Bloom filter and transmits.
  4. Otherwise, throttled to at most once per 30 s, emits a route request
     (`RREQ`) via `RouteJSON` to discover a path to the destination.
* **`handleReceivedPacket()`** — pure virtual; each role below implements its
  own forwarding/consumption policy.

## 2. `PapaDuck` — the gateway role

[`PapaDuck.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/Ducks/PapaDuck.h)
is what `clusterduckd` instantiates (`PapaDuck hub("PAPADUCK");` in
[Init.cpp](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/Init.cpp)).
Differences from a stock CDP PapaDuck:

* **`begin()`** is a public wrapper around `setupLoRaRadio()` that, on
  success, immediately forces `router.setNetworkState(NetworkState::PUBLIC)`
  — a gateway is always the network's anchor, so it never runs the
  join/search FSM that other roles do.
* **`processPackets()`** replaces the base `main()` entirely: it is a
  simplified loop (no network-join logic) that drains packets from
  `cdp_bridge::has_uplink_packet()` / the bridge's uplink queue (see
  [ClusterDuck Bridge](ClusterDuck-Bridge)), and for each new (non-duplicate)
  packet invokes the registered `rxDoneCallback` — `handleDuckData()` in
  `Init.cpp`, which converts the packet to JSON and publishes it to MQTT.
* `getType()` returns `DuckType::PAPA`.

## 3. `MamaDuck` — mesh relay + sensor node

[`MamaDuck.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/Ducks/MamaDuck.h)
implements `handleReceivedPacket()`:

1. Reads the received `CdpPacket` from the radio.
2. If `dduid == BROADCAST_DUID`, relays to all neighbors (`ifBroadcast`).
3. Else if `dduid == this->duid` (packet addressed to this Duck), handles it
   locally (`ifNotBroadcast(rxPacket, err)`).
4. Else (addressed elsewhere), still relays it onward
   (`ifNotBroadcast(rxPacket, err, true)`), participating in multi-hop
   forwarding.

`MamaDuck` is a full mesh participant: it originates sensor data itself,
forwards traffic on behalf of other Ducks, and participates in `RREQ`/`RREP`
route discovery.

## 4. `DuckLink` — leaf relay

[`DuckLink.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/Ducks/DuckLink.h)
follows the same broadcast/direct/relay logic as `MamaDuck`, but is intended
as a lighter-weight relay-only node (no onboard sensors). After handling a
packet it also inserts the message ID into the Bloom filter
(`router.getFilter().bloom_add(...)`) to prevent re-relaying the same
message.

## 5. `DetectorDuck` — signal mapping node

[`DetectorDuck.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/Ducks/DetectorDuck.h)
is a specialized role used for RF site-survey / signal-strength mapping:

* Bypasses the network-join FSM entirely (`main()` sets state to `PUBLIC`
  immediately — see `Duck::main()` above).
* On receiving a `pong` (topic `0x02`) reply to one of its own `ping`
  probes, invokes a registered `rssiCallback` with the current RSSI reading
  (`this->duckRadio.getRSSI()`), letting an operator correlate RSSI with
  physical location.

## 6. CDP configuration (`CDP.h` / `cdpcfg.h`)

[`CDP.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/CDP.h)
is the CDP library's public umbrella header: it pulls in
[`include/cdpcfg.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/include/cdpcfg.h)
(board/feature defaults), all four Duck role headers, `CdpPacket`,
`MemoryFree`, `DuckError`, and `DuckLogger`, and emits a `#pragma message`
banner at compile time reporting the CDP version and `CDP_BOARD_NAME`
(hardcoded to `"Linux"` for this gateway build, versus an embedded board name
on Duck firmware).

An external board definition can be supplied via `CDP_EXTERNAL_BOARD`
(`#include "cdp_external_board.h"`), a hook not exercised by the gateway
build but kept for parity with the upstream CDP library structure.
