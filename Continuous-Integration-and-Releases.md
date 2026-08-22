# Continuous Integration and Releases

Release builds are automated via
[`.github/workflows/action.yaml`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/.github/workflows/action.yaml),
which cross-compiles `clusterduckd` for two embedded target architectures
and attaches the resulting binaries to a GitHub Release.

## 1. Trigger

```yaml
on:
  push:
    tags:
      - 'v*'
```

Pushing any tag matching `v*` (e.g. `v2.1.0`, matching the repository's
[`VERSION`](https://github.com/MeshBeacon/meshbeacon-uplink/blob/main/VERSION)
file) kicks off the workflow.

## 2. Build jobs

Both jobs cross-compile **inside a `debian:bookworm` Docker container**
(rather than using the GitHub Actions runner's Ubuntu toolchain directly),
so the compiler and dev libraries (`libusb-1.0-0-dev`, `libpaho-mqtt-dev`,
`libprotobuf-dev`) come from the Debian archive for the target
architecture, added via `dpkg --add-architecture` + multi-arch apt
packages:

| Job | Target | Docker cross-toolchain | Make invocation |
|---|---|---|---|
| `build-arm64` | `linux-arm64` | `crossbuild-essential-arm64` | `make clusterduck ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu-` |
| `build-mips` | `linux-mipsel-24kec` | `crossbuild-essential-mipsel` | `make clusterduck ARCH=mips CROSS_COMPILE=mipsel-linux-gnu- CC='mipsel-linux-gnu-gcc -EL -mips32r2 -march=24kec -mtune=24kec' CXX=(same, g++)` |

Notes:

* arm64 is a full Debian release architecture, so only enabling the foreign
  arch is needed — no extra ports repository.
* The MIPS target is **little-endian** `mipsel` (`-EL`), tuned for the
  **MIPS24KEc** core (MIPS32r2) common in router SoCs. Plain big-endian
  `mips` was dropped as a Debian release architecture after Bullseye, so
  `mipsel` plus explicit `-EL -march=24kec -mtune=24kec` flags are used
  instead of relying on a native big-endian toolchain package.

After each build:

1. **Fix file ownership** — `sudo chown -R "$(id -u)":"$(id -g)" .`, since
   files created inside the root-user Docker container would otherwise be
   owned by root on the runner's checkout.
2. **Verify binary architecture** — `file clusterduck/clusterduckd`, a
   sanity check that the cross-compile actually produced a binary for the
   intended target.
3. **Package artifact** — copied to
   `dist/clusterduckd-<tag>-<target>` (e.g.
   `clusterduckd-v2.1.0-linux-arm64`,
   `clusterduckd-v2.1.0-linux-mipsel-24kec`) and uploaded as a build
   artifact.

## 3. Release job

The `release` job depends on both build jobs (`needs: [build-arm64,
build-mips]`), downloads all uploaded artifacts merged into one `dist/`
directory, and publishes a GitHub Release (via
`softprops/action-gh-release`) attaching both binaries, with
auto-generated release notes.

## 4. Cutting a release

```console
git tag v2.1.1
git push origin v2.1.1
```

pushing the tag is sufficient to trigger both cross-compiles and produce a
GitHub Release with the two `clusterduckd` binaries attached — no manual
build/upload steps required. See
[Build and Installation](Build-and-Installation#4-cross-compiling-from-a-pc)
for running the equivalent cross-compile locally without CI.
