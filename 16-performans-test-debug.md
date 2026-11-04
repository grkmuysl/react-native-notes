# 16 - Performans, Test ve Debugging

> Kısa formül: **"Test yazma felsefesi ve React araçları iki platformda aynı; mobilde ek olarak native modülleri taklit etmeyi, gerçek cihazda ve release build'de ölçmeyi ve iki thread'li dünyada performansı düşünmeyi öğrenirsin."**

## İçindekiler

**A — Debugging**
- [16.1 console.log ve LogBox](#161-i̇lk-araçlar-consolelog-ve-logbox)
- [16.2 React Native DevTools](#162-react-native-devtools-)
- [16.3 Sık Karşılaşılan Hatalar](#163-sık-karşılaşılan-hatalar-ve-çözümleri)
- [16.4 Hata Sınırları ve Production Hataları](#164-hata-sınırları-ve-production-hataları)

**B — Performans**
- [16.5 Önce Ölç, Sonra Optimize Et](#165-altın-kural-önce-ölç-sonra-optimize-et)
- [16.6 Sık Performans Sorunları](#166-sık-performans-sorunları-ve-çözümleri-)

**C — Test**
- [16.7 Test Piramidi](#167-test-piramidi)
- [16.8 Jest Kurulumu](#168-jest-kurulumu)
- [16.9 Birim Testleri](#169-birim-testleri-saf-fonksiyonlar-ve-storelar)
- [16.10 React Native Testing Library](#1610-component-testleri-react-native-testing-library-)
- [16.11 Mock'lama](#1611-mocklama-dış-bağımlılıkları-taklit-etmek)
- [16.12 Hook ve Rota Testleri](#1612-hook-ve-rota-testleri)
- [16.13 E2E Testleri](#1613-uçtan-uca-e2e-testler)
- [16.14 GitHub Actions ile CI](#1614-hepsini-otomatikleştirmek-github-actions)
- [16.15 Örnek: Test Edilebilir Sepet](#1615-örnek-test-edilebilir-sepet-özelliği)

- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

# A — Debugging

## 16.1 İlk Araçlar: console.log ve LogBox

```tsx
console.log("Ürün:", product);
console.warn("Bu API yakında kalkacak");
console.error("Ödeme başarısız", error);
```

- Çıktılar `npx expo start` **terminalinde** ve DevTools **Console** sekmesinde görünür.
- **LogBox** (yalnızca geliştirmede): uyarılar altta **sarı**, hatalar **kırmızı tam ekran**.
- Kırmızı ekrandaki call stack'te **kendi dosyandan** gelen en üst satır genelde asıl sebeptir.
- Production'da LogBox yok → hatalar uygulamayı çökertir (16.4).

> 🌐 **React'te:** Aynı `console` API'si; LogBox'ın karşılığı Vite/Next.js hata overlay'idir.

---

## 16.2 React Native DevTools ⭐

`npx expo start` çalışırken terminalde **`j`** (veya geliştirici menüsünden "Open DevTools"). React Native 0.83'ten itibaren ayrı bir **masaüstü uygulaması** olarak gelir.

| Panel                | Ne işe yarar?                                                          |
| -------------------- | ---------------------------------------------------------------------- |
| **Console**          | Loglar, hata nesneleri, canlı JS çalıştırma                            |
| **Sources**          | Kaynak dosyalar, **breakpoint**, adım adım çalıştırma                  |
| **Network** (0.83+)  | İstekler, süreler, başlıklar, cevap önizlemesi                         |
| **Performance** (0.83+) | JS çalışması, React render'ları ve ağ olayları tek zaman çizelgesinde |
| **Memory**           | Bellek kullanımı, heap snapshot                                        |
| **React Components** | Component ağacı, props / state'i canlı inceleme                        |
| **React Profiler**   | Hangi component ne kadar sürede, neden render oldu                     |

> Expo uygulamalarında ağ istekleri için ayrıca **"Expo Network"** paneli görülebilir.

### Breakpoint

```tsx
const handleCheckout = () => {
  debugger; // DevTools açıksa çalışma burada durur
  const total = selectCartTotal(useCartStore.getState());
  // ...
};
```

- Veya Sources'ta satır numarasına tıkla.
- Durunca: değişkenin üstüne gel → değer; **Step over**, **Step into**, **Resume**.

### Geliştirici menüsü (cihazı salla / terminalde `m`)

| Seçenek                          | Görevi                                               |
| -------------------------------- | ---------------------------------------------------- |
| Reload                           | Yeniden yükle (terminalde `r`)                       |
| Open DevTools                    | DevTools'u aç                                        |
| Toggle Element Inspector         | Öğeye dokun → stil ve component bilgisi              |
| Toggle Performance Monitor       | Canlı **JS FPS** ve **UI FPS**                       |
| Fast Refresh aç / kapa           | Kaydedince otomatik güncelleme                       |

> **JS FPS** düşük → JS thread meşgul. **UI FPS** düşük → çizim / native taraf (Konu 15.1).

> 🌐 **React'te:** Chrome DevTools ile neredeyse aynı arayüz ve aynı React DevTools (Components, Profiler). Fark: tarayıcıda değil, telefondaki uygulamaya bağlanan ayrı pencerede.

---

## 16.3 Sık Karşılaşılan Hatalar ve Çözümleri

| Hata / belirti                                                   | Sebep                                                          | Çözüm                                                       |
| ---------------------------------------------------------------- | -------------------------------------------------------------- | ----------------------------------------------------------- |
| *Text strings must be rendered within a `<Text>` component*      | Çıplak metin veya `{count && ...}` ile `0`                     | `<Text>` içine al; `{count > 0 && ...}`                     |
| *undefined is not a function* / *Cannot read property of undefined* | Veri gelmeden kullanıldı                                    | `?.`, `isPending` kontrolü, varsayılan değer                |
| *Cannot find native module 'X'*                                  | Native kodlu paket **Expo Go'da yok**                          | Development build veya Expo Go uyumlu alternatif           |
| *Rendered more hooks than during the previous render*            | Hook koşul içinde / erken return sonrası                       | Hook'ları en üste taşı                                      |
| *Maximum update depth exceeded*                                  | Render / effect içinde sürekli `setState`                      | Bağımlılıkları düzelt, türetilmiş değer                     |
| *VirtualizedLists should never be nested...*                     | FlatList ScrollView içinde                                     | `ListHeaderComponent`                                       |
| Değişiklik yansımıyor                                            | Metro önbelleği                                                | `npx expo start --clear`                                    |
| Paket sürüm uyarıları                                            | SDK ile uyumsuz sürüm                                          | `npx expo install --fix`                                    |
| "Bir şeyler yanlış ama ne?"                                      | Proje yapılandırması                                           | `npx expo-doctor`                                           |

### Çalıştırmadan hata yakalayan komutlar

```bash
npx tsc --noEmit   # TypeScript tip kontrolü
npx expo lint      # ESLint (hook kuralları dahil)
```

---

## 16.4 Hata Sınırları ve Production Hataları

### Error boundary (Expo Router)

Rota dosyasından `ErrorBoundary` export edilir:

```tsx
// app/product/[id].tsx
import { View, Text, Pressable } from "react-native";
import type { ErrorBoundaryProps } from "expo-router";

export function ErrorBoundary({ error, retry }: ErrorBoundaryProps) {
  return (
    <View style={{ flex: 1, alignItems: "center", justifyContent: "center", gap: 12, padding: 24 }}>
      <Text style={{ fontSize: 40 }}>😵</Text>
      <Text>Bu sayfa yüklenirken bir sorun oluştu.</Text>
      <Text style={{ color: "#9ca3af", fontSize: 12 }}>{error.message}</Text>
      <Pressable onPress={retry}>
        <Text style={{ color: "#2563eb" }}>Tekrar dene</Text>
      </Pressable>
    </View>
  );
}

export default function ProductScreen() { /* ... */ }
```

> Kök `_layout.tsx`'teki `ErrorBoundary` = tüm uygulama için son savunma hattı.

### Production'da hata takibi

- **Sentry** (`@sentry/react-native`): çökme raporları, cihaz / OS bilgisi, breadcrumbs, performans izleme.
- Alternatifler: EAS izleme servisleri, Firebase Crashlytics.
- ⚠️ Kod minify + Hermes bytecode → okunabilir satır numaraları için **source map** yüklenmeli (Sentry Expo entegrasyonu build sırasında otomatik yapar).

> 🌐 **React'te:** Error boundary aynı kavram (`error.tsx`, `react-error-boundary`); Sentry web SDK'sı ve source map gerekliliği aynı.

---

# B — Performans

## 16.5 Altın Kural: Önce Ölç, Sonra Optimize Et

```
1. Sorunu gözle   → "Liste kaydırırken takılıyor"
2. Release build'de tekrar dene   ← dev mode çok daha yavaş!
3. Ölç   → Performance Monitor, Performance paneli, React Profiler
4. Asıl sebebi bul
5. Düzelt
6. Tekrar ölç → gerçekten iyileşti mi?
```

### Development ≠ Production

Dev mode'da ek kontroller, Fast Refresh, Strict Mode çift render, minify edilmemiş kod çalışır.

```bash
npx expo start --no-dev --minify          # JS'i production modunda çalıştır (hızlı kontrol)
npx expo run:android --variant release    # gerçek release build (development build kurulumu gerekir)
```

> Performans kararları **release build** üzerinde ve **düşük-orta segment Android** cihazda verilmelidir.

### Kendi ölçümlerin: Web Performance API'leri

```tsx
performance.mark("checkout-start");
await submitOrder();
performance.mark("checkout-end");
performance.measure("checkout", "checkout-start", "checkout-end");
```

- DevTools **Performance** panelinde görünür.
- `PerformanceObserver` ile production build'lerde de okunabilir → gerçek kullanıcı metrikleri.

---

## 16.6 Sık Performans Sorunları ve Çözümleri ⭐

### 1. Gereksiz render'lar

| Sebep                                                         | Çözüm                                                  | Konu |
| ------------------------------------------------------------- | ------------------------------------------------------ | ---- |
| Üst render olunca tüm çocuklar render                         | React Compiler; yoksa `memo` + `useCallback`           | 7.9  |
| Context `value` değişince tüm tüketiciler render              | Context'i böl, `useMemo`; sık değişen veri → Zustand   | 12.4 |
| Zustand'da seçicisiz kullanım / yeni obje döndüren seçici     | Dar seçici, `useShallow`                               | 12.6 |
| Her render'da yeni obje / fonksiyon prop                      | Sabitle veya component dışına çıkar                    | 7.9  |
| Arka plandaki ekranlar güncelleniyor                          | `subscribed: useIsFocused()`                           | 11.7 |

> React Profiler ayarlarından **"Why did this render?"** bilgisi açılabilir.

### 2. Uzun listeler

| Sebep                                   | Çözüm                              | Konu |
| --------------------------------------- | ---------------------------------- | ---- |
| `ScrollView` + `map` ile yüzlerce öğe   | `FlatList`                         | 8.1  |
| Satır her seferinde render              | `memo`'lu satır, sabit `renderItem`| 8.7  |
| Satır yüksekliği ölçülüyor              | Sabitse `getItemLayout`            | 8.7  |
| FlatList ScrollView içinde              | `ListHeaderComponent`              | 8.9  |
| Çok büyük / karmaşık listeler           | FlashList / Legend List            | 8.12 |

### 3. Resimler

| Sebep                                          | Çözüm                                                 |
| ---------------------------------------------- | ----------------------------------------------------- |
| Dev resim küçük kutuda                         | Sunucudan **küçük boyut** (thumbnail) iste            |
| Önbellek yok                                   | `expo-image` (disk + bellek önbelleği)                |
| Yüklenirken boşluk / zıplama                   | `placeholder` (blurhash), sabit boyut / `aspectRatio` |
| Yüklenen fotoğraf çok büyük                    | `quality` ile sıkıştır (Konu 14.2)                    |

### 4. Animasyon takılması

| Sebep                                      | Çözüm                                        | Konu  |
| ------------------------------------------ | -------------------------------------------- | ----- |
| Her karede `setState`                      | Shared value                                 | 15.6  |
| `width` / `height` / `top` canlandırılıyor | `transform` / `opacity`                      | 15.11 |
| `Animated` + `useNativeDriver: false`      | Reanimated veya `useNativeDriver: true`      | 15.9  |

### 5. JS thread'ini bloke eden işler

```tsx
// ❌ Her render'da sıralama
const sorted = products.sort(/* ... */);

// ✅ Yalnızca products değişince
const sorted = useMemo(() => [...products].sort(/* ... */), [products]);
```

- Ağır hesaplamaları render'dan çıkar.
- Ertelemek için: `requestIdleCallback(() => heavyWork())` (SDK 58'de `InteractionManager` kaldırıldı).
- Gerçekten ağır işler → native modüller / worklet tabanlı çözümler.

### 6. Açılış süresi

| Sebep                                      | Çözüm                                                    |
| ------------------------------------------ | -------------------------------------------------------- |
| Açılışta çok iş                            | Yalnızca ilk ekran için gerekeni yükle                   |
| Büyük bağımlılıklar                        | Gerekeni import et (`lodash/debounce`), hafif alternatif |
| Gereksiz font / büyük görsel pakette       | Kaldır / optimize et                                     |
| Splash erken kapanıp boş ekran             | Hazır olunca `hideAsync` (Konu 13.7)                     |

> Hermes kodu bytecode'a çevirerek açılışı hızlandırır. Paket içeriğini incelemek için **Expo Atlas**.

### 7. Bellek sızıntıları

- Effect'lerde eksik **cleanup** (zamanlayıcı, dinleyici, abonelik) → en sık sebep.
- Kamera / konum takibi ekrandan çıkınca kapatılmamış.
- DevTools **Memory** → iki heap snapshot alıp karşılaştır.

> 🌐 **React'te:** Render optimizasyonu, sanallaştırma, resim optimizasyonu, bundle küçültme aynı başlıklar. Web'de Lighthouse ve Core Web Vitals (LCP, INP, CLS); mobilde FPS, açılış süresi, bellek. Web'de CPU throttling simülasyonu; mobilde **gerçek düşük segment cihaz**.

---

# C — Test

## 16.7 Test Piramidi

```
            ▲   E2E (Maestro / Detox)
           ╱ ╲    Gerçek uygulama, cihaz/simülatör. Az, yavaş, en gerçekçi.
          ╱───╲
         ╱     ╲  Component (React Native Testing Library)
        ╱       ╲   Ekranı kullanıcı gibi kullan. Orta sayıda.
       ╱─────────╲
      ╱           ╲ Birim (Jest)
     ╱             ╲  Saf fonksiyonlar, store'lar, hook'lar. Çok, çok hızlı.
    ╱───────────────╲
   ╱  Statik kontrol  ╲ TypeScript + ESLint: yazarken yakalar.
  ╱───────────────────╲
```

### Neyi test etmeli?

- **İş mantığı:** sepet toplamı, indirim, doğrulama kuralları
- **Kritik akışlar:** giriş, kayıt, ödeme
- **Daha önce hata çıkmış yerler** (aynı hata geri gelmesin)

---

## 16.8 Jest Kurulumu

```bash
npx expo install jest-expo jest @types/jest --dev
```

```json
// package.json
{
  "scripts": {
    "test": "jest --watchAll"
  },
  "jest": {
    "preset": "jest-expo"
  }
}
```

- `jest-expo` → RN ve Expo modülleri için hazır ayarlar.
- Test dosyaları: `*.test.ts(x)` veya `__tests__/` klasörü.

> ⚠️ Test dosyaları `app/` (rotalar) klasörüne **konmaz**; Expo Router onları ekran sanır.

---

## 16.9 Birim Testleri: Saf Fonksiyonlar ve Store'lar

### Saf fonksiyon

```tsx
// lib/price.ts
export function formatPrice(value: number) {
  return `${value.toLocaleString("tr-TR", { minimumFractionDigits: 2, maximumFractionDigits: 2 })} ₺`;
}

export function applyDiscount(price: number, percent: number) {
  if (percent < 0 || percent > 100) throw new Error("Geçersiz indirim");
  return Math.round(price * (100 - percent)) / 100;
}
```

```tsx
// lib/__tests__/price.test.ts
import { formatPrice, applyDiscount } from "../price";

describe("applyDiscount", () => {
  it("yüzde indirimi uygular", () => {
    expect(applyDiscount(200, 25)).toBe(150);
  });

  it("indirim 0 ise fiyat değişmez", () => {
    expect(applyDiscount(99.9, 0)).toBe(99.9);
  });

  it("geçersiz indirimde hata fırlatır", () => {
    expect(() => applyDiscount(100, 120)).toThrow("Geçersiz indirim");
  });
});

describe("formatPrice", () => {
  it("Türkçe biçimde gösterir", () => {
    expect(formatPrice(1234.5)).toBe("1.234,50 ₺");
  });
});
```

**Yapı:** `describe` (grup) → `it` / `test` (senaryo) → `expect(gerçek).toBe(beklenen)`

**Eşleştiriciler:** `toBe`, `toEqual`, `toBeTruthy`, `toBeNull`, `toContain`, `toHaveLength`, `toThrow`, `toHaveBeenCalledWith`, `toMatchObject`

### Zustand store testi (React gerekmez)

```tsx
// stores/__tests__/cart.test.ts
import { useCartStore, selectCartCount, selectCartTotal } from "../cart";

jest.mock("@react-native-async-storage/async-storage", () =>
  require("@react-native-async-storage/async-storage/jest/async-storage-mock")
);

const kalem = { id: 1, title: "Kalem", price: 10, thumbnail: "" };
const defter = { id: 2, title: "Defter", price: 45, thumbnail: "" };

beforeEach(() => {
  useCartStore.setState({ items: [] }); // her testten önce temiz sepet
});

it("aynı ürün eklenince adet artar", () => {
  const { addItem } = useCartStore.getState();
  addItem(kalem);
  addItem(kalem);

  const state = useCartStore.getState();
  expect(state.items).toHaveLength(1);
  expect(state.items[0].quantity).toBe(2);
});

it("toplamı ve adedi doğru hesaplar", () => {
  const { addItem } = useCartStore.getState();
  addItem(kalem);
  addItem(kalem);
  addItem(defter);

  const state = useCartStore.getState();
  expect(selectCartCount(state)).toBe(3);
  expect(selectCartTotal(state)).toBe(65);
});

it("adet 0 olunca ürün silinir", () => {
  const { addItem, setQuantity } = useCartStore.getState();
  addItem(kalem);
  setQuantity(kalem.id, 0);
  expect(useCartStore.getState().items).toHaveLength(0);
});
```

> Seçicileri dışa aktarmanın ve store'u React dışından kullanabilmenin (Konu 12) bir faydası daha: iş mantığı UI olmadan test edilir.

> 🌐 **React'te:** Jest / Vitest ile **birebir aynı** test kodu.

---

## 16.10 Component Testleri: React Native Testing Library ⭐

**Felsefe:** Uygulamayı **kullanıcının kullandığı gibi** test et — iç state'e değil, ekranda görünen metne, rollere, etiketlere bak.

```bash
npx expo install @testing-library/react-native --dev
```

> Ek bağımlılıklar için kütüphanenin kurulum sayfasına bakılmalı (sürüme göre değişebilir).

### ⚠️ v14: her şey async

RNTL v14 → React 19'un async render modeli; `render`, `renderHook`, `fireEvent`, `act`, `rerender`, `unmount` **`await`** ister.

```tsx
// v13 ve öncesi (eski örnekler)
render(<Counter />);
fireEvent.press(screen.getByText("Artır"));

// v14 (güncel)
await render(<Counter />);
await fireEvent.press(screen.getByText("Artır"));
```

> Eski testler için codemod: `npx codemod@latest rntl-v14-async-functions --target ./src`

### İlk component testi

```tsx
// components/__tests__/Counter.test.tsx
import { render, screen, fireEvent } from "@testing-library/react-native";
import { Counter } from "../Counter";

it("butona basınca sayı artar", async () => {
  await render(<Counter />);

  expect(screen.getByText("Sayı: 0")).toBeOnTheScreen();

  await fireEvent.press(screen.getByRole("button", { name: "Artır" }));

  expect(screen.getByText("Sayı: 1")).toBeOnTheScreen();
});
```

### Sorgular

| Önek            | Bulamazsa        | Ne zaman?                                         |
| --------------- | ---------------- | ------------------------------------------------- |
| `getBy...`      | Hata fırlatır    | Öğe **olmalı**                                    |
| `queryBy...`    | `null`           | Öğe **olmamalı**                                  |
| `findBy...`     | Bekler (async)   | Öğe **biraz sonra** gelecek (API cevabı)          |
| `getAllBy...`   | Dizi             | Birden çok öğe                                    |

### Öncelik sırası

1. `getByRole("button", { name: "Kaydet" })` — rol + erişilebilir ad (**erişilebilir uygulama = test edilebilir uygulama**)
2. `getByLabelText("E-posta")`
3. `getByPlaceholderText("ornek@mail.com")`
4. `getByText("Hoş geldin")`
5. `getByTestId("submit-btn")` — son çare

**Eşleştiriciler:** `toBeOnTheScreen()`, `toHaveTextContent()`, `toBeDisabled()`, `toBeEnabled()`, `toHaveDisplayValue()`, `toBeVisible()`

### fireEvent vs userEvent

```tsx
import { userEvent } from "@testing-library/react-native";

const user = userEvent.setup();
await user.type(screen.getByPlaceholderText("E-posta"), "ali@test.com");
await user.press(screen.getByRole("button", { name: "Giriş Yap" }));
```

| | `fireEvent` | `userEvent` |
| --- | --- | --- |
| **Ne yapar?** | Tek bir olayı doğrudan tetikler | Gerçek kullanıcıyı taklit eder (her harf, odak, pressIn/Out) |
| **Ne zaman?** | Basit durumlar | Formlar, gerçekçi etkileşim |

### Form testi

> `LoginForm`: e-posta ve şifre alanları + "Giriş Yap" butonu olan, `onSubmit` prop'u alan form (Konu 9).

```tsx
// components/__tests__/LoginForm.test.tsx
import { render, screen, userEvent } from "@testing-library/react-native";
import { LoginForm } from "../LoginForm";

describe("LoginForm", () => {
  it("geçersiz e-postada hata gösterir ve göndermez", async () => {
    const onSubmit = jest.fn();
    const user = userEvent.setup();
    await render(<LoginForm onSubmit={onSubmit} />);

    await user.type(screen.getByPlaceholderText("E-posta"), "gecersiz");
    await user.press(screen.getByRole("button", { name: "Giriş Yap" }));

    expect(await screen.findByText("Geçerli bir e-posta gir")).toBeOnTheScreen();
    expect(onSubmit).not.toHaveBeenCalled();
  });

  it("geçerli bilgilerle onSubmit'i doğru verilerle çağırır", async () => {
    const onSubmit = jest.fn().mockResolvedValue(undefined);
    const user = userEvent.setup();
    await render(<LoginForm onSubmit={onSubmit} />);

    await user.type(screen.getByPlaceholderText("E-posta"), "ali@test.com");
    await user.type(screen.getByPlaceholderText("Şifre"), "Sifre1234");
    await user.press(screen.getByRole("button", { name: "Giriş Yap" }));

    expect(onSubmit).toHaveBeenCalledWith({ email: "ali@test.com", password: "Sifre1234" });
  });
});
```

> Test ne RHF'yi ne Zod'u ne de iç state'i bilir. Formun içi değişse de test geçer → **iyi testin işareti**.

> 🌐 **React'te:** React Testing Library ile aynı felsefe ve neredeyse aynı API. Farklar: `click` → `press`, `toBeInTheDocument` → `toBeOnTheScreen`, roller `accessibilityRole`'den gelir, v14'te `await render`.

---

## 16.11 Mock'lama: Dış Bağımlılıkları Taklit Etmek

```tsx
// Native modül
jest.mock("expo-haptics", () => ({
  impactAsync: jest.fn(),
  notificationAsync: jest.fn(),
  selectionAsync: jest.fn(),
  ImpactFeedbackStyle: {},
  NotificationFeedbackType: {},
}));

// Kendi API katmanın
jest.mock("@/lib/api", () => ({ api: jest.fn() }));
import { api } from "@/lib/api";
(api as jest.Mock).mockResolvedValueOnce({ products: [{ id: 1, title: "Kalem", price: 10 }], total: 1 });

// Zaman (zamanlayıcı, debounce)
jest.useFakeTimers();
jest.advanceTimersByTime(300);
```

> Daha gerçekçi ağ taklidi: **MSW** (HTTP seviyesinde sahte cevaplar; web ile paylaşılabilir).

### TanStack Query kullanan component'ler

Her test kendi temiz `QueryClient`'ı ile, **retry kapalı**:

```tsx
// test-utils.tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { render } from "@testing-library/react-native";
import type { ReactElement } from "react";

export function renderWithClient(ui: ReactElement) {
  const client = new QueryClient({ defaultOptions: { queries: { retry: false, gcTime: Infinity } } });
  return render(<QueryClientProvider client={client}>{ui}</QueryClientProvider>);
}
```

```tsx
it("ürünleri listeler", async () => {
  (api as jest.Mock).mockResolvedValueOnce({
    products: [{ id: 1, title: "Kalem", price: 10, thumbnail: "", rating: 4 }],
    total: 1, skip: 0, limit: 20,
  });

  await renderWithClient(<ProductList />);

  expect(await screen.findByText("Kalem")).toBeOnTheScreen();
});
```

> 🌐 **React'te:** `jest.mock`, MSW, `QueryClient` sarmalayıcısı **birebir aynı**. Mobile özgü olan: native modüllerin (`expo-*`) mock'lanması.

---

## 16.12 Hook ve Rota Testleri

### Custom hook

```tsx
import { renderHook, act } from "@testing-library/react-native";
import { useToggle } from "@/hooks/useToggle";

it("toggle değeri tersine çevirir", async () => {
  const { result } = await renderHook(() => useToggle(false));
  expect(result.current[0]).toBe(false);

  await act(() => result.current[1]());
  expect(result.current[0]).toBe(true);
});
```

### Expo Router

```tsx
import { renderRouter, screen, testRouter } from "expo-router/testing-library";
import { Text } from "react-native";

it("profile sayfasına gider", async () => {
  await renderRouter({
    index: () => <Text>Ana sayfa</Text>,
    profile: () => <Text>Profil</Text>,
  });

  await testRouter.push("/profile");

  expect(screen).toHavePathname("/profile");
  expect(screen.getByText("Profil")).toBeOnTheScreen();
});
```

> SDK 58: `expo-router/testing-library` RNTL v14+ ister; `renderRouter` ve `testRouter` metotları **`await`** edilir.

---

## 16.13 Uçtan Uca (E2E) Testler

Uygulama simülatörde / cihazda gerçekten açılır; kullanıcı gibi dokunulur, yazılır, kaydırılır.

### Maestro (önerilen başlangıç)

```yaml
# .maestro/login.yaml
appId: com.magazam.app
---
- launchApp:
    clearState: true
- tapOn: "E-posta"
- inputText: "ali@test.com"
- tapOn: "Şifre"
- inputText: "Sifre1234"
- tapOn: "Giriş Yap"
- assertVisible: "Ürünler"
- scrollUntilVisible:
    element: "Powerbank"
- tapOn: "Powerbank"
- tapOn: "Sepete Ekle"
- assertVisible: "1" # sepet rozeti
```

```bash
maestro test .maestro/login.yaml
```

- YAML ile yazılır, kurulumu kolaydır.
- Öğeleri metin ve `accessibilityLabel` ile bulur.
- Gerçek build üzerinde çalışır (Konu 17); EAS otomasyon akışlarında da çalıştırılabilir.

**Detox:** JS / TS ile yazılan, daha programatik alternatif.

> E2E testleri yavaş ve kırılgandır → yalnızca **en kritik birkaç akış**.

> 🌐 **React'te:** Playwright / Cypress karşılığı. Mobilde gerçek build + simülatör / cihaz gerektiği için kurulum daha ağırdır.

---

## 16.14 Hepsini Otomatikleştirmek: GitHub Actions

```yaml
# .github/workflows/ci.yml
name: CI

on:
  push:
    branches: [main]
  pull_request:

jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: lts/*
          cache: npm
      - run: npm ci
      - run: npx tsc --noEmit   # tip kontrolü
      - run: npx expo lint       # lint
      - run: npx jest --ci       # testler
```

> Pull request'te bir şey bozulursa birleştirmeden **önce** fark edilir.

---

## 16.15 Örnek: Test Edilebilir Sepet Özelliği

Konu 12'deki sepet, test piramidinin her katmanıyla:

```
stores/
├── cart.ts
└── __tests__/cart.test.ts               ← birim (16.9)
components/
├── AddToCartButton.tsx
└── __tests__/AddToCartButton.test.tsx   ← component
.maestro/
└── add-to-cart.yaml                     ← E2E
.github/workflows/ci.yml                 ← otomasyon
```

### Component testi

```tsx
// components/__tests__/AddToCartButton.test.tsx
import { render, screen, userEvent } from "@testing-library/react-native";
import { AddToCartButton } from "../AddToCartButton";
import { useCartStore } from "@/stores/cart";

jest.mock("expo-haptics", () => ({ impactAsync: jest.fn(), ImpactFeedbackStyle: {} }));
jest.mock("@react-native-async-storage/async-storage", () =>
  require("@react-native-async-storage/async-storage/jest/async-storage-mock")
);

const product = { id: 7, title: "Kulaklık", price: 1299, thumbnail: "", rating: 4.5 };

beforeEach(() => useCartStore.setState({ items: [] }));

describe("AddToCartButton", () => {
  it("başlangıçta 'Sepete Ekle' gösterir", async () => {
    await render(<AddToCartButton product={product} />);
    expect(screen.getByText("Sepete Ekle")).toBeOnTheScreen();
  });

  it("eklenince adet seçiciye dönüşür ve store güncellenir", async () => {
    const user = userEvent.setup();
    await render(<AddToCartButton product={product} />);

    await user.press(screen.getByText("Sepete Ekle"));

    expect(screen.getByText("1")).toBeOnTheScreen();
    expect(screen.queryByText("Sepete Ekle")).toBeNull();
    expect(useCartStore.getState().items[0]).toMatchObject({ id: 7, quantity: 1 });
  });

  it("artır / azalt butonları adedi değiştirir, 0'da ürün çıkar", async () => {
    const user = userEvent.setup();
    await render(<AddToCartButton product={product} />);

    await user.press(screen.getByText("Sepete Ekle"));
    await user.press(screen.getByLabelText("Artır"));
    expect(screen.getByText("2")).toBeOnTheScreen();

    await user.press(screen.getByLabelText("Azalt"));
    await user.press(screen.getByLabelText("Azalt"));
    expect(screen.getByText("Sepete Ekle")).toBeOnTheScreen();
    expect(useCartStore.getState().items).toHaveLength(0);
  });
});
```

### E2E akışı

```yaml
# .maestro/add-to-cart.yaml
appId: com.magazam.app
---
- launchApp:
    clearState: true
- tapOn: "Powerbank"
- tapOn: "Sepete Ekle"
- tapOn: "Artır"
- tapOn: "Sepet"
- assertVisible: "Toplam: \\$1198.00"
- tapOn: "Siparişi Tamamla"
- tapOn: "Onayla"
- assertVisible: "Sepetin boş 🛒"
```

### Katmanların görevleri

| Katman                 | Neyi güvenceye alıyor?                                                  | Süre         |
| ---------------------- | ----------------------------------------------------------------------- | ------------ |
| TypeScript + ESLint    | Yanlış prop, eksik alan, hook kuralı ihlali                             | Anında       |
| Birim (store)          | Toplam ve adet hesabı, sıfırda silme                                    | Milisaniyeler|
| Component              | Butonun doğru durumları göstermesi ve store'u güncellemesi              | Saniyeler    |
| E2E                    | Ürün → detay → sepet → sipariş akışının gerçek uygulamada çalışması     | Dakikalar    |
| CI                     | Hepsinin her değişiklikte otomatik çalışması                            | Her push     |

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Ortak olanlar

- `console` API'si, breakpoint, React DevTools (Components, Profiler)
- Error boundary; Sentry ile production hata takibi ve source map gerekliliği
- "Önce ölç, sonra optimize et"; render optimizasyonu, sanallaştırma, resim optimizasyonu, bundle küçültme
- Web Performance API'leri (`performance.mark` / `measure`, `PerformanceObserver`)
- Test piramidi; **Jest**; **Testing Library felsefesi ve API'si**; `jest.mock`, MSW, `QueryClient` sarmalayıcısı
- TypeScript + ESLint, GitHub Actions ile CI

### ⚖️ Farklı olanlar

| Konu                         | React (Web)                                  | React Native                                                       |
| ---------------------------- | -------------------------------------------- | ------------------------------------------------------------------ |
| **DevTools**                 | Tarayıcıdaki Chrome DevTools                 | Ayrı **React Native DevTools** uygulaması (`j`)                    |
| **Hata ekranı**              | Framework overlay'i                          | **LogBox** (sarı / kırmızı)                                        |
| **Canlı FPS**                | DevTools rendering paneli                    | **Performance Monitor** (JS FPS + UI FPS)                          |
| **Element inceleme**         | Elements paneli                              | **Element Inspector** (cihazda dokun)                              |
| **Error boundary**           | `error.tsx` / `react-error-boundary`         | Rotadan `export function ErrorBoundary`                            |
| **Performans ölçütleri**     | Lighthouse, Core Web Vitals                  | FPS, açılış süresi, bellek                                         |
| **Yavaş cihaz testi**        | CPU throttling simülasyonu                   | **Gerçek düşük segment Android**                                   |
| **Dev vs prod farkı**        | Var                                          | **Çok büyük** → kararlar release build'de                          |
| **Test preset'i**            | `jsdom` / Vitest                             | `jest-expo`                                                        |
| **Component test kütüphanesi** | React Testing Library                      | **React Native Testing Library** (v14: `await render`)             |
| **Etkileşim / eşleştirici**  | `click`, `toBeInTheDocument`                 | `press`, `toBeOnTheScreen`                                         |
| **Roller**                   | HTML elementlerinden                         | `accessibilityRole` / `role`'den                                   |
| **Mock'lanacaklar**          | `window`, tarayıcı API'leri                  | **Native modüller** (`expo-*`), AsyncStorage                       |
| **E2E**                      | Playwright, Cypress                          | **Maestro**, Detox (gerçek build + simülatör / cihaz)              |

### Aynı testin iki hali

```tsx
// React (Web) — React Testing Library
render(<Counter />);
await user.click(screen.getByRole("button", { name: "Artır" }));
expect(screen.getByText("Sayı: 1")).toBeInTheDocument();

// React Native — RNTL v14
await render(<Counter />);
await user.press(screen.getByRole("button", { name: "Artır" }));
expect(screen.getByText("Sayı: 1")).toBeOnTheScreen();
```

---

## Özet

**Debugging**
- `console` + **LogBox**; asıl araç **React Native DevTools** (`j`): Console, Sources (breakpoint), Network, Performance, Memory, Components, Profiler.
- Geliştirici menüsü: Element Inspector, **Performance Monitor** (JS / UI FPS).
- `npx tsc --noEmit`, `npx expo lint`, `npx expo-doctor`, `npx expo install --fix`, `--clear`.
- Rotalarda `ErrorBoundary`; production'da **Sentry** + source map.

**Performans**
- **Önce ölç**, **release build** ve **düşük segment Android**'de test et.
- Sık sorunlar: gereksiz render, uzun liste, büyük resim, JS thread'inde animasyon, ağır hesaplama, yavaş açılış, cleanup eksikliği.
- `performance.mark` / `measure` ile kendi ölçümlerini ekle.

**Test**
- Piramit: statik → birim (Jest) → component (RNTL) → E2E (Maestro).
- `jest-expo` preset; testler `app/` dışında.
- Saf fonksiyonlar ve Zustand store'ları React olmadan test edilir.
- RNTL: kullanıcı gibi test et; `getByRole` öncelikli; **v14'te `await render` / `await fireEvent` / `userEvent`**.
- Native modüller, API ve zaman mock'lanır; TanStack Query için retry kapalı temiz `QueryClient`.
- Expo Router için `renderRouter` + `testRouter` (SDK 58'de `await`).
- E2E yalnızca kritik akışlar için; **GitHub Actions** ile hepsi her push'ta.

---

**Önceki konu:** [15 - Animasyonlar](./15-animasyonlar.md) | **Sonraki konu:** [17 - Build Alma ve Mağazaya Yayınlama](./17-build-yayinlama.md)
