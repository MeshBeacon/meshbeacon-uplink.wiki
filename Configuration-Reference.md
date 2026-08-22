# Configuration Reference

Both `clusterduckd` and the legacy packet forwarder read the same
`global_conf.json` file format, parsed section-by-section from named JSON
objects at the file's root. Shipped examples live at the root of
[clusterduck](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/clusterduck)
and [packet_forwarder](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/packet_forwarder):
`global_conf.json.sx1250.{EU868,US915,AS923,CN490}[.USB]`,
`global_conf.json.sx1255.CN490.full-duplex`, `global_conf.json.sx1257.EU868`,
and `global_conf.json.clusterduck.AS923` (a CDP-oriented example with
`mqtt_conf` populated).

## 1. `SX130x_conf` — concentrator/radio configuration

Top-level fields (see `global_conf.json.clusterduck.AS923`):

| Field | Meaning |
|---|---|
| `lorawan_public` | Sync-word selection (public vs. private LoRaWAN) — inherited from the HAL, largely irrelevant to CDP but still consumed by the HAL config path |
| `com_type` | `"SPI"` or `"USB"` |
| `com_path` | Device path (`/dev/ttyACM0` for USB, `/dev/spidevX.Y` for SPI) |
| `clksrc` | Which radio provides the reference clock |
| `antenna_gain` | Antenna gain, dBi |
| `lbt_cfg` | Listen-Before-Talk config (AS923 etc.): `enable`, `rssi_target`, `chan_cfg[]` (`freq_hz`, `scan_time_us` per channel), `sx127x_rssi_offset` |
| `radio_0` / `radio_1` | Per-RF-chain config: `enable`, `type` (`SX1250`/`SX1255`/`SX1257`), `freq`, `rssi_offset`, `tx_enable`, `tx_freq_min`/`tx_freq_max`, `tx_gain_lut[]` (`rf_power`/`pa_gain`/`pwr_idx` triples) |
| `chan_multiSF_All` | `spreading_factor_enable` array (which SFs the multi-SF channels demodulate) |
| `chan_multiSF_0`..`chan_multiSF_7` | Per-channel `enable`, `radio` (0 or 1), `if` (IF offset in Hz from the radio's center frequency) |
| `chan_Lora_std` | The single standard-bandwidth LoRa channel: `enable`, `radio`, `if`, `bandwidth`, `spread_factor` |
| `chan_FSK` | The FSK channel: `enable`, `radio`, `if`, `bandwidth`, `datarate` |

## 2. `gateway_conf` — daemon-level settings

Parsed by `parse_gateway_configuration()` in
[clusterduckd.c](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/clusterduckd.c)
(all fields optional — the section itself is optional too):

| Field | Meaning |
|---|---|
| `gateway_ID` | Gateway MAC/EUI as a hex string |
| `server_address` | Legacy packet-forwarder server host/IP (LoRaWAN uplink path; not used for MQTT) |
| `serv_port_up` / `serv_port_down` | Legacy UDP ports |
| `keepalive_interval` | Legacy packet-forwarder PULL_DATA keepalive interval, seconds |
| `stat_interval` | Statistics display interval, seconds |
| `push_timeout_ms` | Legacy upstream datagram timeout |
| `forward_crc_valid` / `forward_crc_error` / `forward_crc_disabled` | Packet-filtering booleans (forward packets with valid/invalid/absent CRC) |
| `gps_tty_path` | Serial device for an attached GPS module |
| *(beacon fields)* | `beacon_period`, `beacon_freq_hz`, `beacon_freq_nb`, `beacon_freq_step`, `beacon_datarate`, `beacon_bw_hz`, `beacon_power`, `beacon_infodesc` — network-wide GPS-synchronous beacon parameters, same as the legacy packet forwarder |

These are inherited from the Semtech packet-forwarder reference design and
apply equally to `clusterduckd`, since both share the same HAL glue and JIT
TX/beacon machinery.

## 3. `mqtt_conf` — MQTT bridge configuration

See [MQTT Integration](MQTT-Integration#1-configuration) for the full field
table and examples. Parsed by `parse_mqtt_configuration()`; if the section
is missing or `enabled` is `false`, MQTT publishing is simply skipped.

## 4. `debug_conf` — debug/reference-payload configuration

Parsed by `parse_debug_configuration()`; used to configure reference payload
tracking for the packet-forwarder-style receive statistics (`nb_pkt_log`,
`nb_pkt_received_ref`) inherited from the Semtech reference design. Not
CDP-specific.

## 5. Region/interface configuration matrix

| Region | SPI file | USB file |
|---|---|---|
| EU868 | `global_conf.json.sx1250.EU868` | `global_conf.json.sx1250.EU868.USB` |
| US915 | `global_conf.json.sx1250.US915` | `global_conf.json.sx1250.US915.USB` |
| AS923 | `global_conf.json.sx1250.AS923` (CDP variant: `global_conf.json.clusterduck.AS923`) | `global_conf.json.sx1250.AS923.USB` |
| CN490 | `global_conf.json.sx1250.CN490` | `global_conf.json.sx1250.CN490.USB` |
| CN490 full-duplex | `global_conf.json.sx1255.CN490.full-duplex` | — |
| EU868 (SX1257 front-end) | `global_conf.json.sx1257.EU868` | — |

Pick the file matching your concentrator's radio front-end (SX1250 vs.
SX1255/SX1257), region, and interface (SPI vs. USB), then customize
`mqtt_conf` for your broker before running `clusterduckd -c <file>`.
