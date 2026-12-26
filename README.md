# TargetCam

Long-range live target camera system for Android — stream live video from the target over Wi-Fi (including 500 m+ links with MikroTik SXTsq Lite5) and analyze shot groups and scope adjustments directly on your phone.

Works 100% offline with no internet, SIM card, or cloud server required.


1. TC Live (TC-Live-*.apk) — Camera Sender (at the target)

Turns an Android phone (Android 8+) into a lightweight MJPEG camera server over Wi-Fi/Ethernet.

Default 1080p · 3 FPS · Q88 stream on port 8080 (/video)
1x / 3x lens lock (prevents wide-angle and auto lens switching)
1×–4× digital crop zoom on both lenses
AF lock, Flash, Dim screen, and live A4/A3 corner-marker preview
Skips frame encoding when no viewer is connected to save battery and heat
Symmetric icon HUD in both portrait and landscape


2. TargetCam (TargetCam-*.apk) — Main App (at the firing line)

Standalone offline Android app with bundled OpenCV.js — no browser or hosting needed.

Connects directly to http://<camera-ip>:8080/video (or uses the phone's built-in camera)
Angle correction (Warp image) for A4 (241×154 mm), A3 (356×233 mm), or Custom sheets
Manual Reference scale (mm) calibration for targets without corner markers
One-shot Auto-Group (without reference) and live diff shot detection (with Lock image)
1/10 MRAD and 1/4 MOA turret click adjustments (CLICKS)
Analysis tab: Total Shots, Group Size, Mean Radius, R95 / R99, Combine Group, and Export PNG
Automatic 2-column landscape layout when you turn the phone sideways
All groups, scale settings, and preferences are saved locally on the device
