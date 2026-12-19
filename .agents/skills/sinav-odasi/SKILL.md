---
name: sinav-odasi
description: Egemen'in Sınav Odası (GitHub Pages PWA) geliştirme kuralları.
---
# Sınav Odası Geliştirme Kuralları
- **Mimari:** Tek dosya statik HTML/CSS/JS (`index.html`, `admin.html`). Build aracı (npm/webpack/React) ekleme.
- **Güvenlik (KRİTİK):** Repo Public olduğu için HTML/JS içine ASLA Telegram Bot Token veya gizli anahtar koyma. Bildirimler yalnızca Apps Script (`APPS_SCRIPT_URL`) üzerinden gider.
- **Veri Okuma:** `Egemen_Gorev_Havuzu` için CSV Export (`export?format=csv`) öncelikli, GViz JSON yedekli yapıyı koru.
- **Hafta Ayracı:** Türkçe Google Sheets locale hatası nedeniyle çoklu haftalarda virgül değil daima `+` (`13+14`) kullan.
- **Hedef Kitle & UX:** 3. sınıf öğrencisi (8,5 yaş), iPad Safari tam ekran (PWA). Her zaman 3 şık (A, B, C), 2 adımlı cevap onayı ve Gece/Gündüz modu korunsun.
