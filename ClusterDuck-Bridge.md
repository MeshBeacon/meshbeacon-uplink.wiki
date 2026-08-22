# ClusterDuck Bridge

[`clusterduck/src/bridge/ClusterDuckBridge.h`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/bridge/ClusterDuckBridge.h) /
[`.cpp`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/bridge/ClusterDuckBridge.cpp)
(see also the module's own
[README](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/src/bridge/README.md))
is the thread-safe glue layer between the SX1302 HAL (plain C, running in
`clusterduckd.c`'s worker threads) and the ClusterDuck Protocol stack (C++,
running in `thread_duck`). It consolidates what used to be scattered
bridging code into a single module with both a C API (for the HAL side) and
a C++ API (for the CDP side).

## 1. Why a bridge layer exists

`clusterduckd.c` is C, compiled with the HAL's own build flags; the CDP
stack is C++17 with its own object model (`CdpPacket`, `DuckRouter`, etc.).
Rather than mixing language/threading concerns directly, all traffic crosses
through this bridge's internal, mutex-protected queues:

```
┌─────────────────────────────────────────────────────────────┐
│                      clusterduckd.c                          │
│                   (SX1302 HAL - C code)                      │
└──────────────────────┬──────────────────┬────────────────────┘
                       │ UPLINK           │ DOWNLINK
                       │ (RX)             │ (TX)
                       ↓                  ↑
┌─────────────────────────────────────────────────────────────┐
│              ClusterDuckBridge (C/C++ Bridge)                │
│  ┌────────────────────┐        ┌─────────────────────────┐  │
│  │   Uplink Handler   │        │  Downlink Queue         │  │
│  │  - RX Callback     │        │  - Packet Queue         │  │
│  │  - Packet Buffer   │        │  - Metadata             │  │
│  └────────────────────┘        └─────────────────────────┘  │
│  Thread-safe with mutexes                                    │
└──────────────────────┬──────────────────┬────────────────────┘
                       │                  │
                       ↓                  ↑
┌─────────────────────────────────────────────────────────────┐
│              ClusterDuck Protocol (C++)                      │
│           DuckLoRa, PapaDuck, Routing, etc.                  │
└─────────────────────────────────────────────────────────────┘
```

## 2. Uplink path (concentrator → CDP)

C API, called from `thread_up`:

```c
void cdp_bridge_register_rx_callback(cdp_rx_callback_t cb);

void cdp_bridge_handle_uplink(
    const uint8_t* payload, uint16_t size,
    int16_t rssi, float snr,
    uint32_t freq_hz, uint32_t tmst, uint8_t rf_chain,
    uint32_t bandwidth_hz, uint8_t datarate_sf, uint8_t coderate
);
```

`cdp_rx_callback_t` carries the full radio metadata alongside the raw
payload bytes (RSSI, SNR, frequency, timestamp, RF chain, bandwidth,
spreading factor, coderate) — this is what lets `DuckRouter` compute a
`SignalScore` for routing decisions (see
[Routing and Deduplication](Routing-and-Deduplication)) directly from the
concentrator's own measurements, rather than needing a separate radio
driver to report them the way embedded Duck firmware would.

C++ API, consumed by `PapaDuck::processPackets()`:

```cpp
namespace cdp_bridge {
    struct UplinkPacket {
        std::vector<uint8_t> payload;
        uint32_t freq_hz     = 0;
        uint8_t  datarate_sf = 0;
        uint8_t  rf_chain    = 0;
        int16_t  rssi        = 0;
        float    snr         = 0.0f;
    };

    bool has_uplink_packet();
    std::optional<UplinkPacket> pop_uplink_packet();
    void push_uplink_packet(const UplinkPacket& pkt); // testing/simulation
}
```

## 3. Downlink path (CDP → concentrator)

CDP-originated transmissions (mesh commands, relayed RREQ/RREP, MQTT
downlink commands forwarded over LoRa) are enqueued by the CDP side and
popped by `thread_down`:

```c
int cdp_bridge_enqueue_downlink(const uint8_t* payload, uint16_t size);

int cdp_bridge_enqueue_downlink_ext(
    const uint8_t* payload, uint16_t size,
    uint32_t freq_hz, uint32_t tmst, int16_t tx_power_dbm,
    uint32_t bw_hz, uint8_t sf, uint8_t cr, uint8_t rf_chain
);

int cdp_bridge_pop_downlink(
    uint8_t* out_buf, uint16_t* inout_capacity,
    uint32_t* freq_hz, uint32_t* tmst, int16_t* tx_power_dbm,
    uint32_t* bw_hz, uint8_t* sf, uint8_t* cr, uint8_t* rf_chain
);
```

The `_ext` form lets a caller override any radio parameter per-packet
(`0` means "use default"); `cdp_bridge_pop_downlink()` returns `0` on
success, `1` if the queue is empty, and negative on error. `thread_down`
takes a popped packet and schedules it into the shared JIT queue (see
[clusterduckd Daemon](clusterduckd-Daemon#thread_down--thread_jit-downlink--tx)) for transmission at
the right timestamp.

## 4. Diagnostics

```c
void cdp_bridge_get_stats(uint32_t* uplink_count, uint32_t* downlink_count, uint32_t* downlink_queue_size);
void cdp_bridge_reset_stats(void);
```

## 5. Usage sketch

C side (`clusterduckd.c`):

```c
void thread_up(void) {
    // ... receive packet from concentrator ...
    cdp_bridge_handle_uplink(payload, size, rssi, snr, freq_hz, tmst,
                              rf_chain, bandwidth_hz, datarate_sf, coderate);
}

void thread_down(void) {
    uint8_t buf[256];
    uint16_t capacity = sizeof(buf);
    uint32_t freq_hz, tmst, bw_hz; int16_t tx_power_dbm; uint8_t sf, cr, rf_chain;
    int rc = cdp_bridge_pop_downlink(buf, &capacity, &freq_hz, &tmst,
                                      &tx_power_dbm, &bw_hz, &sf, &cr, &rf_chain);
    if (rc == 0 && capacity > 0) {
        // enqueue into the JIT TX queue for transmission via lgw_send()
    }
}
```

C++ side (CDP stack, `radio/DuckLoRa.cpp`): `DuckLoRa` declares
`duck_rx_from_forwarder_cb` as a friend function so the SX1302 uplink
callback can set the CDP radio's internal receive flag directly, keeping the
bridge's C callback and the CDP radio abstraction in sync without exposing
private state more broadly.
