# 01 - React Native Nedir, Nasıl Çalışır?

## İçindekiler

- [1.1 Tanım](#11-tanım)
- [1.2 Web React ile Farkı](#12-web-react-ile-farkı)
- [1.3 Nasıl Çalışır? (Mimari)](#13-nasıl-çalışır-mimari)
- [1.4 Expo Nedir?](#14-expo-nedir)
- [1.5 Güncel Sürüm Durumu](#15-güncel-sürüm-durumu-ekim-2026)
- [1.6 Alternatiflerle Karşılaştırma](#16-alternatiflerle-karşılaştırma)
- [1.7 Ön Koşullar](#17-ön-koşullar)
- [Özet](#özet)

---

## 1.1 Tanım

**React Native**, Meta (Facebook) tarafından geliştirilen, **JavaScript/TypeScript ve React** kullanarak **gerçek native mobil uygulamalar** yazmayı sağlayan açık kaynak bir framework'tür. Tek kod tabanıyla iOS ve Android (ayrıca web, Windows, macOS) uygulaması geliştirilebilir.

Kilit kelime **"native"**:

- React Native, telefonda bir web sayfası göstermez (Cordova/Ionic'in eski yaklaşımı böyleydi).
- `<View>` yazıldığında Android'de gerçek bir `android.view.View`, iOS'ta gerçek bir `UIView` oluşturulur.
- Bu nedenle uygulama görünüş ve his olarak native'dir.

> **Motto:** *"Learn once, write anywhere"* — React'i bir kez öğren, her yerde kullan.
> Dikkat: *"Write once, run anywhere"* değildir. Gerektiğinde platforma özel kod yazılabilir.

---

## 1.2 Web React ile Farkı

| Web (React DOM)        | React Native                                              |
| ---------------------- | --------------------------------------------------------- |
| `<div>`                | `<View>`                                                  |
| `<p>`, `<span>`        | `<Text>` (tüm metinler **mutlaka** `<Text>` içinde olmalı) |
| `<img>`                | `<Image>`                                                 |
| `<input>`              | `<TextInput>`                                             |
| `<button>` / `onClick` | `<Pressable>` / `onPress`                                 |
| CSS dosyaları          | JS nesneleri (`StyleSheet`), Flexbox ağırlıklı            |
| Tarayıcı render eder   | İşletim sisteminin native UI'ı render eder                |

**Önemli:** Mantık (component, props, state, hooks) web React ile **tamamen aynıdır**. Değişen yalnızca ekrana neyin çizildiğidir.

```jsx
// Web React
<div onClick={handleClick}>
  <p>Merhaba</p>
</div>

// React Native
<Pressable onPress={handlePress}>
  <Text>Merhaba</Text>
</Pressable>
```

---

## 1.3 Nasıl Çalışır? (Mimari)

Bir React Native uygulamasında iki dünya vardır:

| Dünya               | İçerik                                                                 |
| ------------------- | ---------------------------------------------------------------------- |
| **JavaScript dünyası** | Yazdığımız kod: component'ler, iş mantığı. Bir JS motorunda çalışır. |
| **Native dünya**    | Gerçek iOS/Android UI ve cihaz API'leri (kamera, dosya sistemi vb.)   |

Temel soru: Bu iki dünya birbiriyle nasıl iletişim kurar?

### Eski Mimari: Bridge (Artık kullanılmıyor)

- JS ve native taraf, mesajları **JSON'a çevirip** asenkron bir "köprü" üzerinden gönderiyordu.
- Her mesaj serileştirilip kuyruğa alındığı için yoğun anlarda (animasyon, hızlı scroll) **darboğaz** oluşuyordu.

### Yeni Mimari (New Architecture) — Güncel standart

| Parça            | Görevi                                                                                                   |
| ---------------- | -------------------------------------------------------------------------------------------------------- |
| **JSI** (JavaScript Interface) | Bridge'in yerini alan C++ katmanı. JS, native nesnelere doğrudan referans tutar ve onları **senkron** çağırabilir. JSON serileştirme yoktur → çok daha hızlı. |
| **Fabric**       | Yeni render sistemi. UI ağacını C++'ta yönetir; React'in concurrent rendering ve Suspense özelliklerini destekler. |
| **TurboModules** | Native modüllerin (kamera, sensör vb.) yeni hali. Yalnızca ihtiyaç duyulduğunda yüklenir (**lazy loading**) → hızlı açılış. |
| **Codegen**      | TypeScript tiplerinden JS ↔ native arası tip güvenli kodu otomatik üretir.                              |

### Hermes

- Meta'nın React Native için özel geliştirdiği **JavaScript motoru**.
- Kodu derleme aşamasında **bytecode**'a çevirir.
- Sonuç: daha hızlı açılış, daha az bellek kullanımı.
- React Native'de **varsayılan** motordur.

### Akış Şeması

```
Yazdığımız kod (JSX)
        ↓
React (UI'da neyin değiştiğini hesaplar)
        ↓
Hermes motoru + JSI
        ↓
Fabric (C++)  →  iOS UIView / Android View
        ↓
Ekran
```

---

## 1.4 Expo Nedir?

**Expo**, React Native üzerine kurulu bir framework ve araç setidir. React Native'in resmi dokümantasyonu da yeni projeler için bir framework (Expo) kullanılmasını önerir.

### Expo'nun sağladıkları

- **Expo Go / Development Build:** Xcode veya Android Studio ile uğraşmadan uygulamayı telefonda anında test etme.
- **Expo Router:** Dosya tabanlı navigasyon (Next.js benzeri).
- **Expo SDK:** Kamera, konum, bildirim gibi hazır ve bakımı yapılan paketler.
- **EAS (Expo Application Services):** Bulutta build alma ve mağazalara gönderme.

### "Expo kullanırsam kısıtlanır mıyım?"

**Hayır.** Günümüzde Expo ile istenilen native kod yazılabilir ve her kütüphane kullanılabilir. Eskiden geçerli olan bu kısıtlama artık yoktur.

---

## 1.5 Güncel Sürüm Durumu (Ekim 2026)

- React Native **her iki ayda bir** yeni minor sürüm yayınlar (yılda ~6 sürüm). Ekim 2026 itibarıyla güncel sürüm **0.88**.
- **Expo SDK 55** ile eski mimari (Legacy Architecture) desteği tamamen kaldırıldı. Artık yalnızca **Yeni Mimari** vardır.
- En güncel Expo sürümü: **SDK 58**.

> ⚠️ **Dikkat:** İnternette `bridge`, `react-native link`, `expo eject` gibi terimlerin geçtiği eski tutorial'lar bulunur. Bunlar güncelliğini yitirmiştir.

---

## 1.6 Alternatiflerle Karşılaştırma

|                        | React Native              | Flutter                        | Native (Swift / Kotlin)        |
| ---------------------- | ------------------------- | ------------------------------ | ------------------------------ |
| **Dil**                | JavaScript / TypeScript   | Dart                           | Swift + Kotlin (iki ayrı kod)  |
| **UI**                 | Gerçek native bileşenler  | Kendi motoruyla kendisi çizer  | Native                         |
| **Web bilgisi aktarımı** | Çok yüksek              | Düşük                          | Yok                            |
| **Kod paylaşımı**      | iOS + Android + Web       | iOS + Android + Web            | Yok                            |

**React Native'in en büyük avantajları:**

- React/JS bilenler için kısa öğrenme eğrisi
- Devasa npm ekosistemi
- Büyük şirketlerde kullanılması (Instagram, Discord, Shopify, Microsoft Office'in bazı bölümleri vb.)

---

## 1.7 Ön Koşullar

| Konu                    | Gereklilik                                                                 |
| ----------------------- | -------------------------------------------------------------------------- |
| **JavaScript temelleri** | **Şart** — değişkenler, fonksiyonlar, arrow function, destructuring, spread, `map`/`filter`, `async`/`await` |
| **React**               | Faydalı ama şart değil (ilerleyen konularda işlenecek)                    |
| **TypeScript**          | Expo şablonları varsayılan olarak TS kullanır; temel düzeyde öğrenilecek  |

---

## Özet

- React Native, JS/TS + React ile **gerçek native** iOS/Android uygulamaları yazmayı sağlar.
- Web React'ten farkı yalnızca kullanılan bileşenlerdir (`div` → `View`, `p` → `Text` vb.); mantık aynıdır.
- **Yeni Mimari:** JSI (senkron, hızlı iletişim) + Fabric (render) + TurboModules (lazy native modüller) + Codegen.
- **Hermes**, varsayılan JS motorudur; bytecode sayesinde hızlı açılış sağlar.
- Yeni projelere **Expo** ile başlamak resmi olarak önerilir ve herhangi bir kısıtlama getirmez.
- Eski "Bridge" mimarisi artık desteklenmiyor; eski kaynaklara dikkat edilmeli.

---

**Sonraki konu:** [02 - Geliştirme Ortamı Kurulumu](./02-gelistirme-ortami.md)
