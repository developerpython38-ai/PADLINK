# Architecture — Universal Smartphone-to-PC Game Controller ("PadLink")

## 1. High-Level Architecture

```
┌─────────────────────────────────────────┐       Low-Latency WebSocket       ┌──────────────────────────────────────────────┐
│   Smartphone Client (Android / iOS)     │  ◄──────────────────────────────► │         Windows PC Companion App             │
│   Installable Landscape PWA             │   Wi-Fi LAN / USB Tether / BT PAN │         Python 3.11 + aiohttp                │
│                                         │   + optional ADB USB reverse      │                                              │
│  • Home Screen & Game Library           │                                   │  • HTTP Server (serves Dashboard & Mobile)   │
│  • Multi-touch Analog Joysticks         │   JSON / compact state packets    │  • WebSocket Hub (PIN auth, heartbeat/RTT)   │
│  • Game-Specific Layouts (15 profiles)  │   (60–120 Hz + immediate events)  │  • Virtual Xbox 360 Manager (vgamepad)       │
│  • Custom Drag-and-Drop Layout Editor   │                                   │    └─ ViGEmBus Kernel Driver (XInput 1–4)    │
│  • Haptics / Rumble Receiver            │  ◄── Rumble L/R feedback events   │  • Live Game Detector (psutil + pywin32)     │
│  • Themes, Opacity, Scale, Wake Lock    │                                   │  • QR Code & Multi-Interface IP Discovery    │
└─────────────────────────────────────────┘                                   └──────────────────────────────────────────────┘
```

## 2. Technology Choices & Rationale

| Layer | Choice | Rationale |
|---|---|---|
| **Virtual Gamepad** | **ViGEmBus** + Python `vgamepad` (`VX360Gamepad`) | Produces genuine **XInput Xbox 360 controllers** recognized natively by Steam, Epic, Xbox App, EA App, Rockstar Launcher, and virtually every PC game. Supports full 16-bit analog sticks, 8-bit analog triggers, all digital buttons, D-pad, force-feedback rumble callbacks, and up to 4 simultaneous players. |
| **PC Companion Backend** | **Python 3.11 + `aiohttp` + `psutil` + `pywin32` + `qrcode`** | Runs immediately on this Windows system with **no compiler required** (note: only .NET Runtimes 6/8 are installed, without the .NET SDK). `aiohttp` serves both the REST/static UIs and low-latency WebSockets on a single port (`8765`), avoiding CORS issues and extra processes. |
| **PC Desktop UI** | **Web Control Center** (auto-launched in Edge `--app` window or default browser) | Premium dark gaming dashboard displaying live QR pairing code, PIN, network interface selector (Wi-Fi / USB Tether / Bluetooth PAN), connected devices with real-time RTT latency, live virtual controller input visualizer, game detector status, and rumble test. |
| **Mobile Controller** | **Cross-Platform PWA** (HTML5 + CSS3 + Vanilla ES6 + Pointer Events) | Works immediately on **both Android and iPhone** by scanning the QR code — zero App Store, Xcode, or Android Studio friction. Supports fullscreen landscape mode, multi-touch simultaneous inputs, smooth spring-centered analog sticks, `navigator.vibrate()` haptics, Screen Wake Lock, and offline-capable Service Worker + `localStorage` custom layouts. |
| **Transport** | **WebSocket (`ws://`) over TCP_NODELAY** | Persistent bidirectional channel with sub-5 ms typical LAN RTT, immediate button press/release transmission, 60 Hz analog throttling (only sends when changed), ping/pong latency measurement, and server-to-client rumble + auto-profile switching. |

## 3. Connectivity Options

1. **Wi-Fi (Default / Recommended)**
   - Both PC and phone join the same LAN / mobile hotspot.
   - Scan the QR code on the PC dashboard (embeds URL + pairing PIN).
   - Automatic reconnection with exponential backoff and saved PIN.
2. **USB (Lowest Latency, Zero Wi-Fi Interference)**
   - **Android / iPhone USB Tethering**: Enable USB tethering on the phone; the PC dashboard automatically lists the USB network interface IP so you can generate a QR code for the wired link.
   - **Android ADB Reverse**: Run `usb_android_bridge.bat` to execute `adb reverse tcp:8765 tcp:8765` and connect to `http://127.0.0.1:8765/mobile/`.
3. **Bluetooth**
   - **Bluetooth PAN (Personal Area Network) / Tethering**: Pairs phone and PC over Bluetooth networking and uses the exact same PadLink transport.
   - *Note*: Direct native BLE HID Xbox gamepad emulation from a phone browser is restricted by mobile OS sandboxes and Windows Bluetooth peripheral APIs; Bluetooth PAN provides reliable compatibility without custom phone drivers.

## 4. Security & Pairing

- On startup, the PC server generates a **4-digit pairing PIN** (persisted in `pc_config.json`, rotatable from the dashboard).
- Devices authenticate immediately after opening the WebSocket via `{ "t": "auth", "pin": "1234", "name": "Phone", "deviceId": "..." }`.
- Reconnecting devices retain their `deviceId` and reclaim their assigned player slot (`P1`–`P4`) when available.
- Optional "Disable PIN on trusted LAN" toggle in PC settings.

## 5. Low-Latency Wire Protocol

### Client → Server
- **Auth**: `{"t":"auth","pin":"1234","name":"iPhone","deviceId":"uuid"}`
- **Full State** (`state`):
  ```json
  {
    "t": "s",
    "seq": 1042,
    "lx": 0.0, "ly": 0.72,
    "rx": -0.15, "ry": 0.0,
    "lt": 0.0, "rt": 1.0,
    "b": ["A", "RT"]
  }
  ```
  - `lx`, `ly`, `rx`, `ry`: normalized floats `[-1.0, 1.0]` mapped to XInput `[-32768, 32767]`.
  - `lt`, `rt`: normalized floats `[0.0, 1.0]` mapped to XInput `[0, 255]`.
  - `b`: active digital button IDs (`A, B, X, Y, LB, RB, BACK, START, GUIDE, LS, RS, DU, DD, DL, DR`).
- **Heartbeat**: `{"t":"ping","ts":1735225000000}` → Server replies `{"t":"pong","ts":...}`.
- **Profile Override**: `{"t":"profile","id":"gta5"}`.
- **Reset Inputs**: `{"t":"reset"}`.

### Server → Client
- **Welcome**: `{"t":"welcome","player":1,"profile":"universal","profiles":[...],"autoSwitch":true,"rumble":true}`
- **Rumble**: `{"t":"rumble","large":200,"small":120}` (0–255 from XInput game force feedback)
- **Active Profile Push**: `{"t":"profile","id":"god_of_war","reason":"auto"}`
- **Pong**: `{"t":"pong","ts":...}`

## 6. Module Layout

- `pc_app/config.py` — Configuration, PIN management, persistence.
- `pc_app/protocol.py` — Message validation, state normalization, button mappings.
- `pc_app/profiles.py` — Universal + 14 dedicated game profiles (labels, macros/chords, layout coordinates, process exe patterns, themes).
- `pc_app/gamepad_manager.py` — Up to 4 virtual Xbox 360 controllers via `vgamepad` (with graceful simulation fallback if ViGEmBus is absent during testing).
- `pc_app/game_detector.py` — Background thread polling running processes & active foreground window title via `psutil` + `pywin32`.
- `pc_app/network_utils.py` — Network interface classification (Wi-Fi / Ethernet / USB Tether / Bluetooth PAN) and QR code generation.
- `pc_app/main.py` — `aiohttp` HTTP + WebSocket server, dashboard REST API, static asset hosting, Edge app-mode launcher.
- `web/dashboard/` — Windows PC Companion Control Center UI.
- `web/mobile/` — Smartphone Controller PWA (home screen, game selector, multi-touch controller, drag-and-drop layout editor).
- `tests/test_server.py` — Automated verification suite.
