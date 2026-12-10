# AirLab — Wireless Lab Simulator

AirLab is a browser-based **virtual wireless lab**. This Option A release provides a working, local-first simulator for managing virtual ESP32 profiles, Wi-Fi access points and BLE peripherals, then running repeatable discovery scenarios against those profiles.

## What works in this release

- Dashboard with per-lab device and test summaries.
- Multiple laboratories (create and switch between labs).
- Workspace topology with selectable and draggable virtual device cards.
- Add, edit, clone, enable/disable and delete ESP32, Wi-Fi and BLE profiles.
- Configure simulated MAC addresses, RSSI, Wi-Fi channel/security and BLE service labels.
- Deterministic discovery scenario runner with saved results and test history.
- CSV report export and JSON lab export/import.
- Browser localStorage persistence; no account or server required.
- Responsive desktop/tablet/mobile layout.

## Important simulation boundary

This release is a **software-level simulation**. It does not execute ESP32 firmware binaries, emulate ESP32 silicon, transmit or receive real Wi-Fi/Bluetooth radio signals, create real access points, advertise real BLE services, or capture over-the-air packets. The discovery test engine evaluates the virtual device profiles and their configured RSSI values. Results are intended for repeatable application-logic testing and education, not as proof of real-world radio behaviour.

## Requirements

- Node.js 20.19+ or 22.12+ recommended (Node.js 22 LTS is a good choice)
- npm

## Run locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (normally `http://localhost:5173`).

## Production build

```bash
npm run build
npm run preview
```

The production-ready static site is generated in `dist/` and can be deployed to any static hosting provider. For Railway, use a static/Nixpacks or Docker deployment that serves the `dist` directory; no Python backend is required for this Option A version.

## Data and portability

Lab data is saved in the current browser's localStorage. Use **Export lab** to download a JSON backup and **Import** in the Workspace or Settings to restore it on another browser/computer. Test reports can be exported as CSV.

## Project structure

```text
src/
  App.tsx       Main application and virtual simulation logic
  main.tsx      React entry point
  styles.css    AirLab interface and responsive styling
```

## Next engineering stage

A later Option B integration can add a server-side ESP32 firmware emulator and a radio abstraction that injects controlled virtual scan events into compatible firmware. That is a separate capability and is not included in this release.
