# MeshBeacon Uplink wiki

**MeshBeacon Uplink** is the gateway software for a Semtech Corecell SX1302 LoRa
concentrator acting as the **sink (PapaDuck / "SuperDuck")** for a
[ClusterDuck Protocol](https://github.com/Call-for-Code/ClusterDuckProtocol)
(CDP) mesh network. MamaDucks and DuckLinks in the field relay sensor and
message traffic over LoRa; this gateway receives every hop that reaches it,
de-duplicates and routes the packets, and bridges them out to an MQTT broker
for consumption by a hub/dashboard.

This wiki documents the repository's implementation of the ClusterDuck
Protocol on top of Semtech's SX1302 CoreCell HAL, in depth — from the wire
protocol up through the gateway daemon, MQTT bridge, and build/deployment
process.

## Start here

* **[Architecture](Architecture)** — system overview, data flow, threads, and how the pieces fit together.
* **[Build and Installation](Build-and-Installation)** — compiling, cross-compiling, installing, and running.

## The ClusterDuck Protocol (CDP) gateway — `clusterduckd`

* **[clusterduckd Daemon](clusterduckd-Daemon)** — the daemon's threads, packet flow, GPS/JIT TX scheduling, and MQTT plumbing.
* **[CDP Protocol and Packet Format](CDP-Protocol-and-Packet-Format)** — the `CdpPacket` wire format, topics, and Duck types.
* **[Duck Roles and the CDP Library](Duck-Roles-and-CDP-Library)** — `PapaDuck`, `MamaDuck`, `DuckLink`, `DetectorDuck`, and the shared `Duck` base class vendored under `clusterduck/src`.
* **[Routing and Deduplication](Routing-and-Deduplication)** — `DuckRouter`, the two-phase Bloom filter, neighbor scoring, and RREQ/RREP route discovery.
* **[ClusterDuck Bridge](ClusterDuck-Bridge)** — the thread-safe C/C++ bridge between the SX1302 HAL and the CDP stack.
* **[Duck Payloads and Encryption Topics](Duck-Payloads-and-Encryption-Topics)** — the shared protobuf schema for GPS/SOS/health/status/chat payloads, and how the gateway handles the encrypted/sealed CDP topics.
* **[MQTT Integration](MQTT-Integration)** — topics, message formats, downlink commands, TLS, and offline queueing/reconnection behavior.
* **[Configuration Reference](Configuration-Reference)** — the `global_conf.json` format (`SX130x_conf`, `gateway_conf`, `mqtt_conf`) and the shipped region files.

## Other gateway personalities on the same hardware

* **[Legacy Packet Forwarder](Legacy-Packet-Forwarder)** — the original Semtech `lora_pkt_fwd` LoRaWAN uplink, kept for non-CDP use.

## Foundations

* **[libloragw HAL](libloragw-HAL)** — the SX1302 concentrator driver shared by every daemon/utility in this repo.
* **[Supported Hardware](Supported-Hardware)** — the concentrator chipset and gateway platforms this repository targets, including the Milesight UG56 and the official Semtech Corecell evaluation board + Raspberry Pi.
* **[Helper Utilities and Hardware](Helper-Utilities-and-Hardware)** — bring-up tools (`util_boot`, `util_chip_id`, `util_net_downlink`, `util_spectral_scan`).
* **[Continuous Integration and Releases](Continuous-Integration-and-Releases)** — the `v*`-tag release pipeline that cross-compiles `clusterduckd` for arm64 and mipsel.
