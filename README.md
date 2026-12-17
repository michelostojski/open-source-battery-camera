# An open-source battery camera

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25319682.svg)](https://doi.org/10.5281/zenodo.25319682)

**It sleeps, wakes on motion and records, with no vendor cloud.
Built with Thingino on the CG721 — to our knowledge, the first battery
camera running open-source firmware.**

Local, cloud-free firmware work for the **CG721** battery IP camera
(Ingenic T31ZL + GC2063, HiSilicon Hi3861L Wi-Fi, stock "addx"/VicoHome cloud).
Two paths: augment the stock firmware and integrate it into **Home Assistant**
(live RTSP, an always-available "last view" tile, automatic event-clip
archiving, all on the LAN), or replace it entirely with a full **Thingino** port.

> **Why the battery part matters.** Battery cameras use two chips: the main
> processor is powered off most of the time, and a small Wi-Fi chip stays awake
> and switches it on. Thingino's wiki lists this design under
> ["Why Thingino Can't Support Battery-Powered Devices"](https://github.com/themactep/thingino-firmware/wiki/Zeratul-%E2%80%90-Atlas-%E2%80%90-Tassadar).
> Path B of this repository is a worked case on exactly that design
> (T31 + Hi3861L). See [Thingino on battery](#thingino-on-battery-path-b).

> **What is open.** The firmware, build and tools are open source. The
> hardware is a commercial camera, and two parts remain closed: Ingenic's
> video libraries and the firmware inside the Hi3861L Wi-Fi chip.

> **Status:** working on one unit, shared as a reference/draft. Flashing a camera
> can brick it. Read [`docs/FIRMWARE.md`](docs/FIRMWARE.md) and keep a full flash
> dump + an SPI programmer before you touch anything. No vendor binaries or
> firmware images are included — you work from your own device's dump.

## What it does

- **Two paths.** This repo covers both approaches to freeing the CG721:
  - **(A) Stock augmentation** — keep the original firmware and the closed
    Wi-Fi blob, add local RTSP, MQTT and clip archiving on top. The Quick start
    below is for this path.
  - **(B) Full Thingino port** — replace the firmware entirely. The Hi3861L
    SDIO Wi-Fi host driver was ported and the battery sleep/wake cycle
    rebuilt, so Thingino runs on the camera (`cg721-assisted` branch of the
    firmware fork). See [Thingino on battery](#thingino-on-battery-path-b).
- **Local RTSP** — an `LD_PRELOAD` tee on the IMP encoder exposes H.265 on TCP
  `:8900` (1080p main) / `:8901` (sub); go2rtc/Frigate transcode to H.264 for
  browser live view.
- **Always-available last-view tile** — the camera publishes its newest event
  thumbnail (retained) to MQTT on each wake → `camera.cg721` in HA, shown even
  while the camera sleeps (like the Vico app).
- **Automatic event clips in HA** — the camera pushes the `.mp4` clips the stock
  firmware already records to a tiny LAN receiver that drops them into HA's
  Media browser. Battery-friendly: push-on-wake, retry-until-confirmed, no event
  skipped.
- **No cloud** — the addx cloud can be firewalled off entirely.

See [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) for the data-flow diagram.

## Thingino on battery (path B)

The firmware source is a branch of a Thingino fork, kept separate from this
repository:

| Item | Value |
|---|---|
| Repository | https://github.com/michelostojski/thingino-firmware |
| Branch | `cg721-assisted` |
| Head commit | `b2a14d3725418c59412380f42ba6f1807217632b` |
| Thingino base | `e189a3ad6e32c24582b5ca0a93d28019e9364b26` |
| Commits on top of the base | 116 |
| Board name | `ostingo_l2_t31l_hi3881` (the name predates the chip identification as T31ZL + Hi3861L) |
| Buildroot revision | `2c96a67d9ba53dc152dce72e8ff08b5078a77b8c` (recorded in the branch) |

### What the branch contains

- **Wi-Fi** — the Hi3861L host driver (`hichannel`) over SDIO, with the jzmmc
  fixes it needs, integrated with Thingino's own provisioning.
- **Battery cycle** — `hinl` (status, sleep, clock, reconnect) and `hi-cycle`:
  the camera sleeps, the PIR is switched on before sleeping, and a wake runs a
  record-then-sleep cycle.
- **Recording** — clips to the SD card, with the oldest deleted when the card
  runs low.
- **Fast wake** — boot-time work so the first encoded frame comes sooner:
  U-Boot direct kernel start, flash read in quad mode at a higher clock, LZO
  kernel and root file system, video daemon started before the other scripts.

### Build

```bash
git clone --recurse-submodules -b cg721-assisted \
    https://github.com/michelostojski/thingino-firmware
cd thingino-firmware
git -C buildroot rev-parse --short HEAD     # must print 2c96a67d9
CAMERA=ostingo_l2_t31l_hi3881 ./build-container.sh
```

The image is written to
`output/cg721-assisted/ostingo_l2_t31l_hi3881-3.10.14-uclibc/images/thingino-ostingo_l2_t31l_hi3881.bin`
and is 16 777 216 bytes.

### Reproducibility check

On 16 December 2026 the branch was cloned onto a second machine that had never
built it, and the full image was built there in about ten minutes. Two problems
came up; both are described below, because anyone repeating the build will meet
them.

The check shows that the branch builds from a clean clone. It does not show
that the result is byte-identical to the image running on the camera; that
comparison has not been made.

**Known problem 1: the mosquitto source archive.** The build downloads
`mosquitto-2.0.23.tar.gz` and checks it against the SHA-256 recorded by
Thingino:

```
47d66fc98d9f8714bdc700dfe690dbe80c9fbe93c00a21b04dc61d00e1667b34
```

On 16 December 2026 the file served by mosquitto.org had a different checksum
(`dc815cbd…5660`), and the two Buildroot mirrors returned 404. The build stops
at `thingino-mosquitto-20x`. That is the build system working as intended: do
not bypass the check. Supply a copy of the archive that matches the checksum
above, for example from a machine that built Thingino earlier.

- Plain build: put the file in `dl/thingino-mosquitto-20x/`.
- Container build: the download area is the Docker volume `thingino-dl-cache`.
  With the file in `~/Downloads`:

```bash
docker run --rm --user 1000:1000 --entrypoint sh \
  --volumes-from thingino-dl-cache -v ~/Downloads:/in:ro \
  ghcr.io/themactep/thingino-builder-image:latest -c \
  'mkdir -p /dl/thingino-mosquitto-20x &&
   cp /in/mosquitto-2.0.23.tar.gz /dl/thingino-mosquitto-20x/ &&
   sha256sum /dl/thingino-mosquitto-20x/mosquitto-2.0.23.tar.gz'
```

Then run the build again; it continues from where it stopped.

**Known problem 2: the Buildroot revision.** Every working CG721 image was
built with Buildroot `2c96a67d9`. The branch records that revision, so a clone
made with `--recurse-submodules` gets it automatically. Do not move Buildroot
forward: with the later revision `b68feded2` the build fails at libnl 3.12.0,
because Buildroot's own patch `0002-include-linux-include-linux-header-ila.h`
and this tree's `package/all-patches/libnl/0001-add-missing-linux-ila.h.patch`
both create `include/linux-private/linux/ila.h`.

### Status with respect to Thingino

The branch is not submitted to Thingino. It sits on an older Thingino base,
pins an older Buildroot, and carries battery and wake-up work that is specific
to this camera.

## Repo layout

```
camera/            code that runs on the camera
  clipup.c           HTTP/1.0 clip uploader (LD_PRELOAD constructor .so)
  mqttpub.c          MQTT 3.1.1 thumbnail publisher (LD_PRELOAD constructor .so)
  h264tee.c          RTSP tee: hooks IMP_Encoder_GetStream -> TCP :8900/:8901
  app.sh             wake hook: thumbnail -> MQTT, clips -> receiver
  build.sh           clang/lld cross-compile (MIPS32r2, uClibc) — see header
host/              code that runs on your always-on host / HA
  clip_receiver.py   standalone upload sink -> writes clips to a media folder
  addon/cg721_receiver/   the same receiver packaged as a HAOS add-on
homeassistant/     HA configuration
  mqtt_camera.yaml   the last-view MQTT camera
  dashboard_card.yaml  Lovelace card (last view + Live + Clips)
  network_storage.md   surfacing clips in HA (HAOS-in-a-VM / NFS, or add-on)
firmware/          repack tooling (operates on YOUR dump; no vendor blobs)
  build_image.py     rootfs repack honoring the checkenv length-prefix gate
  sdkencode.wrap     wrapper that LD_PRELOADs the RTSP tee into sdkencode
docs/              ARCHITECTURE.md · FIRMWARE.md · HARDWARE.md · MCU_PROTOCOL.md · WIFI_BRINGUP.md · NOTES.md
```

## Quick start (path A, stock augmentation)

### 1. Build the camera loaders
Pull your camera's `libuClibc-0.9.33.2.so`, `libdl-*.so`, `libpthread-*.so` into
`camera/camlib/`, then:
```sh
cd camera && ./build.sh      # -> mqttpub.so clipup.so h264tee.so
```

### 2. Firmware (RTSP tee)
Follow [`docs/FIRMWARE.md`](docs/FIRMWARE.md): repack the rootfs with
`firmware/build_image.py` to add `h264tee.so` + the `sdkencode` wrapper, honoring
the `checkenv` length-prefix gate, and flash. Keep a recovery dump.

### 3. Host receiver
Run `host/clip_receiver.py` (or the HAOS add-on in `host/addon/`) on an always-on
machine; see [`homeassistant/network_storage.md`](homeassistant/network_storage.md)
to surface its folder under HA's Media.

### 4. Camera runtime (no reflash needed for this part)
Place `mqttpub.so` and `clipup.so` on `/config` (NOR flash — **not** the SD, which
power-manages), install `camera/app.sh` as `/config/app.sh`, and set the
`MQTT=` / `RECV=` IPs and the `MQTT_PASS` (redacted to `CHANGE_ME` here) inside it.

### 5. Home Assistant
Add `mqtt_camera.yaml`, mount the clips folder (`network_storage.md`), and add
`dashboard_card.yaml`.

## Configuration you must set

- `camera/app.sh`: `MQTT=` (broker IP), `RECV=` (receiver IP), `MQTT_USER` /
  **`MQTT_PASS`** (the password is redacted to `CHANGE_ME` — set your own).
- IP addresses throughout are examples (`192.168.1.50` host, `.52` HA) — adjust.

## How to cite

Version 1.0 of this repository is archived on Zenodo:

> Ostojski, M. (2026). *An open-source battery camera: Thingino firmware on
> the CG721* (Version 1.0) [Computer software]. Zenodo.
> https://doi.org/10.5281/zenodo.25319683

That DOI is the snapshot of commit `414f372`. The DOI
[10.5281/zenodo.25319682](https://doi.org/10.5281/zenodo.25319682) always
resolves to the latest archived version.

## Credits & disclaimer

Independent interoperability/repair work on hardware the author owns.
"VicoHome", "addx", "NicGiga", "Ingenic", "HiSilicon" and other names are
trademarks of their respective owners, used here only to identify the device;
no affiliation or endorsement is implied. No vendor firmware or binaries are
redistributed — everything operates on your own device's dump.

**Author.** Design, reverse-engineering, and all integration by
**Michel Ostojski** ([`michelostojski`](https://github.com/michelostojski)) —
including the full Thingino port (Hi3861L Wi-Fi driver, SDIO/jzmmc fixes,
`hinl` provisioning, battery sleep/wake cycle, boot optimisation) on the
`cg721-assisted` branch. He is the single author of all 116 commits.

**AI assistance.** Development was AI-assisted, with the agents directed by the
author. Each commit records it with an `Assisted-by:` line, following the Linux
kernel convention. No commit carries a `Signed-off-by:` or `Co-authored-by:`
line from an AI tool.

| Line in the commit | Commits | Meaning |
|---|---|---|
| `Assisted-by: ostingo (with Claude)` | 102 | ostingo working with Claude (Anthropic) |
| `Assisted-by: ostingo (with Gino)` | 14 | ostingo working with Gino |

- **ostingo** — the author's own AI agent for analysing Ingenic camera firmware
  and preparing Thingino boards from stock dumps. It runs locally on Ollama.
- **Gino** — the Thingino community's self-hosted agent
  ([wltechblog/gino](https://github.com/wltechblog/gino)), run locally and set
  up with Ollama, for board + Wi-Fi support.

To list the lines yourself, in the firmware fork:

```bash
git log e189a3ad6..cg721-assisted --format='%(trailers:key=Assisted-by,valueonly)' \
  | sort | uniq -c
```

The author is responsible for every decision, for on-device validation, and for
the code that ships.

**Upstream.** Built on [Thingino](https://github.com/themactep/thingino-firmware)
(host firmware + Buildroot); the Hi3861L driver is derived from **luckfox-pico**,
with the Wi-Fi control protocol cross-checked against **sophgo/cvi_alios_open**
and the Luckfox SDK (`hisi_tools`).

**Warning.** Flashing a camera can brick it. Keep a full flash dump and an SPI
programmer before you touch anything. Provided **as-is**, no warranty — see
[`LICENSE`](LICENSE). You are responsible for your own device and local laws
(e.g. recording consent).
