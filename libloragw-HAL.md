# libloragw HAL

[`libloragw`](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/libloragw)
is the Semtech-derived Hardware Abstraction Layer that drives the SX1302
CoreCell concentrator chip. It is unchanged in spirit from the upstream
Semtech reference implementation, and is statically linked (`libloragw.a`)
into every daemon and utility in this repository: `clusterduckd`,
`meshbridge`, the legacy `lora_pkt_fwd`, and all the `util_*` helper
programs. Full details are in
[libloragw/readme.md](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/libloragw/readme.md);
this page summarizes what matters for understanding how `clusterduckd`
consumes it.

## 1. Module layout

1. **Abstraction layer** — `loragw_hal`, `loragw_reg`, `loragw_aux`,
   `loragw_cal`, `loragw_lbt`, `loragw_sx1302`, `loragw_sx1302_rx`,
   `loragw_sx1302_timestamp`, `loragw_sx125x`, `loragw_sx1250`,
   `loragw_sx1261`.
2. **SX1302 communication layer** — `loragw_com`, `loragw_spi`,
   `loragw_usb`.
3. **SX1255/SX1257 radio communication** — `sx125x_com`, `sx125x_spi`.
4. **SX1250 radio communication** — `sx1250_com`, `sx1250_spi`,
   `sx1250_usb`.
5. **STM32 MCU (USB bridge) communication** — `loragw_mcu`.
6. **SX1261 communication** (LBT / spectral scan) — `sx1261_com`,
   `sx1261_spi`, `sx1261_usb`.
7. **Peripherals** — `loragw_i2c`, `loragw_gps`, `loragw_stts751`,
   `loragw_ad5338r`.

## 2. `loragw_hal` — the API `clusterduckd` actually calls

This is the only module a standard application needs to include. Key
functions, all used directly in `clusterduckd.c`'s threads (see
[clusterduckd Daemon](clusterduckd-Daemon)):

| Function | Used for |
|---|---|
| `lgw_board_setconf`, `lgw_rxrf_setconf`, `lgw_rxif_setconf`, `lgw_txgain_setconf` | Applying the parsed `SX130x_conf` at startup |
| `lgw_start` / `lgw_stop` | Bringing the concentrator up/down |
| `lgw_receive` | Polled by `thread_up` to fetch inbound packets |
| `lgw_send` | Called by `thread_jit` at the scheduled TX timestamp |
| `lgw_status` | Checking when a TX has actually completed |
| `lgw_get_trigcnt` / `lgw_get_instcnt` | GPS/PPS-relative and raw internal counter reads, used for beacon/timestamp math |
| `lgw_get_eui` | Reads the chip's EUI (also exposed standalone via [`util_chip_id`](Helper-Utilities-and-Hardware#2-util_chip_id)) |
| `lgw_get_temperature` | Concentrator temperature |
| `lgw_time_on_air` | Time-on-air calculation for scheduling |
| `lgw_spectral_scan_start` / `_get_status` / `_get_results` / `_abort` | Driven by `thread_spectral_scan` when enabled |

**TX timing note**: sending a packet incurs an analog start-up delay
(~1.5 ms, `lgw_i_tx_start_delay_us`, board-dependent). In *timestamp* mode
this is transparent — the HAL starts the modem early so the preamble lands
exactly on the requested timestamp. In *immediate* mode the packet goes out
as soon as the host-to-concentrator transfer plus that delay complete. In
*triggered* (PPS/GPS) mode — used for beacons — the packet is emitted that
same delay after a PPS rising edge, which must be accounted for in the
protocol since the triggering event can't be anticipated.

## 3. `loragw_reg`

Accesses concentrator registers **by name** rather than by address:
`lgw_connect`/`lgw_disconnect`, `lgw_reg_r`/`lgw_reg_w` (single register),
`lgw_reg_rb`/`lgw_reg_wb` (burst), `lgw_mem_rb`/`lgw_mem_wb` (memory-section
burst). It transparently handles read-only register protection, multi-byte
and signed registers, sub-byte read-modify-write, and burst-length
fragmentation to respect SPI/USB transfer limits — meaning register
relocations across hardware revisions don't require touching call sites
written against register *names*. Direct register access is only needed for
low-level debugging; `clusterduckd` itself only touches `loragw_hal`,
`loragw_aux`, and `loragw_gps`.

## 4. `loragw_com`

Abstracts the physical transport (SPI vs. USB) underneath `loragw_reg`, so
the rest of the HAL — and everything built on it — is transport-agnostic.
Selecting `"SPI"` vs. `"USB"` in `SX130x_conf.com_type` (see
[Configuration Reference](Configuration-Reference#1-sx130x_conf--concentratorradio-configuration))
is the only thing an application needs to change.

## 5. Test programs

`libloragw` ships basic test binaries exercising individual sub-modules
(`test_loragw_hal_rx`, `test_loragw_hal_tx`, `test_loragw_gps`,
`test_loragw_com*`, `test_loragw_cal_sx125x`, `test_loragw_reg`,
`test_loragw_i2c`, `test_loragw_toa`, `test_loragw_counter`,
`test_loragw_capture_ram`, `test_loragw_sx1261_rssi`,
`test_loragw_sx1261_rssi`). These are useful for bring-up/diagnosing a new
board independently of any daemon.
