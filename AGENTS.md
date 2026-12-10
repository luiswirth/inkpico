---
description: "C firmware for the e-paper panel in my room, a Raspberry Pi Pico W (RP2040) driving a Waveshare 5.83\" e-paper V2 (648x480, black and white), as apps on `pico-ota`. Use when working on the e-paper panel's firmware."
---

# inkpico

- `src/epd.c` is the display driver, with the pins; every other file in `src/` is an app.
- `src/image.c` is the foundation: it shows a picture sent over HTTP, nothing more.
  What makes pictures is built on top of it.
- `pico-ota` is a flake input, as `PICO_OTA_PATH` in the dev shell; pointing it at `../pico-ota` builds against that checkout.
- `tools/show` renders an HTML page, a Typst document or a picture file at the panel's size, in black and white, and sends it to `image`, or writes the preview instead.
  Only solid black and white survive, so a picture is checked in its preview before it is sent.
  Strokes under 2px and light text under 11px break up in the threshold.
- `tools/follow` shows the newest page of a folder, any file `tools/show` takes, once it changed, so a job that runs it every few minutes keeps the panel on the newest page.
  No such job runs while the panel is unplugged; plugged in again, a launchd job on the Mac runs `just follow ~/dev/dotagents/reflection/pages/images`.
- The `justfile` builds, flashes an app over Wi-Fi, and wraps `tools/show`.
