# TargetCam

Long-range target camera system for Android (works 100% offline over Wi-Fi — no SIM or internet needed). Download both APKs under [Releases](../../releases/latest).

## Features

**TC Live** (`TC-Live-*.apk` — *camera at the target*)
- Streams `1080p · 3 FPS` MJPEG video over Wi-Fi/Ethernet (port `8080`)
- `1x` / `3x` lens lock + `1×–4×` digital zoom
- AF lock, flash, screen dim, and live A4/A3 marker preview

**TargetCam** (`TargetCam-*.apk` — *viewer & analyzer*)
- Connects directly to `http://<camera-ip>:8080/video` (or built-in camera)
- Angle correction (`Warp image`) for `A4`, `A3`, or `Custom` sheets + manual `Reference scale (mm)`
- `Auto-Group` (one-shot or live diff with `Lock image`)
- `1/10 MRAD` and `1/4 MOA` click adjustments
- `Analysis`: `Group Size`, `Mean Radius`, `R95` / `R99`, `Combine Group`, and `Export PNG`
- Portrait & 2-column landscape layout
file:///c%3A/Users/Karl-Magnus/TargetCam/targetcam_a4_markers.png

<img width="1600" height="920" alt="image" src="https://github.com/user-attachments/assets/8625e9d3-1805-45ce-b8b1-b7c1a7e3372b" />


## Parts (500 m+ setup)

- 2× Android phones (Android 8+)
- 2× **MikroTik SXTsq Lite5 (`RBSXTsq5nD`)** with included passive PoE injectors
- 2× USB-C PD power banks (with 15 V support)
- 2× **USB-C → DC 15 V (`5.5×2.1 mm`, center positive)** adapters
- 1× **TP-Link `TL-WR802N`** Wi-Fi AP (at the firing line)
- 1× **USB-C → Ethernet (PD pass-through)** adapter (for the target phone)
- Cat5e/Cat6 Ethernet cables

> Never plug a phone or router into the **`PoE`** port of the injector — only the MikroTik antenna.


