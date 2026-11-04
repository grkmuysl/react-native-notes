# 17 - Build Alma ve Mağazaya Yayınlama

> Kısa formül: **"Web'de 'deploy' tek adımdır. Mobilde native kabuk (build → imza → mağaza incelemesi) ve JS katmanı (OTA ile anında) ayrı ayrı yaşar. Bu ikiliği anlamak ve EAS ile otomatikleştirmek, React Native'de ürün yayınlamanın özüdür."**

## İçindekiler

- [17.1 Büyük Resim: Üç Tür Build](#171-büyük-resim-üç-tür-build)
- [17.2 CNG ve prebuild](#172-native-projeler-nereden-geliyor-cng-ve-prebuild)
- [17.3 app.json: Uygulamanın Kimliği](#173-appjson-uygulamanın-kimliği-)
- [17.4 EAS Kurulumu](#174-eas-kurulumu)
- [17.5 Development Build](#175-development-build-oluşturmak)
- [17.6 Sürüm Numaraları](#176-sürüm-numaraları)
- [17.7 Ortam Değişkenleri](#177-ortam-değişkenleri-ve-gizli-bilgiler)
- [17.8 Production Build ve İmzalama](#178-production-build-ve-imzalama)
- [17.9 Mağaza Hesapları ve Gereksinimler](#179-mağaza-hesapları-ve-gereksinimler-)
- [17.10 EAS Submit](#1710-mağazaya-gönderme-eas-submit)
- [17.11 OTA Güncellemeler: EAS Update](#1711-ota-güncellemeler-eas-update-)
- [17.12 Otomasyon: EAS Workflows](#1712-otomasyon-eas-workflows)
- [17.13 Yayın Öncesi Kontrol Listesi](#1713-yayın-öncesi-kontrol-listesi)
- [17.14 Örnek: Mağazam'ı Yayına Almak](#1714-örnek-mağazamı-yayına-almak)
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

## 17.1 Büyük Resim: Üç Tür Build

```
┌─────────────────────────────────┐
│  JS paketi (senin kodun)        │  ← Metro ile paketlenir, değiştirmesi kolay
├─────────────────────────────────┤
│  Native kabuk (iOS / Android)   │  ← Xcode / Gradle ile derlenir, imzalanır
│  React Native + native modüller │     (kamera, MMKV, bildirimler...)
└─────────────────────────────────┘
```

**Expo Go** = hazır bir native kabuk. İçindeki modüllerle sınırlıdır; **içinde olmayan native kod eklenemez**.

|                                       | Expo Go                     | Development build                          | Production build  |
| ------------------------------------- | --------------------------- | ------------------------------------------ | ----------------- |
| **Ne?**                               | Expo'nun hazır uygulaması   | Senin uygulamanın geliştirme sürümü ("kendi Expo Go'n") | Mağaza sürümü     |
| **Native modüller**                   | Yalnızca Expo Go'dakiler    | **Hepsi**                                  | Hepsi             |
| **Ad / ikon**                         | "Expo Go"                   | Senin                                      | Senin             |
| **İzin metinleri, config plugin'ler** | Uygulanmaz                  | Uygulanır                                  | Uygulanır         |
| **Dev araçları, Fast Refresh**        | ✅                          | ✅                                         | ❌                |
| **Kim kullanır?**                     | Öğrenme, prototip           | Gerçek proje geliştirme                    | Kullanıcılar      |

### Ne zaman development build'e geçmeli?

- Expo Go'da olmayan native paket gerektiğinde (MMKV, push, Face ID, `expo-maps`...)
- Uygulama ikonu / adı / izin metinleri görülmek istendiğinde
- Proje gerçek bir ürüne dönüştüğünde (gerçek projelerde genelde **ilk günden**)

> 🌐 **React'te:** Böyle bir ayrım yok. Benzetme: Expo Go ≈ CodeSandbox, development build ≈ kendi `npm run dev` ortamın, production build ≈ `npm run build` çıktısı.

---

## 17.2 Native Projeler Nereden Geliyor? CNG ve prebuild

**Continuous Native Generation (CNG):** `ios/` ve `android/` klasörleri `app.json` + config plugin'lerden **otomatik üretilir**.

```bash
npx expo prebuild          # ios/ ve android/ klasörlerini üret
npx expo prebuild --clean  # sil ve baştan üret
```

```
app.json + plugins  ──prebuild──▶  ios/  android/  ──derle──▶  .ipa / .aab
     (kaynak)                        (üretilmiş)                (uygulama)
```

- `ios/` ve `android/` derleme çıktısı gibi düşünülür → genelde `.gitignore`'a eklenir, **elle düzenlenmez**.
- Native ayarlar `app.json` veya config plugin ile yapılır.
- SDK yükseltmeleri kolaylaşır (native proje yeniden üretilir).

### Yerel build

```bash
npx expo run:android   # Android Studio + Android SDK (Windows / Mac / Linux)
npx expo run:ios       # Xcode → YALNIZCA Mac
```

> Mac yoksa iOS build'i için **EAS Build** (bulut) kullanılır.

---

## 17.3 app.json: Uygulamanın Kimliği ⭐

```json
{
  "expo": {
    "name": "Mağazam",
    "slug": "magazam",
    "version": "1.0.0",
    "scheme": "magazam",
    "orientation": "portrait",
    "icon": "./assets/images/icon.png",
    "userInterfaceStyle": "automatic",

    "ios": {
      "bundleIdentifier": "com.ornekfirma.magazam",
      "supportsTablet": true,
      "infoPlist": {
        "ITSAppUsesNonExemptEncryption": false
      }
    },

    "android": {
      "package": "com.ornekfirma.magazam",
      "adaptiveIcon": {
        "foregroundImage": "./assets/images/adaptive-icon.png",
        "backgroundColor": "#2563eb"
      }
    },

    "plugins": [
      "expo-router",
      ["expo-splash-screen", {
        "image": "./assets/images/splash-icon.png",
        "imageWidth": 200,
        "backgroundColor": "#ffffff",
        "dark": { "backgroundColor": "#0b0b0c" }
      }],
      ["expo-camera", { "cameraPermission": "Ürün barkodlarını okumak için kameraya erişiyoruz." }]
    ]
  }
}
```

| Alan                                          | Anlamı                                                         |
| --------------------------------------------- | -------------------------------------------------------------- |
| `name`                                        | Ana ekranda görünen ad                                         |
| `slug`                                        | Expo / EAS proje adı (URL dostu)                               |
| `version`                                     | Kullanıcının gördüğü sürüm                                     |
| `scheme`                                      | Deep link şeması (`magazam://`)                                |
| `icon`                                        | 1024×1024 PNG, şeffaflık yok                                   |
| `ios.bundleIdentifier` / `android.package`    | Uygulamanın **benzersiz kimliği**                              |
| `android.adaptiveIcon`                        | Android'in farklı şekillerde kırptığı ikon                     |
| `plugins`                                     | Native ayarları yapan config plugin'ler                        |

> ⚠️ **`bundleIdentifier` ve `package` mağazaya ilk yüklendikten sonra DEĞİŞTİRİLEMEZ.** Ters alan adı biçiminde (`com.firmaadi.uygulamaadi`), dikkatle seçilmeli.

### Dinamik yapılandırma: `app.config.ts`

Geliştirme ve production sürümlerini aynı telefonda yan yana kurmak için:

```ts
// app.config.ts
import type { ExpoConfig } from "expo/config";

const IS_DEV = process.env.APP_VARIANT === "development";

const config: ExpoConfig = {
  name: IS_DEV ? "Mağazam (Dev)" : "Mağazam",
  slug: "magazam",
  version: "1.0.0",
  ios: { bundleIdentifier: IS_DEV ? "com.ornekfirma.magazam.dev" : "com.ornekfirma.magazam" },
  android: { package: IS_DEV ? "com.ornekfirma.magazam.dev" : "com.ornekfirma.magazam" },
  // ...
};

export default config;
```

> 🌐 **React'te:** `package.json` + PWA `manifest.json` + favicon gibi; ama mobilde bu bilgiler **kalıcı kimlik** ve imzalama ile bağlantılıdır.

---

## 17.4 EAS Kurulumu

**EAS (Expo Application Services):** **Build** (derleme), **Submit** (gönderme), **Update** (OTA), **Workflows** (otomasyon). Ücretsiz katmanı vardır; güncel limit / fiyatlar Expo'nun sayfasından kontrol edilmelidir.

```bash
npm install -g eas-cli
eas login              # expo.dev hesabı
eas init               # projeyi EAS'e bağla (app.json'a projectId)
eas build:configure    # eas.json oluştur
```

```json
// eas.json
{
  "cli": {
    "appVersionSource": "remote"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {}
  }
}
```

| Profil         | Çıktı                                                  | Kim için?                 |
| -------------- | ------------------------------------------------------ | ------------------------- |
| `development`  | Dev client'lı debug build                              | Sen ve ekibin             |
| `preview`      | Release build, doğrudan kurulabilir (APK / iOS ad hoc) | Testçiler, müşteri, QA    |
| `production`   | Mağaza için imzalı `.aab` / `.ipa`                     | Kullanıcılar              |

> Profil adları serbesttir; `extends` ile ortak ayarlar paylaşılır.

---

## 17.5 Development Build Oluşturmak

```bash
npx expo install expo-dev-client

# Android (ücretli hesap gerekmez)
eas build --profile development --platform android
```

- Bulutta derlenir; bitince QR / bağlantı ile APK telefona kurulur.
- Ardından her zamanki gibi `npx expo start` → QR artık **kendi uygulamanı** açar.

### iOS

**Simülatör** (Apple hesabı gerekmez):

```json
"development-simulator": {
  "extends": "development",
  "ios": { "simulator": true }
}
```

```bash
eas build --profile development-simulator --platform ios
```

**Gerçek iPhone** (ücretli Apple Developer Program + cihaz kaydı):

```bash
eas device:create
eas build --profile development --platform ios
```

### Ne zaman yeniden build gerekir? ⭐

| Değişiklik                                                         | Yeni build?              |
| ------------------------------------------------------------------ | ------------------------ |
| Component, stil, ekran, iş mantığı (JS / TS)                       | ❌ Fast Refresh yeter    |
| Resim, font gibi asset'ler                                         | ❌                       |
| **Native kod içeren yeni paket**                                   | ✅ **Evet**              |
| `app.json`'da plugin, izin metni, ikon, splash, `bundleIdentifier` | ✅ **Evet**              |
| Expo SDK yükseltmesi                                               | ✅ **Evet**              |

> **Kural:** Native katmana dokunan her şey yeni build ister; JS katmanı istemez.

> 🌐 **React'te:** Her değişiklik HMR ile anında gelir; geliştirme sırasında "yeniden build" kavramı yoktur.

---

## 17.6 Sürüm Numaraları

|                    | Kullanıcı sürümü                  | Build numarası                            |
| ------------------ | --------------------------------- | ----------------------------------------- |
| **iOS adı**        | `CFBundleShortVersionString`      | `buildNumber`                             |
| **Android adı**    | `versionName`                     | `versionCode`                             |
| **app.json**       | `version: "1.4.0"`                | `ios.buildNumber`, `android.versionCode`  |
| **Görünür mü?**    | Evet                              | Hayır                                     |
| **Kural**          | Semver                            | **Her yüklemede artmalı** (tam sayı)      |

- Mağaza aynı build numarasını **reddeder**.
- Otomasyon (`eas.json`):
  - `"appVersionSource": "remote"` → build numaraları EAS'te tutulur
  - `"autoIncrement": true` → her production build'de otomatik artar
- Sen yalnızca `version`'ı artırırsın: `1.0.1` (hata düzeltme), `1.1.0` (özellik), `2.0.0` (büyük değişiklik).

---

## 17.7 Ortam Değişkenleri ve Gizli Bilgiler

```bash
eas env:create --name EXPO_PUBLIC_API_URL --value https://api.magazam.com --environment production
eas env:create --name EXPO_PUBLIC_API_URL --value https://staging-api.magazam.com --environment preview
```

```json
// eas.json
"preview":    { "distribution": "internal", "environment": "preview" },
"production": { "autoIncrement": true, "environment": "production" }
```

- `.env` → yerel geliştirme; EAS ortam değişkenleri → bulut build.
- ⚠️ İstemciye giden her değer **okunabilir**. Gizli anahtarlar yalnızca **kendi sunucunda**.
- Build sırasında kullanılan token'lar (ör. Sentry) istemciye gitmeyen **secret** tipte tanımlanır.

> 🌐 **React'te:** Vercel / Netlify'daki Production / Preview / Development ortam değişkenleriyle aynı fikir.

---

## 17.8 Production Build ve İmzalama

```bash
eas build --profile production --platform all
```

| Platform  | Çıktı                                                         |
| --------- | ------------------------------------------------------------- |
| Android   | `.aab` (Android App Bundle → Play cihaza özel APK üretir)     |
| iOS       | `.ipa`                                                        |

### İmzalama (credentials)

| Platform  | İmza bilgisi                                        |
| --------- | --------------------------------------------------- |
| Android   | **Keystore** (upload key)                           |
| iOS       | Distribution sertifikası + provisioning profile     |

- EAS bunları oluşturup güvenle saklayabilir (çoğu durumda önerilen).
- ⚠️ **Android keystore kaybedilirse** uygulamaya güncelleme yüklenemeyebilir → EAS'te değilse mutlaka yedekle.

### Önce release build'i test et

```bash
eas build --profile preview --platform android   # kurulabilir APK
```

- Davranış ve performans release build'de farklı olabilir (Konu 16.5).
- Örnek: SDK 58 ile Android release'te **R8 kod küçültme** varsayılan açık; reflection kullanan kütüphaneler ek ayar isteyebilir → sorun yalnızca release build'de görünür.

---

## 17.9 Mağaza Hesapları ve Gereksinimler ⭐

### Apple App Store

| Konu           | Detay                                                                                                         |
| -------------- | ------------------------------------------------------------------------------------------------------------- |
| **Hesap**      | Apple Developer Program (yıllık ücretli)                                                                      |
| **Panel**      | App Store Connect                                                                                             |
| **Test**       | TestFlight (dahili + bağlantıyla harici testçiler)                                                            |
| **İnceleme**   | Her sürüm incelenir                                                                                           |
| **Gerekenler** | Ekran görüntüleri, açıklama, gizlilik politikası URL'si, **App Privacy** formu, yaş derecelendirmesi, demo hesap |

**Sık ret sebepleri**
- Çöken / yarım özellikler, "yakında" ekranları
- Belirsiz izin açıklama metinleri
- Hesap oluşturma varsa **uygulama içinden hesap silme** yokluğu
- Dijital içerik / abonelikte Apple ödeme sistemini kullanmamak
- Yalnızca web sitesini saran, değer katmayan uygulamalar

### Google Play

| Konu               | Detay                                                                                      |
| ------------------ | ------------------------------------------------------------------------------------------ |
| **Hesap**          | Google Play Console (tek seferlik ücret)                                                   |
| **Test kanalları** | Internal → Closed → Open → Production                                                      |
| **Gerekenler**     | Mağaza girişi, gizlilik politikası, **Data safety** formu, içerik derecelendirmesi, hedef kitle |

> ⚠️ **Yeni kişisel hesaplar (13 Kasım 2023 sonrası):** Production'dan önce **en az 12 testçinin son 14 gün kesintisiz** katıldığı bir **kapalı test** zorunlu. Kuruluş (organization) hesapları muaf. İlk yayına **en az 2–3 hafta** eklenmeli.

> ⚠️ **Hedef API seviyesi:** 31 Ağustos 2026'dan itibaren yeni uygulamalar ve güncellemeler **Android 16 (API 36)** hedeflemeli. Güncel Expo SDK bunu otomatik ayarlar → **SDK'yı güncel tutmak** mağazaya güncelleme gönderebilmek için de gereklidir.

> 🌐 **React'te:** Mağaza, inceleme, ücret, testçi şartı yoktur. Gizlilik politikası ve çerez onayı gibi yasal gereklilikler iki tarafta da vardır.

---

## 17.10 Mağazaya Gönderme: EAS Submit

```bash
eas submit --platform ios --latest       # → App Store Connect (TestFlight)
eas submit --platform android --latest   # → Google Play

# Build biter bitmez otomatik gönder
eas build --profile production --platform all --auto-submit
```

- **iOS:** TestFlight → test → App Store Connect'ten incelemeye gönder.
- **Android:** `submit.production.android.track` ile kanal seçilir (`internal`, `alpha`, `beta`, `production`).
  - İlk yüklemenin Play Console'dan elle yapılması gerekebilir; sonrası otomatikleşir.
  - Google Play **servis hesabı anahtarı** (JSON) gerekir.

### Kademeli yayın (staged rollout)

Yeni sürüm önce kullanıcıların küçük bir yüzdesine açılır (%10 → %50 → %100). Kritik hata çıkarsa yayın durdurulur.

---

## 17.11 OTA Güncellemeler: EAS Update ⭐

Native kabuk aynı kalır; yeni **JS paketi** doğrudan kullanıcılara gönderilir — mağaza incelemesi olmadan.

```
Mağazadaki uygulama (native kabuk v1.4.0)
   │
   ├── JS paketi #1  (ilk yükleme)
   ├── JS paketi #2  ← eas update, inceleme YOK
   └── JS paketi #3
```

### Kurulum

```bash
npx expo install expo-updates
eas update:configure
```

```json
// app.json
{
  "expo": {
    "runtimeVersion": { "policy": "appVersion" },
    "updates": { "url": "https://u.expo.dev/<projectId>" }
  }
}
```

```json
// eas.json — build profili ↔ kanal
"preview":    { "distribution": "internal", "channel": "preview" },
"production": { "autoIncrement": true, "channel": "production" }
```

### Güncelleme gönderme

```bash
eas update --channel production --message "Sepet toplamı yuvarlama hatası düzeltildi"
```

> Varsayılan: arka planda indirilir, **sonraki açılışta** uygulanır.

### Neler güncellenebilir?

| ✅ OTA ile                          | ❌ Yeni build + mağaza                  |
| ----------------------------------- | --------------------------------------- |
| Component, ekran, stil              | Yeni native paket                       |
| İş mantığı, hata düzeltmeleri       | İzinler, `app.json` plugin ayarları     |
| Metinler, çeviriler                 | İkon, ad, splash                        |
| Resim, font gibi asset'ler          | Expo SDK / React Native sürümü          |

### runtimeVersion: uyumluluk kilidi

JS güncellemesi yalnızca **aynı runtime sürümüne** sahip build'lere gider (yeni native modül kullanan JS eski kabukta çökmesin diye).

| Politika          | Neye göre?                                                                        |
| ----------------- | --------------------------------------------------------------------------------- |
| `"appVersion"`    | `version` alanına göre → native değişiklikte `version` artırılmalı               |
| `"fingerprint"`   | Native katmanın otomatik parmak izine göre → native değişince otomatik değişir (daha güvenli) |

### İyi uygulamalar

- Önce `preview` kanalı → test → `production`.
- Hatalı güncelleme → önceki iyi sürüm yeniden yayınlanarak / rollback ile geri alınır.
- **Mağaza kuralları:** OTA hata düzeltme ve küçük iyileştirmeler içindir; uygulamanın amacını incelemesiz değiştirmek kurallara aykırıdır.

> 🌐 **React'te:** OTA = web **deploy**'unun mobil karşılığı. Fark: web'de her şey güncellenir, mobilde yalnızca JS katmanı; web'de anında, mobilde genelde sonraki açılışta.

---

## 17.12 Otomasyon: EAS Workflows

```yaml
# .eas/workflows/deploy.yml
name: Production'a yayınla

on:
  push:
    branches: ["main"]

jobs:
  build_android:
    type: build
    params:
      platform: android
      profile: production

  build_ios:
    type: build
    params:
      platform: ios
      profile: production

  submit_android:
    needs: [build_android]
    type: submit
    params:
      build_id: ${{ needs.build_android.outputs.build_id }}

  submit_ios:
    needs: [build_ios]
    type: submit
    params:
      build_id: ${{ needs.build_ios.outputs.build_id }}
```

### Yaygın kurulum

| Olay                                      | Otomatik yapılan                                       |
| ----------------------------------------- | ------------------------------------------------------ |
| Pull request                              | Test + lint + tip kontrolü (GitHub Actions, Konu 16.14)|
| `main`'e push (yalnızca JS)               | `eas update --channel production`                      |
| Sürüm etiketi (`v1.5.0`)                  | Production build + mağazaya gönderim                   |
| Her gece                                  | Preview build + Maestro E2E                            |

> Workflow sözdizimi için EAS dokümantasyonundaki güncel örnekler temel alınmalıdır.

---

## 17.13 Yayın Öncesi Kontrol Listesi

### Kod ve kalite
- [ ] `npx tsc --noEmit`, `npx expo lint`, testler geçiyor
- [ ] `npx expo-doctor` sorun göstermiyor
- [ ] `console.log`'lar temizlendi / production'da kapalı
- [ ] Hata takibi + source map yükleme kurulu
- [ ] Release (preview) build gerçek cihazlarda denendi (düşük segment Android dahil)

### Uygulama kimliği
- [ ] `name`, `bundleIdentifier`, `package` son halinde (**sonradan değişmez**)
- [ ] İkon (1024×1024), adaptive icon, splash (açık / koyu)
- [ ] İzin açıklama metinleri anlaşılır ve gerçek kullanımı anlatıyor
- [ ] Sürüm doğru; build numarası otomatik artıyor

### Güvenlik ve gizlilik
- [ ] Token'lar SecureStore'da; gizli anahtar istemcide yok
- [ ] Production API HTTPS
- [ ] Gizlilik politikası yayında; App Privacy / Data safety dolduruldu
- [ ] Hesap oluşturma varsa uygulama içinden hesap silme var

### Deneyim
- [ ] Çevrimdışıyken çökmüyor, anlamlı mesaj gösteriyor
- [ ] Reddedilen izinlerde uygulama çalışmaya devam ediyor
- [ ] Dark mode, farklı ekran boyutları, büyük font denendi
- [ ] İkon butonlarda erişilebilirlik etiketleri var

### Mağaza
- [ ] Ekran görüntüleri, açıklama, anahtar kelimeler hazır
- [ ] İnceleme için demo hesap (giriş varsa)
- [ ] Google Play kişisel hesap → 12 testçi / 14 gün kapalı test planlandı
- [ ] `expo-updates` production build'e dahil

---

## 17.14 Örnek: Mağazam'ı Yayına Almak

```bash
# ── 1. Hazırlık (bir kez) ─────────────────────────────
npm install -g eas-cli
eas login
eas init
eas build:configure
npx expo install expo-dev-client expo-updates
eas update:configure

# ── 2. Geliştirme ortamı ──────────────────────────────
eas build --profile development --platform android      # kendi "Expo Go"n
eas device:create                                         # (iPhone için)
eas build --profile development --platform ios
npx expo start                                            # günlük geliştirme

# ── 3. Test sürümü ────────────────────────────────────
eas build --profile preview --platform all                # testçilere dağıt
eas update --channel preview --message "Testçi geri bildirimleri"

# ── 4. İlk yayın ──────────────────────────────────────
# app.json: version "1.0.0"
eas build --profile production --platform all --auto-submit
# iOS: TestFlight → App Store Connect'te incelemeye gönder
# Android: kapalı test (gerekiyorsa 12 testçi / 14 gün) → production

# ── 5. Hızlı hata düzeltme (mağaza beklemeden) ────────
eas update --channel production --message "Ödeme ekranı çökme düzeltmesi"

# ── 6. Native değişiklikli yeni sürüm ─────────────────
# Örn. Face ID eklendi → yeni native modül
# app.json: version "1.1.0" (runtimeVersion değişir, eski kabuklara OTA gitmez)
eas build --profile production --platform all --auto-submit
```

### Projenin son `eas.json`'u

```json
{
  "cli": {
    "appVersionSource": "remote"
  },
  "build": {
    "base": {
      "node": "lts"
    },
    "development": {
      "extends": "base",
      "developmentClient": true,
      "distribution": "internal",
      "environment": "development",
      "env": { "APP_VARIANT": "development" }
    },
    "development-simulator": {
      "extends": "development",
      "ios": { "simulator": true }
    },
    "preview": {
      "extends": "base",
      "distribution": "internal",
      "channel": "preview",
      "environment": "preview"
    },
    "production": {
      "extends": "base",
      "autoIncrement": true,
      "channel": "production",
      "environment": "production"
    }
  },
  "submit": {
    "production": {
      "android": { "track": "internal" }
    }
  }
}
```

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Ortak olanlar

- Ortam ayrımı (development / preview / production) ve ortama göre değişkenler
- "Gizli anahtar istemciye gitmez" kuralı
- CI/CD: test → build → deploy otomasyonu
- Kademeli yayın ve geri alma
- Hata takibi, source map, gizlilik politikası
- OTA güncelleme ≈ web deploy (JS katmanı için)

### ⚖️ Farklı olanlar

| Konu                         | React (Web)                                   | React Native (Expo)                                                   |
| ---------------------------- | --------------------------------------------- | --------------------------------------------------------------------- |
| **Build çıktısı**            | Statik dosyalar (HTML / JS / CSS)             | İmzalı native uygulama (`.aab`, `.ipa`)                               |
| **Geliştirme ortamı**        | Tarayıcı + dev server                         | Expo Go → **development build**                                       |
| **Native katman**            | Yok                                           | Var; değişince **yeni build**                                         |
| **Yapılandırma**             | `vite.config`, `manifest.json`                | `app.json` / `app.config.ts`, config plugin, CNG (`prebuild`)         |
| **Kimlik**                   | Alan adı                                      | `bundleIdentifier` / `package` (**değiştirilemez**)                   |
| **İmzalama**                 | HTTPS sertifikası (hosting halleder)          | Keystore / sertifika + provisioning (EAS halleder)                    |
| **Yayınlama**                | Vercel / Netlify, dakikalar                   | Mağaza incelemesi, saatler–günler                                     |
| **Hesap / ücret**            | Hosting (çoğu zaman ücretsiz başlar)          | Apple yıllık, Google tek seferlik                                     |
| **Test dağıtımı**            | Preview URL'si                                | TestFlight, Play kapalı test, internal APK                            |
| **Ön koşul**                 | Yok                                           | Google Play kişisel hesap: 12 testçi / 14 gün                         |
| **Platform zorunlulukları**  | Tarayıcı uyumluluğu                           | Hedef API seviyesi, Apple SDK gereksinimleri → SDK güncel             |
| **Sürüm**                    | Genelde görünmez                              | `version` + **her yüklemede artan** build numarası                    |
| **Güncelleme dağıtımı**      | Sayfa yenilenince, anında                     | Mağaza güncellemesi veya **OTA (yalnızca JS)**, sonraki açılışta      |
| **Mac gereksinimi**          | Yok                                           | iOS yerel build için Mac; EAS Build ile gerek yok                     |

### Aynı işin iki hali

```bash
# React (Web) — tek adım
git push origin main            # → Vercel / Netlify otomatik deploy, dakikalar içinde canlı

# React Native (Expo) — iki katman
eas update --channel production --message "Hata düzeltmesi"            # JS katmanı: dakikalar
eas build --profile production --platform all --auto-submit            # Native katman: build + inceleme
```

---

## Özet

- **Üç build:** Expo Go (öğrenme) → **development build** (kendi Expo Go'n, tüm native modüller) → **production build** (mağaza).
- **CNG:** `ios/` ve `android/` `app.json` + plugin'lerden üretilir (`npx expo prebuild`); elle düzenlenmez.
- **`app.json`:** ad, sürüm, ikon, splash, izin metinleri; **`bundleIdentifier` / `package` değiştirilemez**. Varyantlar için `app.config.ts`.
- **EAS:** `eas-cli` → `eas init` → `eas.json` profilleri (development / preview / production).
- **Yeni build kuralı:** native katmana dokunan her şey (native paket, plugin, ikon, SDK) yeni build ister; JS değişiklikleri istemez.
- **Sürüm:** `version` (kullanıcı) + otomatik artan build numarası (`appVersionSource: remote`, `autoIncrement`).
- **Ortam değişkenleri:** `eas env:create`; istemciye giden her şey okunabilir.
- **İmzalama:** EAS yönetir; Android keystore kaybedilmemeli. Production'dan önce **preview (release) build** test edilir.
- **Mağazalar:** Apple (yıllık, inceleme, App Privacy, hesap silme), Google (tek seferlik, Data safety, **12 testçi / 14 gün**, **API 36**).
- **EAS Submit:** `eas submit` / `--auto-submit`; kademeli yayın.
- **EAS Update (OTA):** yalnızca JS + asset'ler; kanallar; **runtimeVersion** ile uyumluluk; önce preview kanalı.
- **Otomasyon:** EAS Workflows + GitHub Actions.

---

**Önceki konu:** [16 - Performans, Test ve Debugging](./16-performans-test-debug.md) | **Ana sayfa:** [README](./README.md)
