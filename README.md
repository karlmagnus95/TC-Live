# TargetCam

Long-range live target camera system for Android — stream live video from the target over Wi-Fi (including **500 m+** links with **MikroTik SXTsq Lite5**) and analyze shot groups and scope adjustments directly on your phone.

Works **100% offline** with no internet, SIM card, or cloud server required.

---

## Apps (Download from [Releases](../../releases/latest))

### 1. **TC Live** (`TC-Live-*.apk`) — *Camera Sender (at the target)*
Turns an Android phone (Android 8+) into a lightweight MJPEG camera server over Wi-Fi/Ethernet.
- Default **`1080p · 3 FPS · Q88`** stream on port **`8080`** (`/video`)
- **`1x` / `3x` lens lock** (prevents wide-angle and auto lens switching)
- **`1×–4×` digital crop zoom** on both lenses
- **AF lock**, **Flash**, **Dim screen**, and live A4/A3 corner-marker preview
- Skips frame encoding when no viewer is connected to save battery and heat
- Symmetric icon HUD in both portrait and landscape

### 2. **TargetCam** (`TargetCam-*.apk`) — *Main App (at the firing line)*
Standalone offline Android app with bundled **OpenCV.js** — no browser or hosting needed.
- Connects directly to `http://<camera-ip>:8080/video` (or uses the phone's built-in camera)
- **Angle correction (`Warp image`)** for **`A4` (`241×154 mm`)**, **`A3` (`356×233 mm`)**, or **`Custom`** sheets
- **Manual `Reference scale (mm)`** calibration for targets without corner markers
- **One-shot `Auto-Group`** (without reference) and **live diff shot detection** (with **`Lock image`**)
- **`1/10 MRAD`** and **`1/4 MOA`** turret click adjustments (**`CLICKS`**)
- **Analysis tab:** `Total Shots`, `Group Size`, `Mean Radius`, **`R95` / `R99`**, `Combine Group`, and **`Export PNG`**
- Automatic **2-column landscape layout** when you turn the phone sideways
- All groups, scale settings, and preferences are saved locally on the device

---

## Quick Setup

1. Download and install **`TC-Live-*.apk`** on the target phone and **`TargetCam-*.apk`** on your viewing phone (allow *Install unknown apps* when prompted).
2. Connect both phones to the same local Wi-Fi network (or MikroTik PtP link).
3. Open **TC Live** and tap **Start**. Note the stream URL (e.g. `http://10.0.0.8:8080/video`).
4. Open **TargetCam**, enter the **Video URL**, tap **Connect**, set **Caliber / Range / Unit**, and tap **Continue to camera**.

---

## Long-Range Setup (500 m+ with MikroTik)

- **Link:** `2× MikroTik SXTsq Lite5 (RBSXTsq5nD)` with included passive PoE injectors (`10–30 V`)
- **Power:** USB-C PD power banks + `USB-C → DC 15 V (5.5×2.1 mm, center positive)` adapters
- **At the target:** `TC Live` phone connected via a **`USB-C → Ethernet (PD pass-through)`** adapter to the injector's **`LAN`** port *(or a small Wi-Fi AP)*
- **At the firing line:** `TP-Link TL-WR802N` (AP mode) connected to the injector's **`LAN`** port

> **Warning:** Never plug a phone, router, or camera into the **`PoE`** port of the injector — only the MikroTik antenna goes there.

---

## Notes
- **Android only** (Android 8.0 / API 26+) for APK installation.
- Always update by downloading the latest APK from **Releases** and tapping **Update** — saved groups and settings are preserved.
