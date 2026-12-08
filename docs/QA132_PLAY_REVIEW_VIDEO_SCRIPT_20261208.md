# QA132 — Google Play izin inceleme çekim planı / DENETİM029
08.12.2026 — Taslak, gerçek çekim NOT_RUN. Tanıtım videosu değil, izin beyanı kanıtı. QA132 saha onaylı gerçek APK, paket/sürüm/commit/hash kaydı; Play sürümüne eşdeğer akış ayrıca doğrulanmalı. QA paketi Play ürünü diye sunulmaz. Gerçek cihaz, temiz test profili, kişisel adres/koordinat/hesap/lisans/zikir/telefon bildirimleri görünmez. Gerçek Android diyalogları kesilmez; İngilizce kısa altyazı, Türkçe UI, gerçek ses. Her izin beyanı için ayrı açık video/URL; süre aşağıdaki öneri, gerçek akışa göre uzatılır.

## A — Background location (öneri 2–4 dk)
1. 0:00–0:15 gerçek uygulama ve Ayarlar → İzin ve Erişim; konumsuz manuel vakit seçimi gösterilir.
2. 0:15–0:45 Akıllı Konum Sessizliği / Akıllı Cami Sessizliği etkinleştirme; sistem izninden önce gerçek belirgin açıklamanın tamamı, arka planda/ekran kapalı kullanım ve amaç; olumlu rıza ve Android ön plan/arka plan izin akışı gerçek sırasıyla. Reddetme seçeneği görünür; reddedildiğinde takip başlamadığını ayrı gerçek çekimde göster.
3. 0:45–1:40 test bölgesi/cami ile özelliği başlat, uygulamadan çık, gerçek kalıcı bildirim, ekran kapalı/arka plan davranışı, girişte sessizleşme ve çıkışta önceki ses profilinin dönmesi. Harici kamera ile kilitli ekran ve ses modu gerekiyorsa belgele; simüle edilmiş sonuç yok. Her iki akıllı sessizlik işlevi ayrı kanıtlanır.
4. 1:40–2:30 Ayarlar → İzin ve Erişim → Konum rızasını geri al; gerçek kapatma ve takip durumu, manuel vakit/alarm/zikir verisinin korunması; tekrar rıza otomatik takip başlatmamalı. Başlatılan seferîlik takibi ve duraklatma da ilgili izin kullanımı kapsamında ayrı kesitte gösterilir.
English captions: “Optional background location enables smart quiet modes even when the app is not in use.” “Consent is requested before access.” “Tracking stops when consent is withdrawn.” Yalnız gerçek sonuçla eşleşirse kullan.

## B — Foreground location service (öneri 1–2 dk)
Seferîlik Asistanı gerçek başlangıç ekranı, ön plan rızası/Android izni, kullanıcı açık başlatır, kalıcı bildirim, uygulama arka plana alınır, gerçek seyahat durumu ve bildirimden/uygulamadan durdurma. Başlatılmamış takip yok; özel adres maskele, gerçek rota ve gerçek izin sonucu korunur. Gerekiyorsa akıllı sessizlik konum FGS kullanımını ayrı çekimde göster.

## C — Media playback foreground service (öneri 1–2 dk)
Kişisel alarmı gerçek ileri saate kaydet, ilgili bildirim/kesin alarm izinlerini gerçek akışta göster, ana ekrandan çık ve ekranı kilitle, alarmın gerçekten sesli çalmasını ve Android bildirimi/tam ekran kontrolünü göster. Durdur eylemi sonrası ses ve ilgili servis bildirimi sonlanmalı; yalnız bildirim göstermek yeterli değil. Ses kaydı gerçek, müzik veya yapay alarm ekleme. Tam ekran/precise alarm ayrı Console beyanı gerekiyorsa gerçek akışa göre ayrıca kanıt.

## Teslim kapısı
MP4 H.264/AAC (ses gerekmeyen klip sessiz olabilir), okunaklı gerçek çözünürlük, tam oynatma, SHA256, süre, gerçek cihaz/Android/sürüm, çekim tarihi, hangi Console beyanına ait olduğu. Google Play Console güncel beyanı ve https://support.google.com/googleplay/android-developer/answer/9799150 ile https://support.google.com/googleplay/android-developer/answer/13392821 resmi şartları çekim öncesi teyit edilir. Bu taslak yeni politika doğrulaması veya saha PASS değildir. Eski üç MP4 destekleyici arşiv olarak korunur. Nihai QA132 gerçek çekim, reviewer erişilebilir HTTPS URL/no login/TLS/oynatma ve Console gerçek form kontrolü PRE-PLAY. Şu an video üretimi/yükleme, public main/deploy, CI yok.
