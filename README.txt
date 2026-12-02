ARABATAKIP v1.2 - YAYIN PAKETI

GitHub Pages'e yükleme:
1. GitHub'daki ArabaTakip repository'sini aç.
2. Add file > Upload files seç.
3. Bu klasördeki DOSYALARIN TAMAMINI (index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png) repository'nin kök dizinine yükle.
4. Commit changes ile kaydet.
5. Settings > Pages bölümünde mevcut GitHub Pages ayarını değiştirmeden kontrol et.
6. Yayınlanan siteyi Safari'de aç; iPhone'da Paylaş > Ana Ekrana Ekle.

ÖNEMLİ:
- Uygulama v1.0 ile aynı localStorage anahtarını kullanır; aynı tarayıcı/origin üzerindeki mevcut kayıtları korumak üzere hazırlanmıştır.
- Yayına geçmeden önce v1.0 içinden Yedek indir ile JSON yedeği alın.
- Veriler cihaz/tarayıcı içinde tutulur. Bu sürümde hesap, sunucu veritabanı ve cihazlar arası bulut eşitleme YOKTUR.
- Service worker HTTPS üzerinden (GitHub Pages gibi) çalışır; çevrimdışı uygulama kabuğunu önbelleğe alır.
- Bildirimler/background push bu sürümde etkin değildir.
