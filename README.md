# Kymco Xciting 400i - Keyless Smart Controller

A smart keyless controller project for the **Kymco Xciting 400i** built around an **ESP32**, an **R503 fingerprint sensor**, and **Siri Shortcuts** integration.

![Kymco Xciting 400i Keyless](screenshots/hero-keyless-esp32-r503-siri.svg)

## What it is

This project adds a modern keyless control layer to the scooter:
- Fingerprint-based unlock/start flow (R503)
- Siri/Shortcuts commands for dashboard/ignition/start actions
- Local web control panel served by the ESP32 (no external internet required)
- Safe relay control logic with timing protections
- Deep sleep + wake on fingerprint touch (interrupt)

## Highlights

- ESP32-based controller
- R503 fingerprint sensor support (enroll/manage/auth)
- Siri Shortcuts compatible endpoints
- Mobile-friendly web UI
- Designed for low-power idle with wake-on-touch

## Notes

- This repository intentionally contains **project overview and screenshots only** (no source code).
- Hardware wiring and firmware details are kept private.

## Credits

Built by **Zakaria Souli**.
