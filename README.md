# Smart Automotive Dashcam System (`Saruxaz/smart-automotive-dashcam`)

ESP32-CAM hybrid smart automotive dashcam with loop recording, accelerometer-triggered impact clip locking (`>= 1.5 g`), and a local Wi-Fi browser interface (`192.168.4.1`) with no mobile app required.

- **English Documentation:** [README_EN.md](README_EN.md)
- **Türkçe Dokümantasyon:** [README_TR.md](README_TR.md)
- **Web Interface:** [web-ui/dashcam_ui.html](web-ui/dashcam_ui.html)

## Software & Web/Data Lead (`Sara Mohammad`)
- Local browser UI over the ESP32-CAM Wi-Fi AP (`192.168.4.1`) for live alignment preview, clip filtering (`All` / `Locked`), file downloads (`/download?file=...`), recording pause control (`/api/recording`), and browser-to-device clock synchronization (`/api/sync-time`).
