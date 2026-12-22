# TnfsMobil
sage_final_project
TnfsMobil — ZX Vault (Spectranet Mobile)

Ders / Sınav Bilgisi:SAGE2002 — Mobil Programlama Final Sınav Teslimi  
Öğrenci Numarası:2030250010  
Hedef Platform:Android 14 (API 34+)  

 Proje Özeti
ZX Vault (TnfsMobil), retro ZX Spectrum kullanıcılarının `.tap` ve `.sna` formatındaki (maksimum 128KB) kaset ve snapshot dosyalarını mobil cihazları üzerinden yönetebilmelerini, yükleyebilmelerini ve Spectranet ağı üzerinden transfer edebilmelerini sağlayan modern bir mobil dosya transfer uygulaması tasarımıdır.

Klasör Yapısı
- `Work/` — Proje özeti, amaç, hedef kitle, kullanıcı senaryoları, gereksinim analizi ve MVP tanımı
- `design/` — Wireframe, User Flow, ekran geçiş (Navigation) şeması, bileşen açıklamaları ve dikey/yatay ekran tasarımları
- `AI/` — Tasarım sürecinde kullanılan tüm yapay zekâ prompt'ları

 Ekranlar
1. Home / Server: Sunucu durumu (`Status: Online`), aktif dosya ve boyut limit kartları, Google ile giriş butonu ve `speccy connect zx.tr:80` kopyalama alanı.
2. ZX Vault: `.tap` / `.sna` dosya yükleme alanı (Tap to Upload / Browse Storage) ve renk kodlu kalan gün rozetli aktif dosya listesi.
3. Settings & Profile: Ağ istatistikleri, depolama kullanım çubuğu, bildirim/önbellek ayarları ve çıkış aksiyonu.
