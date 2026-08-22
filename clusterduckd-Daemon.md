# clusterduckd Daemon

`clusterduckd` (source in [clusterduck/src](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/clusterduck/src),
entry point [clusterduckd.c](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/clusterduckd.c))
is a "SuperDuck": a PapaDuck that talks to the SX1302 HAL directly instead of
running on Duck-native embedded hardware. This page describes its runtime
behavior; for the wire protocol and CDP library itself, see
[CDP Protocol and Packet Format](CDP-Protocol-and-Packet-Format) and
[Duck Roles and the CDP Library](Duck-Roles-and-CDP-Library).

## 1. Startup sequence

1. Parse command-line options (`-c <conf.json>`, `-u` for USB, `-d <path>`
   for the com device, etc.) and the four configuration sections read from
   `global_conf.json` (see [Configuration Reference](Configuration-Reference)):
   `SX130x_conf`, `gateway_conf`, `mqtt_conf`, and `debug_conf`.
2. Connect to the concentrator (`lgw_connect`), apply the parsed board / RF
   chain / IF chain / TX gain LUT configuration, then `lgw_start()`.
3. Initialize the MQTT client (if `mqtt_conf.enabled`) and connect to the
   configured broker, subscribing to the command topic.
4. Call `hub_init_and_setup()` ([Init.cpp](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/Init.cpp)),
   which constructs the global `PapaDuck hub("PAPADUCK")` object, calls
   `hub.begin()` (sets up the CDP radio abstraction and immediately forces
   the router's network state to `PUBLIC` — a PapaDuck never needs to search
   for or join a network), and registers `handleDuckData()` as the receive
   callback.
5. Spawn the worker threads (see below) and block in the main thread on
   `sigaction`-installed signal handlers until `SIGINT`/`SIGTERM`/`SIGQUIT`.

## 2. Threads

| Thread | Defined at (approx.) | Purpose |
|---|---|---|
| `thread_up` | `clusterduckd.c:2480` | RX path: fetch packets from the concentrator, extract radio metadata, push to the CDP stack. |
| `thread_down` | `clusterduckd.c:2691` | TX path: pull queued mesh downlinks from the bridge, hand to the JIT queue. |
| `thread_jit` | `clusterduckd.c:3162` | Drains the Just-In-Time TX queue and calls `lgw_send()` at the scheduled time; also handles the periodic network beacon. |
| `thread_gps` | `clusterduckd.c:3308` | Parses NMEA from the configured GPS TTY; updates the GPS time reference. |
| `thread_valid` | `clusterduckd.c:3407` | Cross-checks/validates XTAL correction using reference payloads. |
| `thread_spectral_scan` | `clusterduckd.c:3492` | Optional SX1261-based spectral scan, if enabled in config. |
| `thread_duck` | `clusterduckd.c:3608` | Drives `hub_run_loop()` (CDP processing) and MQTT reconnection/queue-flush housekeeping. |

All access to the concentrator is serialized through `mx_concent`, a mutex
initialized with the `PTHREAD_PRIO_INHERIT` protocol so that a low-priority
thread briefly holding it inherits `thread_up`'s priority rather than
blocking the time-critical RX fetch indefinitely — this matters most on
SPI-connected concentrators, where the host CPU (not a dedicated MCU as on
USB boards) has to service the SX1302 RX FIFO in time while several other
threads also contend for the mutex.

### `thread_up` (uplink / RX)

For every packet returned by `lgw_receive()`:

1. Extracts `rssic`, `snr`, `freq_hz`, `count_us` (timestamp), `if_chain`,
   `bandwidth`, `datarate` (SF), `coderate`, `payload`, `size`.
2. Rejects packets with `size == 0` or `size > 255` (CDP's `PACKET_LENGTH` is
   256 bytes).
3. Calls `cdp_bridge_handle_uplink(payload, size, rssi, snr, freq_hz, tmst,
   rf_chain, bandwidth_hz, datarate_sf, coderate)` — see
   [ClusterDuck Bridge](ClusterDuck-Bridge) — which invokes the registered
   CDP receive callback (ultimately `PapaDuck::processPackets()` →
   `handleDuckData()` → `Init.cpp`'s `processMessageFromDucks()`).
4. Also maintains the inherited packet-forwarder statistics counters
   (`meas_nb_rx_rcv`, `nb_pkt_log[CH][SF]`, etc.) and the JSON status report,
   for parity with the legacy packet forwarder's diagnostics.

A single `lgw_receive()` failure only logs a warning and retries; the daemon
only calls `exit()` after `MAX_CONSECUTIVE_RX_ERRORS` (10) consecutive
failures, since a transient SPI/HAL glitch shouldn't kill a daemon that has
no automatic-restart supervision.

### `thread_down` / `thread_jit` (downlink / TX)

`thread_down` pops packets queued by the CDP stack via
`cdp_bridge_pop_downlink()` (mesh commands the gateway wants to transmit,
e.g. relayed RREQ/RREP or an operator's MQTT-originated command) and
schedules them into `jit_queue[LGW_RF_CHAIN_NB]` (see
[jitqueue.c](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/jitqueue.c),
shared with the legacy packet forwarder). `thread_jit` is the only thread
that actually calls `lgw_send()`, at the timestamp scheduled for each queued
entry — this "Just-In-Time" design avoids collisions between multiple TX
requests and the periodic beacon.

### `thread_duck` (CDP main loop)

Sleeps 1 s on startup (letting other threads finish initializing), then
loops at 100 ms intervals:

1. Calls `hub_run_loop()` → `PapaDuck::processPackets()`, which drains any
   uplink packet queued by the bridge, wraps it in a `CdpPacket`, runs it
   through the router/dedup logic, and (if new) invokes the registered
   `handleDuckData()` callback.
2. Runs periodic MQTT health checks: if the client is disconnected or
   flagged `mqtt_needs_reconnect`, attempts `mqtt_reconnect_with_backoff()`;
   if connected and there are queued offline messages, flushes them via
   `mqtt_publish_queued_messages()`. The check interval adapts — every 0.5 s
   while messages are queued, every 30 s otherwise — so a broker outage is
   drained quickly once connectivity returns.

## 3. MQTT downlink command handling

`mqtt_message_arrived()` in `clusterduckd.c` is the Paho MQTT callback for
the subscribed command topic (`hub/command` by default). Expected JSON
shape:

```json
{"target": "BROADCAST|<DEVICEID>", "topic": 8 or 20-255, "message": "text", "encoding": "base64"}
```

* `target`: `"BROADCAST"`/`"ALL"` → all-0xFF `Duid`; otherwise the string is
  copied into an 8-byte device ID, space-padded if shorter than 8 characters.
* `topic`: topics 0–19 are reserved for the CDP protocol itself and rejected
  from operator commands, **except topic `8` (`encrypted_cmd`)** — the exact
  mechanism an operator uses to send an end-to-end encrypted downlink
  command that only the target Duck's firmware can decrypt (see
  [Duck Payloads and Encryption Topics](Duck-Payloads-and-Encryption-Topics)).
  Topics `20`–`255` are free for any application use.
* `encoding: "base64"` (optional): lets the operator send a raw binary
  payload (e.g. a pre-encrypted `encrypted_cmd` blob) as base64 text over
  MQTT/JSON. Decoding is fully bounds-checked; malformed base64 is rejected
  with a JSON error on the response topic rather than risking a buffer
  overrun.

A duplicate-command suppression window (`CMD_DEDUP_WINDOW_MS`, 30 s) rejects
identical `(target, topic, message)` tuples arriving within the window, to
absorb MQTT `QoS`-retry/at-least-once duplicates without double-transmitting
the same downlink over the air.

## 4. MQTT connection resilience

* **Offline queueing**: while disconnected, outgoing uplink JSON messages are
  buffered in a fixed-size ring (`MQTT_QUEUE_SIZE` = 100) rather than
  dropped, and flushed once reconnected.
* **Exponential backoff reconnection**: `mqtt_reconnect_delay` starts at 5 s
  and doubles up to `mqtt_max_reconnect_delay` (300 s / 5 min) on repeated
  failures, guarded by `mqtt_reconnect_mutex` so only one reconnect attempt
  runs at a time.
* **TLS**: `mqtt_use_tls` + `mqtt_ca_cert_file` enable TLS to the broker; see
  [MQTT Integration](MQTT-Integration) for full configuration examples.

## 5. Signal handling and shutdown

`sig_handler()` sets `exit_sig` (clean shutdown: stop hardware, close files)
or `quit_sig` (immediate exit without touching hardware) depending on the
signal received. All worker threads poll these flags in their main loops and
exit cooperatively; the main thread then joins them, calls `lgw_stop()`, and
exits.
