# Helper Utilities and Hardware

## 1. Hardware

This repository targets gateways built around the **Semtech Corecell
SX1302** LoRa baseband concentrator chip, paired with one of:

* **SX1250** RF front-end(s) — most modern region configs (EU868, US915,
  AS923, CN490).
* **SX1255** — full-duplex CN490 configuration.
* **SX1257** — EU868 alternate front-end configuration.

Concentrators expose either a **SPI** interface (direct connection to the
host's SPI bus) or a **USB** interface, in which case an onboard **STM32
MCU bridge** sits between the host's USB port and the concentrator's
internal SPI bus, running firmware from
[`mcu_bin/`](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/mcu_bin).
An optional **SX1261** radio provides Listen-Before-Talk (LBT, required in
some regions like AS923/Japan) and spectral-scan capability. An optional
GPS receiver supplies PPS timing and NMEA location for beacon scheduling
and packet timestamping.

Region/interface/front-end combinations are selected via the matching
`global_conf.json.*` file — see
[Configuration Reference §5](Configuration-Reference#5-regioninterface-configuration-matrix).

## 2. Supported hardware platforms

Any gateway board built around this SX1302/SX1250 (or SX1255/SX1257)
chipset combination is supported, including:

* **Milesight UG56** — SPI-connected SX1302/SX1250 indoor gateway.
* **Semtech Corecell evaluation board paired with a Raspberry Pi** — the
  official Semtech reference platform (SX1302 Corecell concentrator HAT +
  Raspberry Pi host), used as the reference design this repository's HAL
  is validated against.

## 3. `util_boot`

Switches a USB-connected concentrator's onboard STM32 MCU into DFU mode so
its firmware can be reflashed:

```console
./boot -d /dev/ttyACMx
```

Programming the binary itself is then done with the third-party
`dfu-util` tool:

```console
sudo dfu-util -a 0 -s 0x08000000:leave -t 0 -D ../mcu_bin/xxx_fwm_xxx.bin
```

Only relevant for USB-interface gateways; SPI-connected concentrators have
no onboard MCU to reflash.

## 4. `util_chip_id`

Reads the SX1302's factory-programmed EUI, usable as a stable gateway ID
(e.g. for `gateway_conf.gateway_ID`, or MQTT `client_id`):

```console
./chip_id -d /dev/spidev0.0        # SPI
./chip_id -u -d /dev/ttyACM0       # USB
```

## 5. `util_net_downlink`

A standalone downlink-testing tool: it builds a JSON `txpk` object from
command-line arguments and sends it over UDP to a running packet
forwarder's downlink socket (in `immediate` TX mode — the packet goes out
as soon as the concentrator receives it), exercising the exact same
downlink path a real network server would use. Useful for downlink range/
PER testing without a full network server. Can also forward received
uplinks to a second UDP endpoint or log them to CSV, e.g. for full-duplex
PER measurement. Requires a `lora_pkt_fwd` (or any packet forwarder
listening on the configured UDP port) already running against the target
concentrator; point `gateway_conf.server_address` at `localhost` (if
co-located) or the test PC's IP.

## 6. `util_spectral_scan`

Uses the auxiliary SX1261 radio to scan a band and build an RSSI histogram
per frequency, useful for detecting occupied channels/interferer profiles
before choosing a deployment frequency plan:

```console
./spectral_scan -d /dev/spidev0.0 -f <start_freq_hz> -n <num_channels>   # SPI
./spectral_scan -u -d /dev/ttyACM0 -f <start_freq_hz> -n <num_channels>  # USB
```

Channels are spaced 200 kHz apart starting at `-f`. This utility performs
its own full concentrator initialization, so it **cannot** run alongside
`clusterduckd` or `lora_pkt_fwd` — stop the daemon first. Results are
written to a CSV file, visualized with the included script:

```console
python3 plot_rssi_histogram.py rssi_histogram.csv
```

(requires the `pylab`/`numpy` Python packages).

## 7. Other tools

* [`tools/reset_lgw.sh`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/tools/reset_lgw.sh)
  — toggles the concentrator's reset/power-enable GPIO lines, typically
  invoked before starting any daemon on SPI-connected hardware (Raspberry
  Pi-style GPIO reset sequence).
* [`tools/node-red-registers.json`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/tools/node-red-registers.json)
  and [`tools/payload_tools/`](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/tools/payload_tools)
  — Node-RED and payload-decoding helpers for downstream integration.
* [`tools/systemd/`](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/tools/systemd)
  — service unit(s) for running `clusterduckd` as a systemd-managed
  daemon.
