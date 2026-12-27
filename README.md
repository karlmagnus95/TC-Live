# TargetCam

Long-range target camera system for Android (works 100% offline over Wi-Fi — no SIM or internet needed). Download both APKs under [Releases](../../releases/latest).

## Features

**TC Live** (`TC-Live-*.apk` — *camera at the target*)
- Streams 1080p MJPEG video over Wi-Fi/Ethernet 
- AF lock, flash, screen dim, and live A4/A3 marker preview

<img width="3508" height="2480" alt="targetcam_a4_markers" src="https://github.com/user-attachments/assets/44c15f87-55c6-40cd-8397-54f5a55967f9" />


**TargetCam** (`TargetCam-*.apk` — *viewer & analyzer*)
- Connects directly to `http://<camera-ip>:8080/video` (or built-in camera)
- Angle correction (`Warp image`) for `A4`, `A3`, or `Custom` sheets + manual `Reference scale (mm)`
- `Auto-Group` (one-shot or live diff with `Lock image`)
- `1/10 MRAD` and `1/4 MOA` click adjustments
- `Analysis`: `Group Size`, `Mean Radius`, `R95` / `R99`, `Combine Group`, and `Export PNG`


<img width="1600" height="920" alt="image" src="https://github.com/user-attachments/assets/8625e9d3-1805-45ce-b8b1-b7c1a7e3372b" />


## Parts (500 m+ setup)

- 2× Android phones
- 2× **MikroTik SXTsq Lite5 (`RBSXTsq5nD`)** with included passive PoE injectors
- 2× USB-C PD power banks (with 15 V support)
- 2× **USB-C → DC 15 V (`5.5×2.1 mm`, center positive)** adapters
- 1× **TP-Link `TL-WR802N`** Wi-Fi AP (at the firing line)
- 1× **USB-C → Ethernet (PD pass-through)** adapter (for the target phone)
- Cat5e/Cat6 Ethernet cables

> Never plug a phone or router into the **`PoE`** port of the injector — only the MikroTik antenna.


