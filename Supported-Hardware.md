# Supported Hardware

## 1. Concentrator chipset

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

## 2. Supported gateway platforms

Any gateway board built around this SX1302/SX1250 (or SX1255/SX1257)
chipset combination is supported, including:

* **Milesight UG56** — SPI-connected SX1302/SX1250 indoor gateway.
* **Semtech Corecell evaluation board paired with a Raspberry Pi** — the
  official Semtech reference platform (SX1302 Corecell concentrator HAT +
  Raspberry Pi host), used as the reference design this repository's HAL
  is validated against.
