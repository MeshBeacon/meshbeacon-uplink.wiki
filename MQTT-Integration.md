# MQTT Integration

`clusterduckd` publishes received mesh traffic to MQTT and accepts downlink
commands over MQTT, using the Eclipse Paho MQTT C client
(`libpaho-mqtt3c`). This page covers configuration and behavior; see
[Duck Payloads and Encryption Topics](Duck-Payloads-and-Encryption-Topics)
for how payload contents are decoded, and
[clusterduckd Daemon](clusterduckd-Daemon) for the connection-resilience
implementation details.

## 1. Configuration

MQTT settings live under the `mqtt_conf` object in `global_conf.json` (see
[Configuration Reference](Configuration-Reference)):

```json
{
  "mqtt_conf": {
    "enabled": true,
    "server": "test.mosquitto.org",
    "port": 1883,
    "client_id": "papa-duck-mqtt-1",
    "username": "",
    "password": "",
    "keepalive": 60,
    "use_tls": false,
    "ca_cert_file": "",
    "topics": {
      "publish": "hub/event",
      "subscribe": "hub/command",
      "response": "hub/response"
    }
  }
}
```

| Parameter | Type | Default | Description |
|---|---|---|---|
| `enabled` | boolean | `false` | Enable/disable MQTT entirely |
| `server` | string | `""` | Broker hostname or IP |
| `port` | integer | `1883` | Broker port (`1883` plain, `8883` typical for TLS) |
| `client_id` | string | `"papa-duck-gateway-1"` | MQTT client ID — must be unique per broker |
| `username` / `password` | string | `""` | Optional broker auth |
| `topics.publish` | string | `"hub/event"` | Where the gateway publishes packets received from the mesh |
| `topics.subscribe` | string | `"hub/command"` | Where the gateway listens for downlink commands |
| `topics.response` | string | `"hub/response"` | Where the gateway publishes command acknowledgments |
| `keepalive` | integer | `60` | MQTT keepalive interval (seconds) |
| `use_tls` | boolean | `false` | Enable TLS/SSL |
| `ca_cert_file` | string | `""` | CA certificate path, required when `use_tls` is set |

If `mqtt_conf` is absent from the config file, or `enabled` is `false`, MQTT
is simply disabled — `parse_mqtt_configuration()` logs this and returns
without touching any MQTT state.

### TLS example

```json
{
  "mqtt_conf": {
    "enabled": true,
    "server": "test.mosquitto.org",
    "port": 8883,
    "use_tls": true,
    "ca_cert_file": "/etc/ssl/certs/ca-certificates.crt",
    "topics": {"publish": "hub/event", "subscribe": "hub/command", "response": "hub/response"}
  }
}
```

The Mosquitto test broker's CA certificate is available at
`https://test.mosquitto.org/ssl/mosquitto.org.crt`.

### AWS IoT Core

AWS IoT Core requires mutual TLS with client certificates, which this
`mqtt_conf` schema does not yet expose fields for — follow the
`AWS-PapaDuck` example in the upstream ClusterDuck Protocol repository for
the additional certificate wiring, using `client_id`, `topics.publish`
(e.g. `owl/device/PAPADUCK/evt`), `use_tls: true`, and
`ca_cert_file: "/etc/ssl/certs/AmazonRootCA1.pem"` as a starting point.

## 2. Published message format

Every packet the gateway accepts from the mesh (after Bloom-filter dedup) is
converted to JSON and published to `topics.publish`, matching the official
CDP PapaDuck example format:

```json
{
  "from": "hub",
  "to": "controller",
  "RE": false,
  "eventType": "status",
  "MessageID": "Z18L",
  "payload": {
    "hops": 0,
    "duckType": 2,
    "DeviceID": "MAMADUCK",
    "Message": "C:149|FM:366872"
  }
}
```

| Field | Meaning |
|---|---|
| `from` | Always `"hub"` |
| `to` | Always `"controller"` |
| `RE` | Response-expected flag |
| `eventType` | CDP topic name, from `CdpPacket::topicToString()` (or the recovered real topic for `sealed_uplink`/`encrypted_data` — see [Duck Payloads](Duck-Payloads-and-Encryption-Topics#5-encryption-topics)) |
| `MessageID` | The packet's `MUID` |
| `payload.hops` | Hop count |
| `payload.duckType` | Sender's `DuckType`: `1`=PAPA, `2`=MAMA, `3`=LINK, `4`=DETECTOR |
| `payload.DeviceID` | Sender's `SDUID` |
| `payload.Message` | Decoded/legacy-text payload content, or base64 with `payload.encoding: "base64"` if binary |
| `payload.origin` / `.destination` / `.path` | Present instead of `Message`, for `rreq`/`rrep` packets — see [Routing and Deduplication](Routing-and-Deduplication#5-route-discovery-routejson-rreqrrep) |
| `payload.transport` | Present for `sealed_uplink`/`encrypted_data` traffic — records which encrypted transport carried the recovered `eventType` |

This format matches the official ClusterDuck Protocol PapaDuck examples and
is compatible with the reference web dashboard in
`examples/Basic-Ducks/PapaDuck/web/` of the upstream CDP repo.

## 3. Downlink commands

The gateway subscribes to `topics.subscribe` (`hub/command` by default) and
expects:

```json
{"target": "BROADCAST|<DEVICEID>", "topic": 8 or 20-255, "message": "text", "encoding": "base64"}
```

* `target: "BROADCAST"` or `"ALL"` → delivered to every Duck; otherwise the
  string is used as the destination device ID (space-padded to 8 bytes).
* `topic` must be `>= 20`, **except `8`** (`encrypted_cmd`), the mechanism
  for sending an end-to-end encrypted downlink command — see
  [Duck Payloads and Encryption Topics](Duck-Payloads-and-Encryption-Topics#5-encryption-topics).
  Topics `0`–`19` other than `8` are rejected (reserved CDP protocol use).
* `encoding: "base64"` (optional) lets `message` carry raw binary
  (e.g. a pre-encrypted `encrypted_cmd` blob) as base64 text; malformed
  base64 is rejected outright rather than risking corrupt data on the air.
* Identical `(target, topic, message)` commands arriving within a 30-second
  window are suppressed, to absorb MQTT retry/at-least-once duplicates
  without re-transmitting the same downlink twice over LoRa.

Acknowledgments/errors for each command are published to `topics.response`.

## 4. Connection resilience

* **Offline queueing** — up to 100 outgoing messages are buffered in memory
  while the broker connection is down, and flushed on reconnect (oldest
  messages are not dropped as long as the queue isn't full).
* **Exponential backoff reconnection** — starts at 5 s, doubles up to a
  300 s (5 min) ceiling; a mutex ensures only one reconnect attempt runs at
  a time.
* **Adaptive health-check cadence** — the daemon checks connection health
  every 0.5 s while messages are queued (so a recovered broker drains the
  backlog quickly), and every 30 s otherwise.
