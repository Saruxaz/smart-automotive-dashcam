# Smart Automotive Dashcam System (`Saruxaz/smart-automotive-dashcam`)

ESP32-CAM hybrid smart automotive dashcam with loop recording, accelerometer-triggered impact clip locking (`>= 1.5 g`), and a local Wi-Fi browser interface (`192.168.4.1`) with no mobile app required.

## Web User Interface (`web-ui/dashcam_ui.html`)

Owned by **Sara Mohammad** (*Software & Web/Data Lead*).

### Features
- **Parked Safety Banner & Clock Display:** Reminds the user to use the interface only while parked and displays device/browser time.
- **Live Alignment Preview:** Toggleable center and horizon guide lines over the MJPEG stream (`http://192.168.4.1:81/stream`) for windshield aiming.
- **Clip Browser & Downloads:** Filter **All** or **Locked** clips and download files directly via `/download?file=...`.
- **Recording Pause & Clock Sync:** Pause/resume recording during downloads to avoid SD/PSRAM bus bottlenecks and sync the device clock from the browser.

### Expected Endpoints (Firmware Integration)
- `GET /api/status` — SD free/total space, clock string, recording pause state.
- `GET /api/files` — JSON list of recorded clips (`name`, `sizeMb`, `locked`, `timestamp`).
- `POST /api/sync-time?epoch=<seconds>` — Synchronizes device clock with browser epoch time.
- `POST /api/recording?state=pause|resume` — Pauses or resumes background loop recording.
- `GET /download?file=<filename>` — Downloads a clip from the microSD card.
- `http://192.168.4.1:81/stream` — Live MJPEG alignment preview stream.
