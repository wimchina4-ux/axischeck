# AxisCheck v2 — Local Biomechanical Posture & Ocular Fatigue Monitor

AxisCheck is a zero-cloud, browser-based ergonomic monitor built for students spending long hours studying on laptops. It runs two computer vision models locally in WebAssembly to track neck/cervical drop, upper-back rounding, shoulder tilt, screen proximity, and Eye Aspect Ratio (EAR) blink fatigue—without sending a single video frame to any server.

## Live Demo
[Launch AxisCheck](https://<your-username>.github.io/axischeck) *(Update with your GitHub Pages link)*

## Key Features
- **100% Local WebAssembly Vision:** Powered by MediaPipe `PoseLandmarker` and `FaceLandmarker` running directly in the browser with automatic GPU-to-CPU fallback and zero API keys.
- **Full Upper-Body & Ocular Telemetry:** Tracks Cervical Drop, Upper Back / Spine Alignment, Shoulder Tilt, Screen Proximity, Blink Rate (BPM), and Eye Strain.
- **Auto-Calibration & 3s Neutral Calibration:** Automatically learns the user's natural seating baseline on startup, with a 3-second manual recalibration option.
- **Web Audio Alerts & Timed Study Sessions:** Configurable grace timer with a subtle two-tone posture reminder beep, built-in 15/25/45/60-minute study sessions, and a 20-20-20 eye-break timer.
- **Clinical Session Summary & Local History:** Generates a post-session report card (letter grade, posture breakdown, incident counts, ergonomic tips), exports full CSV telemetry, and saves past sessions in `localStorage`.
- **Judge Demo Mode:** Built-in synthetic telemetry simulator (`Optimal`, `Tech Neck`, `Upper Back Rounding`, `Eye Fatigue`) so anyone can test all features without a webcam.

## How to Run Locally
No build step or API keys required:
1. Clone this repository.
2. Open `index.html` via a local web server (e.g., VS Code Live Server or `python3 -m http.server 8000`).
3. Click **Start Webcam** or **Judge Demo Mode**.

## AI Disclosure
AI coding assistance (Gemini) was used to help scaffold the UI layout, Web Audio synthesizer, and MediaPipe WebAssembly integration. All feature requirements, ergonomic scoring calibration, testing, and debugging were directed and verified by the author.
