# Akıllı Araç İçi Kamera Sistemi (`Saruxaz/smart-automotive-dashcam`)

Döngüsel kayıt, ivmeölçer tetikli kaza/darbe video kilitleme (`>= 1.5 g`) ve harici mobil uygulama gerektirmeyen yerel Wi-Fi tarayıcı arayüzüne (`192.168.4.1`) sahip ESP32-CAM tabanlı hibrit araç içi kamera sistemi.

## Web Kullanıcı Arayüzü (`web-ui/dashcam_ui.html`)

Sorumlu: **Sara Mohammad** (*Yazılım ve Web/Veri Lideri*).

### Özellikler
- **Park Halinde Güvenlik Uyarısı ve Saat Göstergesi:** Arayüzün yalnızca araç park halindeyken kullanılmasını hatırlatır ve cihaz/tarayıcı saatini gösterir.
- **Canlı Hizalama Önizlemesi:** Ön cam montaj hizalaması için MJPEG akışı (`http://192.168.4.1:81/stream`) üzerinde açılıp kapatılabilen merkez ve ufuk çizgileri sunar.
- **Kayıt Tarayıcısı ve İndirme:** **Tümü** veya **Kilitli** videoları filtreler ve `/download?file=...` üzerinden doğrudan indirir.
- **Kayıt Duraklatma ve Saat Senkronizasyonu:** İndirme sırasında SD/PSRAM veri yolu yoğunluğunu azaltmak için kaydı duraklatıp sürdürür ve tarayıcı saatini cihazla eşitler.

### Beklenen Uç Noktalar (Donanım Yazılımı Entegrasyonu)
- `GET /api/status` — SD boş/toplam alanı, saat bilgisi, kayıt duraklatma durumu.
- `GET /api/files` — Kaydedilen videoların JSON listesi (`name`, `sizeMb`, `locked`, `timestamp`).
- `POST /api/sync-time?epoch=<seconds>` — Cihaz saatini tarayıcı epoch zamanıyla eşitler.
- `POST /api/recording?state=pause|resume` — Arka plandaki döngüsel kaydı duraklatır veya devam ettirir.
- `GET /download?file=<filename>` — microSD karttan video dosyası indirir.
- `http://192.168.4.1:81/stream` — Canlı MJPEG hizalama önizleme akışı.
