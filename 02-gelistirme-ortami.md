# 02 - Geliştirme Ortamı Kurulumu

## İçindekiler

- [2.1 Gerekli Araçlar](#21-gerekli-araçlar)
- [2.2 Node.js Kurulumu](#22-nodejs-kurulumu)
- [2.3 VS Code ve Eklentiler](#23-vs-code-ve-eklentiler)
- [2.4 Git](#24-git)
- [2.5 Telefona Expo Go Kurulumu](#25-telefona-expo-go-kurulumu)
- [2.6 İlk Projeyi Oluşturma](#26-ilk-projeyi-oluşturma)
- [2.7 Uygulamayı Telefonda Açma](#27-uygulamayı-telefonda-açma)
- [2.8 Terminal Kısayolları](#28-terminal-kısayolları)
- [2.9 Metro Bundler ve Fast Refresh](#29-metro-bundler-ve-fast-refresh)
- [2.10 Proje Yapısı](#210-proje-yapısı)
- [2.11 İlk Kod](#211-i̇lk-kod)
- [2.12 Emülatör / Simülatör](#212-emülatör--simülatör-isteğe-bağlı)
- [2.13 Sık Karşılaşılan Sorunlar](#213-sık-karşılaşılan-sorunlar)
- [Özet](#özet)

---

## 2.1 Gerekli Araçlar

| Araç                  | Ne işe yarar                                              | Zorunlu mu?                 |
| --------------------- | --------------------------------------------------------- | --------------------------- |
| **Node.js**           | JS kodunu bilgisayarda çalıştırır, `npm` / `npx` ile gelir | ✅ Evet                     |
| **VS Code**           | Kod editörü                                               | ✅ Önerilen                 |
| **Git**               | Versiyon kontrol                                          | ✅ Evet                     |
| **Expo Go (telefon)** | Uygulamayı telefonda anında çalıştırma                    | Başlangıç için en kolay yol |
| **Android Studio**    | Android emülatörü                                         | İsteğe bağlı                |
| **Xcode**             | iOS simülatörü (**yalnızca Mac**)                         | İsteğe bağlı                |

> Başlangıçta Android Studio veya Xcode kurmaya **gerek yoktur**. Telefon + Expo Go yeterlidir.

---

## 2.2 Node.js Kurulumu

1. [nodejs.org](https://nodejs.org) adresinden **LTS** sürümünü indirip kur ("Current" değil).
2. Terminalde (Windows: PowerShell, Mac: Terminal) kontrol et:

```bash
node -v   # örn: v24.x.x
npm -v
```

> 💡 Birden fazla Node sürümüyle çalışılacaksa `nvm` (Mac), `nvm-windows` veya `fnm` gibi sürüm yöneticileri kullanılabilir.

---

## 2.3 VS Code ve Eklentiler

[code.visualstudio.com](https://code.visualstudio.com) adresinden kurulur.

| Eklenti                                        | Görevi                                               |
| ---------------------------------------------- | ---------------------------------------------------- |
| **Expo Tools**                                 | `app.json` için otomatik tamamlama, debug desteği    |
| **ESLint**                                     | Kod hatalarını yakalar                               |
| **Prettier**                                   | Kodu otomatik biçimlendirir                          |
| **ES7+ React/Redux/React-Native snippets**     | `rnfe` + Tab → hazır component şablonu               |

---

## 2.4 Git

- **Mac:** `git --version` yaz; yüklü değilse otomatik kurulum önerilir.
- **Windows:** [git-scm.com](https://git-scm.com) üzerinden kur.

---

## 2.5 Telefona Expo Go Kurulumu

App Store veya Google Play'den **Expo Go** indirilir. Bilgisayarda çalışan proje QR kod ile açılır; build almaya gerek kalmaz.

> ⚠️ **Sürüm uyumu (Ekim 2026):**
> - Expo SDK 58, 21 Ekim 2026'da yayınlandı (React Native 0.88).
> - SDK 58'i destekleyen Expo Go'nun mağazalara gelmesi birkaç hafta sürecek.
> - `create-expo-app` varsayılan olarak SDK 58 önerir. Expo Go ile çalışmak için proje oluştururken **SDK 57** seçilmelidir.
> - Öğrenme açısından iki sürüm arasındaki fark önemsizdir.
>
> **Genel kural:** Projenin SDK sürümü ile telefondaki Expo Go'nun desteklediği SDK sürümü uyumlu olmalıdır.

---

## 2.6 İlk Projeyi Oluşturma

```bash
npx create-expo-app@latest ilk-uygulama
```

| Parça             | Anlamı                                                  |
| ----------------- | ------------------------------------------------------- |
| `npx`             | Paketi global kurmadan, en güncel haliyle çalıştırır    |
| `create-expo-app` | Expo'nun proje oluşturma aracı                          |
| `@latest`         | Aracın en son sürümünü kullan                           |
| `ilk-uygulama`    | Proje / klasör adı                                      |

Kurulum sonrası:

```bash
cd ilk-uygulama
npx expo start
```

---

## 2.7 Uygulamayı Telefonda Açma

`npx expo start` çalışınca terminalde bir **QR kod** görünür.

- **Android:** Expo Go → "Scan QR code"
- **iPhone:** Normal **Kamera** uygulamasıyla QR'ı okut → bağlantıya dokun

**Şart:** Bilgisayar ve telefon **aynı Wi-Fi ağında** olmalıdır.

Kısıtlı ağlarda (okul, iş vb.) bağlantı kurulamıyorsa:

```bash
npx expo start --tunnel
```

Tünel bağlantısı internet üzerinden kurulur; daha yavaştır ama her ağda çalışır.

---

## 2.8 Terminal Kısayolları

`npx expo start` çalışırken:

| Tuş        | İşlev                                  |
| ---------- | -------------------------------------- |
| `r`        | Uygulamayı yeniden yükle (reload)      |
| `m`        | Telefonda geliştirici menüsünü aç      |
| `j`        | Debugger'ı (DevTools) aç               |
| `a`        | Android emülatörde aç (kuruluysa)      |
| `i`        | iOS simülatörde aç (yalnızca Mac)      |
| `w`        | Web tarayıcıda aç                      |
| `Ctrl + C` | Sunucuyu durdur                        |

> Telefonda geliştirici menüsü **telefonu sallayarak** da açılabilir.

---

## 2.9 Metro Bundler ve Fast Refresh

`npx expo start` komutu **Metro** adlı bundler'ı başlatır. Görevleri:

1. Projedeki tüm JS/TS dosyalarını ve bağımlılıkları toplamak
2. Bunları tek bir paket (**bundle**) haline getirmek
3. Paketi ağ üzerinden telefondaki uygulamaya göndermek

**Fast Refresh:** Kod kaydedildiğinde yalnızca değişen kısım gönderilir; ekran saniyeler içinde güncellenir ve çoğu zaman uygulamanın state'i korunur.

```
Kodu kaydet → Metro değişikliği algılar → Telefona gönderir → Ekran güncellenir
```

---

## 2.10 Proje Yapısı

> Şablon sürümüne göre küçük farklılıklar olabilir.

```
ilk-uygulama/
├── app/              → Ekranlar (Expo Router: dosya = sayfa)
│   ├── _layout.tsx   → Tüm ekranları saran ana düzen
│   └── index.tsx     → Ana ekran
├── assets/           → Resimler, fontlar, ikonlar
├── components/       → Tekrar kullanılabilir bileşenler
├── app.json          → Uygulama ayarları (ad, ikon, splash vb.)
├── package.json      → Bağımlılıklar ve script'ler
└── tsconfig.json     → TypeScript ayarları
```

- **`app/` klasöründeki her dosya bir ekrandır** (detaylar Navigasyon konusunda).
- Şablondaki örnek ekranları temizlemek için (`package.json`'da varsa):

```bash
npm run reset-project
```

---

## 2.11 İlk Kod

`app/index.tsx`:

```tsx
import { View, Text, StyleSheet } from "react-native";

export default function Index() {
  return (
    <View style={styles.container}>
      <Text style={styles.title}>Merhaba React Native! 👋</Text>
      <Text>İlk uygulamam çalışıyor.</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: "center",
    alignItems: "center",
  },
  title: {
    fontSize: 24,
    fontWeight: "bold",
  },
});
```

Dosya kaydedildiğinde ekran Fast Refresh ile anında güncellenir.

---

## 2.12 Emülatör / Simülatör (İsteğe Bağlı)

| Platform                | İşletim Sistemi | Adımlar                                                                    |
| ----------------------- | --------------- | -------------------------------------------------------------------------- |
| **Android Emülatör**    | Windows + Mac   | Android Studio kur → *Device Manager* → sanal cihaz oluştur → başlat → `a` |
| **iOS Simülatör**       | Yalnızca Mac    | App Store'dan Xcode kur → bir kez açıp bileşenleri kur → `i`               |

> Windows'ta iOS simülatörü çalıştırılamaz. iPhone testi için gerçek cihaz + Expo Go kullanılır.

---

## 2.13 Sık Karşılaşılan Sorunlar

| Sorun                                                    | Çözüm                                                                 |
| -------------------------------------------------------- | --------------------------------------------------------------------- |
| QR okutunca bağlanmıyor                                  | Aynı Wi-Fi kontrolü; değilse `npx expo start --tunnel`                |
| "Project is incompatible with this version of Expo Go"   | Proje SDK'sı ile Expo Go sürümü uyuşmuyor (bkz. 2.5)                  |
| Değişiklikler yansımıyor                                 | Terminalde `r`; olmazsa `npx expo start --clear` (önbelleği temizler) |
| Windows'ta script çalıştırma hatası                      | PowerShell yürütme ilkesi; komut istemi (cmd) ile dene                |
| Paket sürümü uyarıları                                   | `npx expo install --fix`                                              |

### Paket kurma alışkanlığı

```bash
# ❌ Yerine
npm install paket-adi

# ✅ Bunu kullan
npx expo install paket-adi
```

`npx expo install`, projenin SDK sürümüyle **uyumlu** paket sürümünü otomatik seçer.

---

## Özet

- Başlamak için yeterli olanlar: **Node.js (LTS)**, **VS Code**, **Git** ve telefonda **Expo Go**.
- Proje oluşturma: `npx create-expo-app@latest proje-adi`
- Çalıştırma: `npx expo start` → QR kodu telefonla okut.
- Proje SDK sürümü ile Expo Go sürümü **uyumlu** olmalıdır.
- **Metro** kodu paketleyip telefona gönderir; **Fast Refresh** değişiklikleri anında yansıtır.
- `app/` klasöründeki her dosya bir ekrandır.
- Paketler `npx expo install` ile kurulmalıdır.

---

**Önceki konu:** [01 - React Native Nedir?](./01-react-native-nedir.md) | **Sonraki konu:** [03 - JavaScript / TypeScript Temelleri](./03-js-ts-temelleri.md)
