# luci-app-sdr-server

OpenWrt LuCI management package for `sdr-server`.

## Contents

- UCI configuration at `/etc/config/sdr-server`
- procd service at `/etc/init.d/sdr-server`
- LuCI menu under **Service -> SDR 服务**
- Status controls and recent logs
- Configuration fields for RTL-SDR, Airspy and HackRF
- Renderer writes `/etc/sdr-server/config.conf`

## Repository layout

| Directory | Package | Notes |
|---|---|---|
| `luci-app-sdr-server/` | `luci-app-sdr-server` | LuCI UI |
| `sdr-server/` | `sdr-server` | TCP server (sources included) |
| `fftw3f/` | `libfftw3f` | FFTW 3.3.10 single precision, downloaded from fftw.org |
| `libairspy/` | `libairspy` | airspyone_host v1.0.10, fetched from GitHub |
| `libhackrf/` | `libhackrf` | hackrf v2026.01.3 (libhackrf only), fetched from GitHub |

All dependency sources are downloaded by the OpenWrt build system, no local source directory is needed.

## Build in an OpenWrt SDK

Use the repository as a feed:

```sh
cd ~/op/25.12.6/sdk
echo "src-git sdrserver https://github.com/blueveryday/luci-app-sdr-server.git" >> feeds.conf.default
./scripts/feeds update -a
./scripts/feeds install -a -p sdrserver
make defconfig
make package/luci-app-sdr-server/compile V=s
```

Or copy all five directories into `package/new/` and run the same `make` command.

## GitHub Actions

`.github/workflows/build.yml` builds x86_64 packages with the latest OpenWrt 25.12.x SDK (`.apk`) and 24.10.x SDK (`.ipk`).
Every push to `main` builds and publishes a GitHub Release tagged `v<PKG_VERSION>-<PKG_RELEASE>` of `luci-app-sdr-server` (currently `v1.0-1`); bump `PKG_RELEASE` to get a new release. Pushing a `v*` tag or running it manually from the Actions tab also works.
