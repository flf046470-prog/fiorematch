# FioreMatch: Meta Quest mağazası hazırlığı

Bu klasör, FioreMatch'in Meta Quest (Horizon OS) için **2D panel uygulaması** sürümünü içerir.
Uygulama, telefondaki gibi `https://www.fiorematch.com` sitesini kendi penceresinde açar.

## Telefon sürümünden farkları

| | Telefon (Play) | Quest |
|---|---|---|
| Hedef Android | API 36 | **API 34**: Meta, 1 Mart 2026'dan sonra oluşturulan uygulamalar için bunu şart koşuyor |
| En düşük Android | API 24 | API 32 (Quest 2 ve sonrası) |
| Açılan adres | `fiorematch.com` (www'ye yönleniyor, sorunlu) | `www.fiorematch.com` (doğrudan) |
| Push bildirimi / Firebase | Var | **Yok**: Quest'te Google Play Hizmetleri bulunmuyor |
| Yedekleme (`allowBackup`) | Açık | Kapalı |
| İzinler | 6 izin | Yalnızca İnternet |
| Pencere | Dikey/serbest | Yatay panel, varsayılan 1280×800 dp |

## 1. İmza anahtarı oluştur (bir kez)

Quest sürümü için ayrı bir anahtar oluştur. Bu dosyayı ve şifresini **kaybetme**: güncellemeler aynı anahtarla imzalanmak zorunda.
Java yüklü bir bilgisayarda:

```bash
keytool -genkeypair -v -keystore fiorematch-quest.jks -alias fiorematch-quest \
  -keyalg RSA -keysize 2048 -validity 10000
base64 -w0 fiorematch-quest.jks > fiorematch-quest.jks.b64   # macOS: base64 -i fiorematch-quest.jks
```

## 2. GitHub'a gizli değerleri ekle

`fiorematch` deposunda **Settings → Secrets and variables → Actions → New repository secret**:

| Ad | Değer |
|---|---|
| `FIOREMATCH_QUEST_KEYSTORE_BASE64` | `fiorematch-quest.jks.b64` dosyasının içeriği |
| `FIOREMATCH_QUEST_KEYSTORE_PASSWORD` | Anahtar deposu şifresi |
| `FIOREMATCH_QUEST_KEY_ALIAS` | `fiorematch-quest` |

## 3. APK'yı üret

İş akışı `main` dalına birleştirildikten sonra **Actions → "FioreMatch - Meta Quest RELEASE APK" → Run workflow** yolunu izle.
`version_code` olarak ilk yüklemede `1` gir, sonraki her yüklemede bir artır.
İş bitince sayfanın altında **FioreMatch-Quest-RELEASE** dosyası görünür; içinden APK çıkar.

## 4. Meta geliştirici panelinde

Organizasyon: https://developers.meta.com/vr/manage/organizations/1450588338137531/

1. **Create New App**: ad `FioreMatch`, platform **Meta Horizon Store**.
2. **Distribution → Release Channels → ALPHA**: APK'yı yükle. Kendi hesabını test kullanıcısı olarak ekle ve Quest'te deneyip kontrol et:
   giriş, keşfet, mesajlaşma, klavye, fotoğraf yükleme.
3. **Store → Details**: aşağıdaki metinleri ve görselleri doldur.
4. **Data Use Checkup** ve **Data Protection Assessment** formlarını doldur.
5. **Age rating (IARC)**: tanışma uygulaması olduğu için **18+** seçilmeli.
6. Uygulamada reklam varsa reklam öz beyan formunu doldur.
7. **Submit for Review**.

> Not: Meta'nın içerik kurallarında tanışma uygulamalarıyla ilgili ek koşullar olabilir
> (yaş doğrulama, kullanıcı şikâyet ve engelleme özellikleri). Göndermeden önce panelde güncel VRC
> listesini kontrol et.

## Mağaza metni taslağı

**Kısa açıklama (EN):** Meet people who are actually looking for the same thing you are.

**Kısa açıklama (TR):** Senin aradığın şeyi gerçekten arayan insanlarla tanış.

**Uzun açıklama (EN):**
FioreMatch helps you meet people who want the same thing you do. Every match comes with the reason
it was suggested, written right on the card, so you know why you're seeing someone. Messages can be
translated inside the conversation, with the original kept underneath, so language is never a barrier.
Use FioreMatch on Meta Quest in a comfortable large window, with the same account you use on your phone
and on the web.

**Uzun açıklama (TR):**
FioreMatch, seninle aynı şeyi arayan insanlarla tanışmanı sağlar. Her eşleşmenin neden önerildiği
kartın üzerinde yazar, böylece birini neden gördüğünü bilirsin. Mesajlar sohbetin içinde çevrilebilir,
asıl metin de altında kalır; dil bir engel olmaz. FioreMatch'i Meta Quest'te geniş ve rahat bir pencerede,
telefonda ve web'de kullandığın hesapla kullan.

**Kategori:** Social · **Gizlilik politikası:** https://www.fiorematch.com/en/legal/privacy

**Görseller:** Meta'nın istediği kapak ve ekran görüntüsü boyutları panelde listelenir.
Sitedeki `screenshots/desktop-*.png` (1366×768) görüntüleri ekran görüntüsü için başlangıç olabilir.

## Bilinen sınırlamalar

- Quest'te push bildirimi yok (Google Play Hizmetleri olmadığı için).
- Site içinden başka bir alan adına giden bağlantılar (ör. Google ile giriş, ödeme sayfası) uygulama
  dışında, Quest tarayıcısında açılır. Gerekirse bu alan adları `capacitor.config.json` içindeki
  `allowNavigation` listesine eklenmelidir.

## Yerel derleme

```bash
cd quest
npm ci
npx cap sync android
cd android && ./gradlew assembleRelease   # imza için FM_KEYSTORE_PATH, FM_KEYSTORE_PASSWORD, FM_KEY_ALIAS
```
