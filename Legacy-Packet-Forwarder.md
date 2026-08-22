# Legacy Packet Forwarder

[`packet_forwarder`](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/packet_forwarder)
builds `lora_pkt_fwd`, the original Semtech reference LoRaWAN packet
forwarder. It is kept in this repository for non-CDP use — e.g. running the
same SX1302 concentrator as a plain LoRaWAN gateway against a Network
Server — and shares its HAL, JIT queue, and most of its configuration
schema with `clusterduckd` (see [Architecture](Architecture) and
[libloragw HAL](libloragw-HAL)).

## 1. System schematic

```
   ((( Y )))
       |
   +---|---------------------------+        xxxxxxxxxxxx          +--------+
   | +-+------------+     +------+ |       xx          xx          |        |
   | | Concentrator |<--->| Host |<--------xx Internet /xx-------->| Server |
   | +--------------+ SPI +------+ |       xx  Intranet xx          |        |
   |    ^                    ^     |       xxxxxxxxxxxxxx          +--------+
   |    | PPS  +-------+ NMEA|     |
   |    +------|  GPS  |-----+     |
   |           +-------+           |
   |            Gateway            |
   +--------------------------------+
```

`lora_pkt_fwd` runs on the **Host**, drives the **Concentrator** through the
HAL (SPI or USB), and speaks a lightweight UDP protocol upstream to a
**Server** (documented in full in
[packet_forwarder/PROTOCOL.md](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/packet_forwarder/PROTOCOL.md)).
An optional GPS receiver provides PPS timing and NMEA location data, used
for beacon scheduling and packet timestamping.

## 2. Gateway-to-server protocol (v1.3)

The protocol is intentionally minimal — no authentication, no delivery
guarantees — appropriate for private/trusted networks or demonstration use:

* **Upstream (`PUSH_DATA`)** — sent whenever 1-N RF packets are received;
  carries a random token, the gateway MAC/EUI, and a JSON payload. The
  server replies with `PUSH_ACK` (same token) purely for network-quality
  assessment — there's no retry on loss.
* **Keepalive (`PULL_DATA`)** — sent periodically (`keepalive_interval`,
  see [Configuration Reference](Configuration-Reference#2-gateway_conf--daemon-level-settings))
  so the server can push datagrams back through any NAT/firewall; answered
  with `PULL_ACK`.
* **Downlink (`PULL_RESP`)** — server-initiated, carries a JSON `txpk`
  object describing a packet to transmit; the gateway schedules it via the
  JIT queue and does not acknowledge over UDP (the eventual TX success/
  failure is reported upstream in the next `PUSH_DATA`'s `stat` object
  instead).

## 3. Dependencies

Uses the [Parson](https://github.com/kgabis/parson) JSON library (vendored
under `libtools/`, same as `clusterduckd`) for parsing `global_conf.json`
and building/parsing the upstream/downstream JSON payloads.

## 4. Usage

```console
./lora_pkt_fwd -c global_conf.json
```

Configuration uses the same `SX130x_conf` / `gateway_conf` / `debug_conf`
sections as `clusterduckd` — see
[Configuration Reference](Configuration-Reference) — but does not read
`mqtt_conf` since it has no MQTT bridge. Pick one of the shipped
region/interface files (e.g. `global_conf.json.sx1250.EU868`) as a starting
point.

## 5. JIT downlink scheduling

Both `lora_pkt_fwd` and `clusterduckd` share the same "Just-In-Time" TX
queue implementation
([jitqueue.c](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/jitqueue.c)/`.h`),
which holds pending downlink packets sorted by scheduled transmission time
and accounts for the concentrator's antenna/duty-cycle constraints,
resolving conflicts (e.g. a beacon and a data downlink colliding) before
handing each packet to `lgw_send` at the right moment. In `lora_pkt_fwd`
this queue is fed by `PULL_RESP` downlinks from the network server; in
`clusterduckd` it's fed by the CDP bridge's downlink path instead (see
[ClusterDuck Bridge](ClusterDuck-Bridge)).
