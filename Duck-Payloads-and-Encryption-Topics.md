# Duck Payloads and Encryption Topics

## 1. Why a shared protobuf schema

[`payloads/duck_payloads.proto`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/payloads/duck_payloads.proto)
is a single protobuf schema compiled **twice**:

* with the `nanopb` plugin, for the embedded Duck firmware (in the sibling
  `meshbeacon-firmware` repository), and
* with standard `protoc --cpp_out`, for this gateway
  ([`duck_payloads.pb.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/payloads/duck_payloads.pb.h) /
  `.pb.cc`, generated code checked in alongside the `.proto` source).

All coordinate/telemetry fields use fixed-point integers rather than
floats/doubles, keeping the wire format small and bit-identical across
platforms:

| Field pattern | Meaning |
|---|---|
| `lat_e7` / `lng_e7` | Degrees × 1e7 (matches typical GPS precision; fits a signed 32-bit int) |
| `alt_m` | Altitude in whole meters |
| `spd_dkmh` | Speed in km/h × 10 (one decimal place) |
| `hdg_deg` | Heading in degrees, 0–359 |

The originating Duck's ID is **not** included in any of these messages — it's
already present in the wrapping `CdpPacket` header (`sduid`), so repeating it
would be redundant.

## 2. Format marker byte

Every payload the firmware produces for the `gps`/`alert`/`status`/`health`
topics starts with a one-byte marker
([`duckpayload::Format`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/payloads/DuckPayloads.h)):

* `kLegacyText` (`0x00`) — pre-existing plain-text, comma-delimited
  `KEY:VALUE,...` payload.
* `kProtobuf` (`0x01`) — payload encoded with `duck_payloads.proto` messages.

This lets the gateway ([`Init.cpp`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/Init.cpp))
tell old and new firmware apart during a mixed-version rollout:
`duckpayload::isProtobuf(data, length)` checks the marker, and if set, the
gateway decodes the protobuf message and reconstructs the *exact same*
legacy text format downstream consumers already expect in the MQTT JSON
`payload.Message` field — so dashboards/hubs never need to change.

## 3. Messages and their legacy-text reconstruction

| Message | Topic | Decode function | Legacy text reconstruction |
|---|---|---|---|
| `GpsReading` | `gps` (`0xEA`) | `decodeGps()` | `gpsToLegacyText()` → `SRC:..,FIX:..,REASON:..,LAT:..,LNG:..,ALT:..,SPD:..,HDG:..,BATT:..` |
| `SosAlert` | `alert` (`0x14`) | `decodeSos()` | `sosToLegacyText()` → `SRC:..,LAT:..,LNG:..,ALT:..,SPD:..,HDG:..,BATT:..` (duck ID omitted — already in `sduid`) |
| `HealthStatus` | `health` (`0x15`) | `decodeHealth()` | `healthToLegacyText()` → `C:<counter>|FM:<free_memory>` |
| `StatusReport` (oneof `SosAlert` / `StatusMsg`) | `status` (`0x10`) | `decodeStatusReport()` | `statusReportToLegacyText()` dispatches to `sosToLegacyText()` or `statusMsgToLegacyText()` depending on which branch is set |
| `MTalk` | topic `26` (example-sketch only) | `decodeMTalk()` | `mtalkToLegacyText()` → `<text>[,MID:<mid>]` for a message, `[MACK:<mid>]` for an ack |
| `OpText` | topics `22`–`25` (example-sketch only) | `decodeOpText()` | used directly as `text()` |

`GpsReading` also carries `GpsSource` (`GPS_SOURCE_NONE`/`DEVICE`/`PHONE`)
and, when `has_fix == false`, a `GpsNoFixReason`
(`NO_SIGNAL`/`NO_RESPONSE`). `SosAlert` carries `SosOrigin`
(`DEVICE`/`PHONE`) recording whether the alert was triggered by the
hardware SOS button or the paired phone app.

`status` is distinct from `alert`: `alert` always carries a bare `SosAlert`
(hardware/phone SOS), while `status`'s `StatusReport` envelope can *either*
carry an SOS (phone-triggered) *or* a `StatusMsg` — a phone-composed chat/
urgency message, or the device's own "Roger" acknowledgement
(`StatusMsgSrc::STATUS_MSG_SRC_DEVICE`).

## 4. Fallback for opaque binary payloads

After protobuf decoding (or for topics with no protobuf schema at all), the
resulting `message` string may still be an opaque binary blob — e.g. a
`sealed_uplink`/`encrypted_data` ciphertext, or an `identity_announce` raw
public key. `Init.cpp`'s `processMessageFromDucks()` checks
`is_safe_json_text()` before embedding it as JSON; if the bytes aren't safe
printable text, it base64-encodes them via
[`safe_base64.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/utils/safe_base64.h)
and sets `payload.encoding = "base64"` alongside `payload.Message` so
consumers know to decode it.

## 5. Encryption topics

The actual X25519/AES cryptography for these topics lives in the Duck
firmware (`meshbeacon-firmware`'s `Duck::sendSealedData()` /
`sendEncryptedData()` and `duckcrypto::` service), not in this gateway
repository — `clusterduckd` never holds a private key and cannot decrypt
these payloads itself. What it *does* do:

* **`sealed_uplink` (`0x1C`) / `encrypted_data` (`0x1E`)** — per the CDP
  firmware convention, the first byte of the `DATA` section is a cleartext,
  AAD-authenticated **real topic byte** (what the payload would have been
  sent as, had it not been encrypted), followed by
  `ephemeralPublicKey || nonce || ciphertext || tag` (`sealed_uplink`) or
  `nonce || ciphertext || tag` (`encrypted_data`). `Init.cpp` recovers that
  real topic into the published `eventType` and records which transport it
  arrived on in `payload.transport` (set to the CDP topic name,
  `"sealed_uplink"` or `"encrypted_data"`) — this is exactly what an
  external decryption service (e.g. OpenDMS's `ProcessMqttMessage.php`)
  needs to rebuild the AAD and choose between `unsealFromDuck()` and
  `decryptFromDuck()`. Without this recovery step, every encrypted uplink —
  including an encrypted SOS — would surface with a generic
  `eventType` and no way to know which decryption path applies.
* **`encrypted_cmd` (`0x1B`)** — the downlink counterpart: an operator sends
  an end-to-end encrypted command *to* a Duck through MQTT (see
  [MQTT Integration](MQTT-Integration#3-downlink-commands)); the gateway just
  relays the ciphertext bytes over LoRa unmodified.
* **`identity_announce` (`0x1D`)** — broadcast/directed announcement of a
  Duck's long-term X25519 public key (trust-on-first-use per source device
  ID), needed by peers before they can use `encrypted_data`. The gateway
  forwards the raw key bytes (base64-encoded in the JSON, per the opaque-blob
  fallback above) without interpreting them.
* **`group_broadcast` (`0x1F`)** — broadcast authenticated with a
  deployment-wide pre-shared symmetric key. Ducks without that key configured
  still relay it blindly (as does the gateway) so it can propagate to peers
  that do have it.

Encryption/decryption itself happens in the Duck firmware (or an external
service like OpenDMS), not in this gateway repository — see
[CDP Protocol and Packet Format](CDP-Protocol-and-Packet-Format#2-topics)
for the full topic table these values belong to.
