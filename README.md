# DS4Trackpad

**Turn your DualShock 4 touchpad into a smooth, native macOS trackpad.**

A lightweight menu bar utility (~5 MB RAM) written in pure Swift that converts DualShock 4 touchpad input into native macOS pointer movement, clicks, and smooth two-finger scrolling over **Bluetooth** and **USB** — without touching analog sticks or face buttons.

![Platform](https://shields.io)
![Language](https://shields.io)
![License](https://shields.io)
![RAM](https://shields.io)

---

## Why DS4Trackpad?

- **Built for Gaming & Desktop (Minecraft, 3D Games):** Emits both cursor coordinates and hardware relative deltas (`mouseEventDeltaX` / `mouseEventDeltaY`), so first-person camera movement and inventory UI work seamlessly.
- **Zero Stick Interference:** Unlike heavy full-controller mappers, analog sticks, triggers, and buttons remain completely untouched for native game input or mods (e.g., *Controllable*, *MidnightControls*).
- **Ultra-Lightweight:** No Electron, no background daemons, no third-party dependencies — runs silently in the menu bar using ~5 MB of memory.
- **Native Bluetooth Support:** Automatically requests Feature Report `0x02` to unlock DualShock 4 extended HID report `0x11` (78 bytes) over Bluetooth.

---

## Controls

| DualShock 4 Touchpad | macOS Action |
| :--- | :--- |
| **Move 1 finger** | Move cursor (with subpixel precision) |
| **Press with 1 finger** | Left-click & drag |
| **Press or tap with 2 fingers** | Right-click |
| **Swipe with 2 fingers** | Smooth vertical & horizontal scrolling |

### Menu Bar Features
- **Live Sensitivity Slider (`0.10x` – `1.20x`):** Adjust pointer speed in real time; saved automatically via `UserDefaults`.
- **Natural Scrolling Toggle:** Switch between standard and macOS natural scroll direction.
- **Click Anti-Jitter:** Built-in deadzone prevents cursor jump when physically pressing the touchpad down.

---

## Compatibility

| Device / Environment | Status |
| :--- | :--- |
| **DualShock 4 (v2) over Bluetooth** | **Tested & Working** (movement, left/right click, 2-finger scroll) |
| **DualShock 4 (v1) & USB** | **Supported** (standard HID report `0x01` / `0x05C4` matching included) |
| **Apple Silicon (M1/M2/M3/M4)** | **Tested & Working** |
| **Minecraft & 3D Games** | **Tested & Working** (camera look + inventory cursor) |
| **DualSense (PS5)** | **Not tested / Not supported yet** (different HID report layout) |

---

## Installation

### Option 1: Download Prebuilt App
1. Go to [**Releases**](../../releases) and download `DS4Touchpad-macOS.zip`.
2. Unzip and drag `TouchpadTray.app` into `/Applications/`.
3. **Bypass Gatekeeper (Ad-Hoc Signed App):** Because this app is not notarized with a paid Apple Developer ID, macOS will block the first launch. Run this command in Terminal to remove the quarantine flag:
   ```bash
   xattr -cr /Applications/TouchpadTray.app

