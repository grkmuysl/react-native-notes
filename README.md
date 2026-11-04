# 📱 React Native Öğrenme Notları

Sıfırdan başlayarak React Native'i tüm temel konularıyla öğrenirken tuttuğum notlar. Her konu ayrıntılı açıklamalar, çalıştırılabilir kod örnekleri ve konunun sonunda bir **"React (Web) ile Karşılaştırma"** bölümü içerir: web'de aynı işin nasıl yapıldığı, nelerin ortak olduğu ve nelerin farklı olduğu.

> 📅 **Sürüm bilgisi:** Notlar Ekim–Kasım 2026'da, **Expo SDK 58 / React Native 0.88 / React 19.2** dönemine göre yazıldı. Bazı bölümlerde SDK 57 ve önceki sürümlerle olan farklar ayrıca belirtildi. Expo ve React Native hızlı değiştiği için bir API'yi kullanmadan önce resmi dokümantasyonu kontrol etmek iyi bir alışkanlıktır.

---

## 🗺️ Yol Haritası

### Temeller

| # | Konu | İçerik |
|---|---|---|
| 01 | [React Native Nedir, Nasıl Çalışır?](./01-react-native-nedir.md) | Tanım, Yeni Mimari (JSI, Fabric, TurboModules), Hermes, Expo, alternatiflerle karşılaştırma |
| 02 | [Geliştirme Ortamı Kurulumu](./02-gelistirme-ortami.md) | Node.js, VS Code, Expo Go, ilk proje, Metro, proje yapısı, sık sorunlar |
| 03 | [JavaScript ve TypeScript Temelleri](./03-js-ts-temelleri.md) | Destructuring, spread, dizi metotları, async/await, TypeScript tipleri |
| 04 | [React Temelleri: Component, JSX, Props](./04-react-temelleri.md) | Component, JSX kuralları, props, children, fonksiyon prop'ları, `key` |

### Arayüz

| # | Konu | İçerik |
|---|---|---|
| 05 | [Core Components](./05-core-components.md) | View, Text, Image, Pressable, TextInput, ScrollView, Modal, Safe Area, Platform |
| 06 | [Stil Verme: StyleSheet ve Flexbox](./06-stil-flexbox.md) | StyleSheet, Flexbox ve web'den farkları, gölge, responsive, dark mode, tema |
| 07 | [State ve Hooks](./07-state-hooks.md) | useState, useEffect, useRef, useMemo/useCallback, custom hook'lar, `useFocusEffect`, `AppState` |
| 08 | [Listeler: FlatList ve SectionList](./08-listeler.md) | Sanallaştırma, pull-to-refresh, sonsuz kaydırma, performans, SectionList |
| 09 | [Kullanıcı Etkileşimi ve Formlar](./09-formlar.md) | Klavye yönetimi, autofill, React Hook Form, Zod, haptics, Alert |

### Uygulama Mimarisi

| # | Konu | İçerik |
|---|---|---|
| 10 | [Navigasyon (Expo Router)](./10-navigasyon.md) | Dosya tabanlı rotalar, Stack, Tabs, NativeTabs, modal, `Stack.Protected`, deep linking |
| 11 | [API'den Veri Çekme](./11-veri-cekme.md) | fetch incelikleri, API katmanı, TanStack Query, infinite query, mutation, RN entegrasyonu |
| 12 | [Global State Yönetimi](./12-global-state.md) | Context API, performans tuzağı, Zustand, seçiciler, persist |
| 13 | [Yerel Veri Saklama](./13-yerel-veri.md) | AsyncStorage, MMKV, SecureStore, SQLite, splash + oturum, dosya sistemi |

### Cihaz ve Deneyim

| # | Konu | İçerik |
|---|---|---|
| 14 | [Native Özellikler](./14-native-ozellikler.md) | İzinler, kamera, galeri, konum, bildirimler, biyometri, paylaşma |
| 15 | [Animasyonlar](./15-animasyonlar.md) | İki thread, Reanimated 4 (CSS transitions/animations, layout, worklets), Gesture Handler 3 |

### Kalite ve Yayın

| # | Konu | İçerik |
|---|---|---|
| 16 | [Performans, Test ve Debugging](./16-performans-test-debug.md) | React Native DevTools, performans sorunları, Jest, RNTL v14, Maestro, CI |
| 17 | [Build Alma ve Mağazaya Yayınlama](./17-build-yayinlama.md) | Development build, EAS Build/Submit/Update, sürümleme, mağaza gereksinimleri |

---

## 📐 Notların Yapısı

Her not aynı düzende ilerler:

1. **İçindekiler**: konunun alt başlıklarına bağlantılar
2. **Konu anlatımı**: kavramlar, kod örnekleri, ⚠️ sık yapılan hatalar
3. **🌐 React'te notları**: her bölümün sonunda web'deki karşılığı
4. **Hepsi bir arada örneği**: konunun tüm kavramlarını birleştiren çalıştırılabilir bir ekran/uygulama
5. **🔁 React (Web) ile Karşılaştırma**: ✅ ortak olanlar, ⚖️ farklı olanlar tablosu ve aynı işin iki platformdaki hali
6. **Özet**: konunun kısa tekrarı

### İşaretler

| İşaret | Anlamı |
|---|---|
| ⭐ | Özellikle önemli bölüm |
| ⚠️ | Sık yapılan hata / dikkat edilmesi gereken nokta |
| 📌 | Sürüm notu veya ek bilgi |
| 🌐 | React (web) karşılığı |
| 💡 | İpucu |

---

## 🧭 Notlar Arasındaki Bağlantılar

Konular birbirinin üzerine kurulu. Örnek uygulamalar da konudan konuya büyüyor:

```
03 JS/TS ──▶ 04 React ──▶ 05 Bileşenler ──▶ 06 Stil
                                   │
                                   ▼
         07 State/Hooks ──▶ 08 Listeler ──▶ 09 Formlar
                                   │
                                   ▼
10 Navigasyon (mini mağaza) ──▶ 11 TanStack Query ──▶ 12 Zustand (sepet)
                                   │
                                   ▼
         13 Depolama (oturum, notlar) ──▶ 14 Native (anı defteri)
                                   │
                                   ▼
         15 Animasyon ──▶ 16 Test ──▶ 17 Yayın (Mağazam)
```

---

## 🧰 Kullanılan Başlıca Araçlar

| Alan | Araç |
|---|---|
| Framework | [Expo](https://docs.expo.dev) + [React Native](https://reactnative.dev) |
| Dil | TypeScript |
| Navigasyon | Expo Router |
| Sunucu verisi | TanStack Query |
| Global state | Context API, Zustand |
| Formlar | React Hook Form + Zod |
| Depolama | AsyncStorage, MMKV, expo-secure-store, expo-sqlite |
| Animasyon | Reanimated 4, Gesture Handler 3 |
| Resim | expo-image |
| Test | Jest (jest-expo), React Native Testing Library, Maestro |
| Build / Yayın | EAS Build, EAS Submit, EAS Update |

---

## 📚 Kaynaklar

- [React Native Dokümantasyonu](https://reactnative.dev/docs/getting-started)
- [Expo Dokümantasyonu](https://docs.expo.dev)
- [Expo Router](https://docs.expo.dev/router/introduction/)
- [React Dokümantasyonu](https://react.dev)
- [TanStack Query](https://tanstack.com/query/latest)
- [Zustand](https://zustand.docs.pmnd.rs)
- [React Hook Form](https://react-hook-form.com) · [Zod](https://zod.dev)
- [Reanimated](https://docs.swmansion.com/react-native-reanimated/) · [Gesture Handler](https://docs.swmansion.com/react-native-gesture-handler/)
- [React Native Testing Library](https://oss.callstack.com/react-native-testing-library/)
- [Maestro](https://maestro.dev)

---

## 🚀 Nasıl Kullanılır?

1. Notları sırayla oku; her konu bir öncekinin üzerine kurulu.
2. Örnekleri bir Expo projesinde (`npx create-expo-app@latest`) çalıştırarak dene.
3. Web'den geliyorsan her notun sonundaki **"React (Web) ile Karşılaştırma"** bölümüyle başlamak hızlı bir genel bakış sağlar.
4. Sürüme bağlı bilgileri (📌) kendi projendeki Expo SDK sürümüyle karşılaştır.
