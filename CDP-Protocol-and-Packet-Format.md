# CDP Protocol and Packet Format

This page documents the ClusterDuck Protocol (CDP) wire format as implemented
in [CdpPacket.h](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/CdpPacket.h) /
[CdpPacket.cpp](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/CdpPacket.cpp).

## 1. Packet layout

Every CDP packet is at most `PACKET_LENGTH` = 256 bytes, made up of a fixed
27-byte header followed by up to 229 bytes of payload data:

```
|0       |8       |16  |20|21|22|23  |27                                   255|
|        |        |    |  |  |  |    |                                        |
+--------+--------+----+--+--+--+----+----------------------------------------+
| SDUID  | DDUID  |MUID|T |DT|HC|DCRC|                 DATA                   |
|        |        |    |  |  |  |    |            (max 229 bytes)             |
+--------+--------+----+--+--+--+----+----------------------------------------+

SDUID:     08  byte array   - Source Device Unique ID
DDUID:     08  byte array   - Destination Device Unique ID
MUID:      04  byte array   - Message Unique ID
T   :      01  byte value   - Topic (0..15 reserved for internal protocol use)
DT  :      01  byte value   - Duck Type of the sender
HC  :      01  byte value   - Hop count (times the packet has been relayed)
DCRC:      04  byte value   - CRC32 of the DATA section
DATA:      up to 229 bytes  - Payload (sensor reading, text, protobuf, ...)
```

Constants: `HEADER_LENGTH` = 27, `DUID_LENGTH` = 8, `MUID_LENGTH` = 4,
`DATA_CRC_LENGTH` = 4, `MAX_DATA_LENGTH` = `PACKET_LENGTH - HEADER_LENGTH` =
229, `MIN_PACKET_LENGTH` = `HEADER_LENGTH + 1` (header + at least 1 byte of
data), `MAX_HOPS` = 6.

`CdpPacket::prepareForSending()` serializes a packet in exactly this field
order into an internal `buffer`, computing the `DCRC` as a big-endian
`CRC32` (see [CRC32.h](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/utils/CRC32.h))
over the `DATA` section only.

### Special device IDs

* `PAPADUCK_DUID` — all-zero `Duid` (`00 00 00 00 00 00 00 00`), used to
  address "any PapaDuck" (the sink).
* `BROADCAST_DUID` — all-`0xFF` `Duid`, delivered to every Duck in the mesh.

## 2. Topics

Two enums partition the topic byte (`T`):

### `reservedTopic` (0x00–0x0F) — internal CDP protocol topics

| Value | Name | Meaning |
|---|---|---|
| `0x00` | `unused` | — |
| `0x01` | `ping` | Liveness probe |
| `0x02` | `pong` | Liveness reply (carries RSSI for `DetectorDuck`) |
| `0x04` | `ack` | Broadcast/delivery acknowledgment |
| `0x05` | `cmd` | Internal duck command (`CMD_HEALTH` / `CMD_WIFI` / `CMD_CHANNEL`) |
| `0x06` | `rreq` | Route request (mesh route discovery) |
| `0x07` | `rrep` | Route reply |
| `0x0F` | `max_reserved` | Upper bound sentinel |

Application code (`Duck::sendData()`) refuses to send on any topic
`< reservedTopic::max_reserved` — with the operational exception carved out
for `encrypted_cmd` (`0x1B`) by the gateway's MQTT command handler (see
[MQTT downlink commands](clusterduckd-Daemon#3-mqtt-downlink-command-handling)),
since that topic used to live in this reserved range historically.

### `topics` (0x10+) — application / sensor / crypto topics

| Value | Name | Meaning |
|---|---|---|
| `0x10` | `status` | Generic / non-emergency status message (may wrap a `StatusReport`, see [Duck Payloads](Duck-Payloads-and-Encryption-Topics)) |
| `0x11` | `cpm` | Captive portal message |
| `0x13` | `sensor` | Generic sensor reading |
| `0x14` | `alert` | Emergency/SOS alert (`SosAlert`) |
| `0x15` | `health` | Device health status (`HealthStatus`) |
| `0x16` | `dcmd` | Send duck command |
| `0x1B` | `encrypted_cmd` | OpenDMS → Duck downlink command, end-to-end encrypted (static-static X25519 ECDH) |
| `0x1C` | `sealed_uplink` | Duck → OpenDMS uplink, anonymously sealed to OpenDMS's pinned public key |
| `0x1D` | `identity_announce` | Broadcast/directed announcement of a Duck's long-term X25519 public key |
| `0x1E` | `encrypted_data` | Duck ↔ Duck end-to-end encrypted data (static-static ECDH session) |
| `0x1F` | `group_broadcast` | Broadcast authenticated with a deployment-wide pre-shared symmetric key |
| `0xEA` | `gps` | GPS reading (`GpsReading`) |
| `0xEF` | `mq7` | MQ-7 gas sensor |
| `0xFA` | `gp2y` | GP2Y dust sensor |
| `0xFB` | `bmp280` | BMP280 pressure/temp sensor |
| `0xFC` | `dht11` | DHT11 humidity/temp sensor |
| `0xFD` | `pir` | PIR (motion) sensor |
| `0xFE` | `bmp180` | BMP180 pressure/temp sensor |
| `0xFF` | `max_topics` | Upper bound sentinel |

Topics `22`–`26` (`0x16`–`0x1A`) are used by example sketches for
operator/mesh free-text channels and MamaDuck-to-MamaDuck chat (`MTalk`) but
are **not** part of the core `topics` enum — the gateway still knows how to
decode their protobuf payloads (see
[Duck Payloads and Encryption Topics](Duck-Payloads-and-Encryption-Topics)).

`CdpPacket::topicToString()` renders any of the above (or an unrecognized
value) to a human-readable string, used both for logging and as the
`eventType` field published to MQTT.

## 3. Duck types

[`DuckTypes.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/Ducks/DuckTypes.h)
defines the `DuckType` carried in the `DT` header field:

| Value | Type | Role |
|---|---|---|
| `0x00` | `UNKNOWN` | Unclassified |
| `0x01` | `PAPA` | PapaDuck (sink / gateway — this repo's `clusterduckd`) |
| `0x02` | `MAMA` | MamaDuck (mesh relay + sensor node) |
| `0x03` | `LINK` | DuckLink (leaf relay, no sensors) |
| `0x04` | `DETECTOR` | DetectorDuck (RSSI/signal-mapping node) |

See [Duck Roles and the CDP Library](Duck-Roles-and-CDP-Library) for how
each role behaves on receipt of a packet.

## 4. Broadcast acknowledgment payload

For `ack` (topic `0x04`) packets, the `DATA` section carries a list of
`(DUID, MUID)` pairs acknowledging previously seen messages:

```
0 1      8    12...
| |      |    |
+-+------+----+-...
|N| DUID |MUID|
+-+------+----+-...
```

`N` (1 byte) is the pair count; each pair is `DUID` (8 bytes) + `MUID`
(4 bytes). With a 229-byte data section, the maximum is
`floor((229 - 1) / 12)` = **19** pairs (`MAX_MUID_PER_ACK`).

## 5. Internal duck command payload (`cmd` topic)

```
0 1    229...
| |     |
+-+-----+-...
|N| VAL
+-+-----+-...
```

`N` (1 byte) selects the command (`CMD_HEALTH` = 0, `CMD_WIFI` = 1,
`CMD_CHANNEL` = 2); `VAL` (up to 228 bytes) is the command's argument.
