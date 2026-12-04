# FioreMatch: derlenmiş sürümler

Bu depo uygulamanın **kaynak kodunu içermez**. Yalnızca derlenmiş paketler burada:

| Dosya | İçerik |
|---|---|
| `FioreMatch-1.0-play-upload.aab` | Google Play'e yüklenecek paket (upload anahtarıyla imzalı) |
| `FioreMatch-1.0-release.apk` | Doğrudan kurulum için APK (v2 imzalı) |
| `fiorematch-steam.zip` | Steam mağaza görselleri ve metinleri |

Canlı site (`www.fiorematch.com`) Vercel'de yayında. Bu depo GitHub Pages ile yayınlanmamalı.
`CNAME` dosyası, `github.io` adresini Vercel'deki siteye yönlendirdiği için tutuluyor;
`_config.yml` ise APK/AAB/ZIP dosyalarının ve `quest/` klasörünün Pages'e hiç kopyalanmamasını sağlıyor.

## Paket bilgileri (1.0)

- Paket adı: `com.fiorematch.app`, versionCode `1`, versionName `1.0`
- minSdk 24, targetSdk 36
- Capacitor kabuğu: uygulama `https://fiorematch.com` adresini WebView'da açıyor

## Bilinen sorunlar (kaynak kodda düzeltilmesi gerekiyor)

1. **Açılışta dış tarayıcıya atma riski.** `capacitor.config.json` içindeki `server.url` değeri
   `https://fiorematch.com`, ancak bu adres `https://www.fiorematch.com/` adresine 301 ile yönleniyor.
   `allowNavigation` listesinde yalnızca `fiorematch.com` var. Capacitor, izin listesinde olmayan
   `www` alan adına gidişi uygulama dışındaki tarayıcıda açar. Düzeltme:
   ```json
   "server": {
     "url": "https://www.fiorematch.com",
     "allowNavigation": ["fiorematch.com", "www.fiorematch.com"]
   }
   ```
2. **Push bildirimleri için Firebase yapılandırması yok.** `@capacitor/push-notifications` eklentisi
   paketin içinde, ama pakette `google_app_id` değeri bulunmuyor (`google-services.json` eklenmemiş).
   Bu durumda `PushNotifications.register()` çağrısı Android'de başarısız olur veya uygulamayı çökertir.
   Düzeltme: Firebase konsolundan `google-services.json` dosyasını indir, `mobile/android/app/` klasörüne koy
   ve yeniden derle.
3. `android:allowBackup="true"` açık. Oturum çerezleri cihaz yedeğine girebilir.
   `false` yapılması önerilir.

Bu düzeltmelerden sonra yeni sürümde **versionCode** artırılmalı (ör. `2`).

## Meta Quest sürümü

`quest/` klasöründe Quest (Horizon OS) için ayrı bir Capacitor kabuğu var: hedef API 34, Firebase yok,
doğrudan `www.fiorematch.com` açılıyor. Kurulum, imzalama ve mağaza adımları: [`quest/META-QUEST-TR.md`](quest/META-QUEST-TR.md).
İmzalı APK: Actions → "FioreMatch - Meta Quest RELEASE APK".
