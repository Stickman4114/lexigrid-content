# LexiGrid — Uygulama Güncellemeden (OTA) İçerik Yayınlama Rehberi

Bu klasördeki yapıyı ücretsiz bir **GitHub Pages** reposuna koyduğunda, Google Play Store'a yeni APK atmadan:
- Yeni Türkçe / İngilizce bölümler ekleyebilir,
- Yeni Ülke / Harika kartpostalları ve 9:16 arka plan görselleri yayınlayabilir,
- Ana ekran arka planını bayramlara, mevsimlere veya istediğin özel görsele manuel olarak değiştirebilirsin.

## 1. İlk Kurulum (Sadece 1 Kez)
1. GitHub'da **public** bir repo oluştur (örnek: `lexigrid-content`).
2. Bu klasördeki `manifest.json` dosyasını ve oyundaki şu güncel dosyaları reponun köküne kopyala:
   - `Assets/_Project/Resources/WorldTour/WorldTourConfig.json` -> `WorldTourConfig.json`
   - `Assets/_Project/Resources/Levels/levels_tr.json` -> `levels_tr.json`
   - `Assets/_Project/Resources/Levels/levels_en.json` -> `levels_en.json`
3. GitHub repo ayarlarından **Settings -> Pages -> Branch: main / root -> Save** yap.
   - Yayın adresin şöyle olur: `https://KULLANICI_ADIN.github.io/lexigrid-content/manifest.json`
4. Unity projesinde `Assets/_Project/Scripts/Core/RemoteContentConfig.cs` dosyasını aç ve `ManifestUrl` alanına kendi adresini yapıştır.

## 2. Sonradan Yeni Bölüm / Kartpostal Ekleme
1. `levels_tr.json` ve `levels_en.json` içine yeni bölümleri (örn. 51–60) ekle.
2. `WorldTourConfig.json` içine yeni harikayı/bölgeyi ekle.
3. Yeni harikanın 9:16 görselini `images/landmarks/yeni_harika_id.jpg` olarak yükle ve `manifest.json` içindeki `landmarkImages` listesine ekle.
4. `manifest.json` içindeki `contentVersion` sayısını 1 artır (ör. `1` -> `2`), değişen dosyaların `version` değerini artır (`"1"` -> `"2"`) ve commit/push yap.
5. Oyuncular oyunu internet varken açtığında yeni içerik arka planda otomatik indirilir ve ekranda `updateNoteTr` / `updateNoteEn` bildirimi görünür.

## 3. Ana Ekran Arka Planını Değiştirme (Bayram / Mevsim / Manuel)
1. 9:16 dikey görseli `images/home/yeni_ana_ekran.jpg` olarak yükle.
2. **Belirli tarih aralığı için:** `homeBackdrop.rules` içinde `startDate` (`YYYY-MM-DD`), `endDate`, `imageUrl` yaz ve `"enabled": true` yap.
3. **Süresiz manuel değiştirmek için:** `homeBackdrop.defaultImageUrl` alanına `"images/home/yeni_ana_ekran.jpg"` yaz (ve `defaultImageVersion` değerini artır).
4. `contentVersion` değerini 1 artır ve push yap.
