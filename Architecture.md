# Architecture

## 1. Where this project came from

MeshBeacon Uplink started as a fork of Semtech's reference SX1302 CoreCell HAL
(`libloragw`) and LoRaWAN packet forwarder (`packet_forwarder`). The HAL is
unchanged in spirit — it still just drives the SX1302 baseband chip and its
SX1250/SX125x/SX1261 radio front-ends over SPI or USB — but two new daemons
were built directly on top of it:

* **`clusterduckd`** ([clusterduck/src](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/clusterduck/src)) — a PapaDuck that speaks the
  [ClusterDuck Protocol](https://github.com/Call-for-Code/ClusterDuckProtocol)
  directly against the HAL. This is the primary purpose of the repository.
* **`meshbridge`** ([meshtastic](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/meshtastic)) — bridges the same concentrator to a
  [Meshtastic](https://meshtastic.org/) mesh via `meshtasticd`, as an
  alternative (or complementary) personality for the hardware.

The original `lora_pkt_fwd` LoRaWAN forwarder is retained for anyone who still
needs a plain LoRaWAN Network Server uplink, but it is no longer the primary
use case.

## 2. High-level data flow (ClusterDuck path)

```
        MamaDuck            MamaDuck            DuckLink
       (field node)         (field node)        (field node)
             \                   |                   /
              \                  |                  /
               \_________________|_________________/
                                 LoRa
                                  |
                                  v
  +------------------------------------------------------------+
  |                    MeshBeacon Uplink gateway                |
  |                                                              |
  |   +--------------+   USB/SPI   +--------------------------+ |
  |   | SX1302        |<---------->| libloragw (HAL)          | |
  |   | Corecell      |            +-----------+--------------+ |
  |   | concentrator  |                        |                |
  |   +--------------+                         v                |
  |                              +--------------------------+    |
  |                              |  clusterduckd            |    |
  |                              |  - PapaDuck / CDP stack   |    |
  |                              |  - DuckRouter + bloom      |    |
  |                              |    filter de-dup           |    |
  |                              |  - ClusterDuckBridge       |    |
  |                              +-------------+--------------+    |
  |                                            | MQTT               |
  +--------------------------------------------|--------------------+
                                                v
                                    hub/event, hub/command,
                                     hub/response topics
                                                |
                                                v
                                        MQTT broker / dashboard
```

`meshbridge` can run against the same concentrator in place of, or alongside,
`clusterduckd` when the mesh is Meshtastic-based instead of CDP-based. It is
a separate gateway personality built from
[meshtastic/](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/meshtastic)
and is outside the scope of this wiki, which documents the CDP
(`clusterduckd`) implementation.

## 3. Process/thread layout inside `clusterduckd`

`clusterduckd` is a single POSIX process built from a mix of C (the HAL glue,
inherited from the packet forwarder) and C++ (the CDP protocol library). It
spawns several `pthread`s, most of them inherited almost verbatim from the
Semtech packet-forwarder threading model, plus one new thread for CDP:

| Thread | Role |
|---|---|
| `thread_up` | Polls `lgw_receive()` for inbound radio packets, extracts per-packet radio metadata (RSSI, SNR, frequency, timestamp, SF, bandwidth, coderate), and calls `cdp_bridge_handle_uplink()` to hand each packet to the CDP stack. Also builds/holds the legacy status-report JSON blob. |
| `thread_down` | Pops queued downlink packets from the bridge (`cdp_bridge_pop_downlink()`) — i.e. mesh commands the CDP stack wants transmitted — and schedules them into the Just-In-Time TX queue. |
| `thread_jit` | Services the JIT queue (`jitqueue.c`) and calls `lgw_send()` at the right time for each queued TX (downlinks and the periodic network beacon). |
| `thread_duck` | Drives the CDP stack itself: calls `hub_run_loop()` (→ `PapaDuck::processPackets()`) every 100 ms, and performs periodic MQTT health checks/reconnection and queued-message flushing. |
| `thread_gps` | Reads NMEA sentences from the GPS TTY (if configured) and updates the GPS time/coordinate reference used for beacon timestamping. |
| `thread_valid` | Validates GPS-derived timing (XTAL correction) using reference packets. |
| `thread_spectral_scan` | Optional: drives the auxiliary SX1261 radio to perform periodic spectral scans, if enabled in `global_conf.json`. |

`mx_concent` (a `PTHREAD_PRIO_INHERIT` mutex) serializes all access to the
concentrator across these threads, which matters most on SPI-connected
boards where the host CPU itself must service the SX1302 RX FIFO in time.

The bridge between the C threads above and the C++ CDP stack is
[`ClusterDuckBridge`](ClusterDuck-Bridge) — a small, thread-safe
producer/consumer layer with its own internal queues and mutexes, so neither
side has to know about the other's threading model.

## 4. Component map

```
clusterduck/src/
├── clusterduckd.c          # C entry point: config parsing, HAL glue, threads, MQTT
├── Init.cpp                # Wires the CDP PapaDuck up, converts CdpPacket -> JSON -> MQTT
├── CDP.h / CdpPacket.{h,cpp}  # CDP public header + wire packet format
├── Ducks/                  # PapaDuck, MamaDuck, DuckLink, DetectorDuck, Duck base class
├── routing/                # DuckRouter, Bloom filter, Neighbor/SignalScore, RouteJSON (RREQ/RREP)
├── bridge/                 # ClusterDuckBridge: C/C++ uplink & downlink queues
├── payloads/                # duck_payloads.proto + generated code + decode helpers
├── radio/                  # DuckLoRa: CDP's radio abstraction, backed by the SX1302 HAL here
├── utils/                  # DuckLogger, DuckError, CRC32, safe_base64, ArduinoJson (vendored), MemoryFree
└── include/cdpcfg.h         # CDP compile-time configuration (board defaults, feature flags)
```

See the individual pages linked from the [Home](Home) page for details on
each of these subsystems.

## 5. Region/radio configuration

Both `clusterduckd` and the legacy packet forwarder are driven by the same
`global_conf.json` schema (see [Configuration Reference](Configuration-Reference)).
Region- and interface-specific example files ship at the root of
[clusterduck](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/clusterduck)
and [packet_forwarder](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/packet_forwarder):
EU868, US915, AS923, CN490 (including a full-duplex CN490 variant), on both
SPI and USB interfaces.
