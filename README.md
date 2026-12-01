# CG721 de-cloud

Local, cloud-free firmware work for the **CG721** battery IP camera
(Ingenic T31Z + GC2063, HiSilicon Hi3861L Wi-Fi, stock "addx"/VicoHome cloud).
Two paths: augment the stock firmware and integrate it into **Home Assistant**
(live RTSP, an always-available "last view" tile, automatic event-clip
archiving, all on the LAN), or replace it entirely with a full **Thingino** port.

> **Status:** working on one unit, shared as a reference/draft. Flashing a camera
> can brick it. Read [`docs/FIRMWARE.md`](docs/FIRMWARE.md) and keep a full flash
> dump + an SPI programmer before you touch anything. No vendor binaries or
> firmware images are included — you work from your own device's dump.

## What it does

- **Two paths.** This repo covers both approaches to freeing the CG721:
  - **(A) Stock augmentation** *(this README)* — keep the original firmware and
    the closed Wi-Fi blob, add local RTSP, MQTT and clip archiving on top.
  - **(B) Full Thingino port** — replace the firmware entirely; the Hi3861L SDIO
    Wi-Fi host driver was ported, so Thingino runs on the camera
    (`cg721-pr` branch). To our knowledge, the first battery camera on Thingino.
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

## Quick start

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
`cg721-pr` branch.

**AI assistance.** Development was AI-assisted, with the agents directed by the
author:
- **ostingo** — the author's own AI agent (built on Ollama); credited as
  co-author on the commits (`Co-authored-by: ostingo`).
- **Gino** — self-hosted agent ([themactep/gino](https://github.com/themactep/gino)),
  for board + Wi-Fi support.

The author is responsible for every decision, for on-device validation, and for
the code that ships.

**Upstream.** Built on [Thingino](https://github.com/themactep/thingino-firmware)
(host firmware + Buildroot); the Hi3861L driver is derived from **luckfox-pico**,
with the Wi-Fi control protocol cross-checked against **sophgo/cvi_alios_open**
and the Luckfox SDK (`hisi_tools`).

**Warning.** Flashing a camera can brick it. Keep a full flash dump and an SPI
programmer before you touch anything.
owners; no affiliation or endorsement is implied. Provided **as-is**, no warranty
— see [`LICENSE`](LICENSE). You are responsible for your own device and local
laws (e.g. recording consent).
