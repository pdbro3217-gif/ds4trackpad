# DS4Trackpad

**Turn your DualShock 4 touchpad into a smooth, native macOS trackpad.**

A lightweight menu bar utility (~5 MB RAM) written in pure Swift that converts DualShock 4 touchpad input into native macOS pointer movement, clicks, and smooth two-finger scrolling over **Bluetooth** and **USB** — without touching analog sticks or face buttons.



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

## Installation & Privacy Setup (macOS)

1. Download `DS4Touchpad-macOS.zip` from [**Releases**](../../releases), unzip it, and drag `TouchpadTray.app` into `/Applications/`.
2. **Allow Unidentified Developer (Gatekeeper):**
   - Double-click `TouchpadTray.app` in `/Applications/` — macOS will show a warning that the developer cannot be verified. Click **Done / Cancel**.
   - Open **System Settings → Privacy & Security**, scroll down to the **Security** section, and click **Open Anyway** next to `TouchpadTray`.
   - *(Alternative via Terminal: run `xattr -cr /Applications/TouchpadTray.app`)*
3. **Grant Required Privacy Permissions:**
   Stay in **System Settings → Privacy & Security** and add `/Applications/TouchpadTray.app` to **both** sections:
   - **Input Monitoring:** Click `+`, choose `/Applications/TouchpadTray.app`, and switch it **On**.
   - **Accessibility:** Click `+`, choose `/Applications/TouchpadTray.app`, and switch it **On**.
4. **Restart the App:**
   Quit `TouchpadTray` from the menu bar icon (`Quit`) and open it again from `/Applications/` so the new permissions take effect.
   Co-authored-by: Gemini
