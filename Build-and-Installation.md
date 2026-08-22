# Build and Installation

All libraries and daemons are built from the root of the project with GNU
`make`. The build is entirely Makefile-based (no CMake/autotools).

## 1. Clean and compile everything

```sh
make clean all
```

This builds, in dependency order: `libtools`, `libloragw`, `packet_forwarder`,
`util_net_downlink`, `util_chip_id`, `util_boot`, `util_spectral_scan`, and
`clusterduck` (`clusterduckd`).

To build only the MeshBeacon Uplink (ClusterDuck) daemon and its
dependencies:

```sh
make clusterduck
```

### Dependency order

```
libtools ──► libloragw ──┬──► packet_forwarder
                         ├──► clusterduck (clusterduckd)
                         ├──► util_chip_id
                         ├──► util_boot
                         └──► util_spectral_scan
libtools ──► util_net_downlink
```

`libtools` provides the vendored `parson` (JSON) and `tinymt32` (PRNG)
libraries used throughout the C code.

## 2. `clusterduckd` build details

[clusterduck/Makefile](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/clusterduck/Makefile)
compiles both the C sources (HAL glue, `clusterduckd.c`) and the C++ CDP
stack (`Init.cpp`, `Ducks/`, `routing/`, `bridge/`, `payloads/`, `radio/`,
`utils/`), then links them together:

* `CC`/`CXX` default to `gcc`/`g++`, prefixed by `$(CROSS_COMPILE)` when
  cross-compiling.
* C sources build with `-std=c99`; C++ sources build with `-std=gnu++17`.
* Link flags: `-lloragw -ltinymt32 -lparson -lbase64 -lrt -lpthread -lm
  -lpaho-mqtt3c -lprotobuf -latomic`.

External dependencies that must be present on the build host:

* **Eclipse Paho MQTT C client** (`libpaho-mqtt3c` / `libpaho-mqtt-dev`)
* **Protocol Buffers** (`libprotobuf`)
* **libusb-1.0** (only required for USB-connected concentrators)

On Debian/Ubuntu:

```sh
sudo apt-get install libusb-1.0-0-dev libpaho-mqtt-dev libprotobuf-dev
```

## 3. Install executables on the gateway host

Edit [target.cfg](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/target.cfg)
at the project root:

| Variable | Meaning |
|---|---|
| `TARGET_IP` | IP/hostname of the gateway host. Use `localhost` when compiling on the gateway itself (e.g. a Raspberry Pi). |
| `TARGET_DIR` | Directory on the gateway's filesystem to copy executables into. **Must already exist.** |
| `TARGET_USR` | Linux user used for the SSH/SCP transfer. |

To avoid password prompts during install, set up passwordless SSH first:

```sh
# on the build host, as the user that will run scp
ssh-keygen -t rsa            # press Enter through the passphrase prompt
ssh-copy-id -i ~/.ssh/id_rsa.pub user@host_dest
```

Then:

```sh
make install          # copies compiled executables
make install_conf     # also copies the packet-forwarder global_conf.json.* files
```

## 4. Cross-compiling from a PC

1. Add the target compiler's `bin` directory to `PATH`.
2. `export ARCH=arm` (or `arm64`, `mipsel`, matching your toolchain).
3. `export CROSS_COMPILE=<toolchain-prefix->` (e.g. `arm-linux-gnueabihf-`).
4. `make clean all` from the same shell.

Example, Raspberry Pi (32-bit):

```sh
export PATH=$PATH:[path]/tools/arm-bcm2708/gcc-linaro-arm-linux-gnueabihf-raspbian-x64/bin
export ARCH=arm
export CROSS_COMPILE=arm-linux-gnueabihf-
make clean all
```

The [CI pipeline](Continuous-Integration-and-Releases) reproduces the same
mechanism for `arm64` (`aarch64-linux-gnu-`) and `mipsel` 24KEc
(`mipsel-linux-gnu-`) targets inside `debian:bookworm` containers — see that
page for the exact invocations, which can be run locally too.

> **Note:** If you reuse the same working directory to build multiple
> architectures back to back, run `make clean` between switches. This
> Makefile does not separate object/output directories per architecture, so
> stale `.o` files or a stale binary from a previous arch can make `make`
> report "Nothing to be done" and silently skip rebuilding.

## 5. USB vs SPI concentrators

Both SPI and USB interfaces are supported. USB Corecell boards carry an
onboard STM32 MCU acting as a USB↔SPI bridge; it must be flashed with the
firmware in [mcu_bin](https://github.com/MeshBeacon/meshbeacon-uplink/tree/main/mcu_bin)
before use — see [util_boot](Helper-Utilities-and-Hardware#2-util_boot).

Select the interface either via command line:

```sh
./clusterduckd -u -d /dev/ttyACM0    # USB
./clusterduckd -c global_conf.json    # SPI (default), or com_type in the JSON
```

or via `com_type` / `com_path` in `global_conf.json` (see
[Configuration Reference](Configuration-Reference)).
