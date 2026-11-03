# 10 - Navigasyon (Expo Router)

> Kısa formül: **"Rotaları tanımlama biçimi Next.js ile neredeyse aynı; ekranların yaşam döngüsü ve geçmiş modeli tamamen mobile özgü."**
>
> 📌 **Sürüm notu:** Bu not Expo SDK 58'e göre yazılmıştır. SDK 57 ile farklı olan yerler ayrıca belirtilmiştir.

## İçindekiler

- [10.1 Mobil Navigasyonun Zihinsel Modeli](#101-mobil-navigasyonun-zihinsel-modeli)
- [10.2 Dosya Tabanlı Yönlendirme](#102-dosya-tabanlı-yönlendirme)
- [10.3 Layout'lar](#103-layoutlar)
- [10.4 Link ve useRouter](#104-ekranlar-arası-geçiş-link-ve-userouter-)
- [10.5 Stack ve Başlık Ayarları](#105-stack-ve-başlık-header-ayarları)
- [10.6 Dinamik Rotalar ve Parametreler](#106-dinamik-rotalar-ve-parametreler-)
- [10.7 Sekmeler (Tabs)](#107-sekmeler-tabs)
- [10.8 Gruplar](#108-gruplar-parantezli-klasörler)
- [10.9 Modal ve Sheet Ekranları](#109-modal-ve-sheet-ekranları)
- [10.10 Korumalı Rotalar ve Giriş Akışı](#1010-korumalı-rotalar-ve-giriş-akışı-)
- [10.11 Ekrandan Çıkışı Engellemek](#1011-ekrandan-çıkışı-engellemek)
- [10.12 Ekran Odağı ve Konum](#1012-ekran-odağı-ve-konum)
- [10.13 Deep Linking](#1013-deep-linking-derin-bağlantı)
- [10.14 Bulunamadı Ekranı](#1014-bulunamadı-ekranı)
- [10.15 Örnek: Mini Mağaza Uygulaması](#1015-örnek-mini-mağaza-uygulaması)
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

## 10.1 Mobil Navigasyonun Zihinsel Modeli

Web'de tarayıcının **tek ve doğrusal** bir geçmişi vardır. Mobilde ekranlar **yığınlar (stack)** halinde üst üste biner ve farklı navigasyon türleri iç içe geçer:

```
┌──────────────────────────────────────────┐
│  Tab: Ana Sayfa    │ Tab: Sepet │ Tab: Profil
│  ┌───────────────┐ │
│  │ Ürün Detayı   │ ← en üstteki ekran (görünen)
│  ├───────────────┤ │
│  │ Kategori      │ ← altında, mount'lu bekliyor
│  ├───────────────┤ │
│  │ Ana Sayfa     │ ← en altta
│  └───────────────┘ │
└──────────────────────────────────────────┘
```

| Tür       | Davranış                                                                       |
| --------- | ------------------------------------------------------------------------------ |
| **Stack** | Yeni ekran üste **push**, geri gelince **pop**. iOS'ta soldan kaydırma, Android'de geri tuşu. |
| **Tabs**  | Alt çubukta sekmeler. Her sekme **kendi stack'ini ve state'ini** korur.        |
| **Modal** | Alttan açılan, "akıştan çıkan" ekran.                                          |

> Alttaki ekranlar **unmount olmaz** → "ekran tekrar göründüğünde" için `useFocusEffect` gerekir (Konu 7).

> 🌐 **React'te:** Web'de sayfa değişince eski sayfa genelde unmount olur; tek ve doğrusal bir tarayıcı geçmişi vardır. Sekmelerin kendi geçmişini tutması kavramı yoktur.

---

## 10.2 Dosya Tabanlı Yönlendirme

Rotalar klasörü projeye göre `app/` veya `src/app/` olabilir (yeni şablonlar `src/app/` kullanır).

| Dosya                        | URL / Rota            | Açıklama                                   |
| ---------------------------- | --------------------- | ------------------------------------------ |
| `app/index.tsx`              | `/`                   | Ana ekran                                  |
| `app/about.tsx`              | `/about`              | Statik rota                                |
| `app/settings/index.tsx`     | `/settings`           | Klasör içindeki index                      |
| `app/settings/profile.tsx`   | `/settings/profile`   | İç içe rota                                |
| `app/product/[id].tsx`       | `/product/42`         | **Dinamik** rota                           |
| `app/blog/[...slug].tsx`     | `/blog/a/b/c`         | Catch-all rota                             |
| `app/(tabs)/home.tsx`        | `/home`               | **Grup**: parantezli klasör URL'ye girmez  |
| `app/_layout.tsx`            | —                     | O klasörün **düzeni** (Stack, Tabs...)     |
| `app/+not-found.tsx`         | eşleşmeyen her şey    | 404 ekranı                                 |

### Kurallar

- Her ekran dosyası **default export** bir component olmalıdır.
- Ekran olmayan dosyalar (component, hook) rotalar klasörüne **konmaz**; `components/`, `hooks/` gibi ayrı klasörlerde tutulur.

> 🌐 **React'te (Next.js App Router):** `page.tsx` ↔ `index.tsx`, `layout.tsx` ↔ `_layout.tsx`, `not-found.tsx` ↔ `+not-found.tsx`. `[id]`, `[...slug]`, `(group)` **birebir aynı**. React Router'da rotalar kodla, Expo Router'da dosyalarla tanımlanır.

---

## 10.3 Layout'lar

`_layout.tsx`, o klasördeki ekranların **nasıl gösterileceğini** belirler.

```tsx
// app/_layout.tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return <Stack />;
}
```

Kök layout aynı zamanda **tüm uygulamayı saran** yerdir (font, tema, Context provider, `KeyboardProvider`...):

```tsx
export default function RootLayout() {
  return (
    <AuthProvider>
      <ThemeProvider value={DefaultTheme}>
        <Stack />
      </ThemeProvider>
    </AuthProvider>
  );
}
```

### Navigasyon türleri

| Layout       | Import                      | Kullanım                                  |
| ------------ | --------------------------- | ----------------------------------------- |
| `Stack`      | `expo-router`               | Üst üste ekranlar (en yaygın)             |
| `Tabs`       | `expo-router`               | JavaScript ile çizilen alt sekmeler       |
| `NativeTabs` | `expo-router/native-tabs`   | Platformun gerçek sekme çubuğu            |
| `Drawer`     | `expo-router/drawer`        | Yandan açılan menü                        |
| `Slot`       | `expo-router`               | Yalnızca içerik, navigasyon UI'ı yok      |

### ⚠️ React Navigation import'ları (SDK 56+)

Uygulama kodunda harici `@react-navigation/*` paketlerinden import yapılmaz; Expo Router'ın giriş noktaları kullanılır. API aynıdır, yalnızca import yolu değişir.

| Eski import                              | Yeni import                    |
| ---------------------------------------- | ------------------------------ |
| `@react-navigation/native`               | `expo-router/react-navigation` (`ThemeProvider` vb. doğrudan `expo-router`'dan da alınabilir) |
| `@react-navigation/elements`             | `expo-router/react-navigation` |
| `@react-navigation/bottom-tabs`          | `expo-router/js-tabs`          |
| `@react-navigation/material-top-tabs`    | `expo-router/js-top-tabs`      |
| `@react-navigation/native-stack`         | `Stack` layout'u               |
| `@react-navigation/drawer`               | `Drawer` layout'u              |

> Otomatik dönüştürme: `npx expo-codemod sdk-56-expo-router-react-navigation-replace src`

> 🌐 **React'te:** Next.js `layout.tsx` ile aynı rol (ortak sarmalayıcı + provider'lar). Fark: Expo Router layout'u **navigasyon davranışını** da (stack mi, sekme mi) belirler.

---

## 10.4 Ekranlar Arası Geçiş: Link ve useRouter ⭐

### Link (bildirimsel)

```tsx
import { Link } from "expo-router";

<Link href="/about">Hakkında</Link>

// Dinamik rota
<Link href="/product/42">Ürüne git</Link>
<Link href={{ pathname: "/product/[id]", params: { id: "42" } }}>Ürüne git</Link>

// Kendi bileşeninle
<Link href="/product/42" asChild>
  <Pressable style={styles.card}>
    <Text>Ürün kartı</Text>
  </Pressable>
</Link>

// Mevcut ekranın yerine koy
<Link href="/home" replace>Ana sayfa</Link>
```

> `asChild` → Link kendi `<Text>`'ini çizmez; dokunma davranışını tek çocuğuna aktarır.

### useRouter (programatik)

```tsx
import { useRouter } from "expo-router";

const router = useRouter();

router.push("/product/42");          // üste ekle (geri ile dönülebilir)
router.navigate("/cart");            // varsa o ekrana dön, yoksa ekle
router.replace("/home");             // mevcut ekranın yerine koy (geri ile dönülemez)
router.back();                       // bir geri
router.canGoBack();                  // geri gidilebilir mi?
router.dismiss();                    // modal'ı kapat
router.dismissAll();                 // stack'in başına dön
router.setParams({ sort: "price" }); // mevcut ekranın parametresini güncelle
```

### Ne zaman hangisi?

| Durum                                               | Yöntem     |
| --------------------------------------------------- | ---------- |
| Liste → detay                                       | `push`     |
| Giriş yapıldı → ana sayfa (girişe geri dönülmesin)  | `replace`  |
| Sekmeler arası / var olan ekrana dönüş              | `navigate` |
| "Kaydet" sonrası önceki ekrana dön                  | `back`     |

> 📌 SDK 58: Component içinde `useNavigation().navigate()` veya modül seviyesindeki `router` yerine **`useRouter()`** tercih edilmelidir.

> 🌐 **React'te:** Next.js `<Link href>` ve `useRouter().push/replace/back` ile **neredeyse birebir aynı**. Farklar: mobilde `push` ile yeni ekran fiziksel olarak stack'e biner, önceki mount'lu kalır. `dismiss`, `dismissAll`, `canGoBack` mobile özgüdür.

---

## 10.5 Stack ve Başlık (Header) Ayarları

### 1) Layout'ta

```tsx
// app/_layout.tsx
<Stack
  screenOptions={{                          // tüm ekranlar için
    headerTintColor: "#2563eb",
    headerTitleStyle: { fontWeight: "700" },
  }}
>
  <Stack.Screen name="index" options={{ title: "Ana Sayfa" }} />
  <Stack.Screen name="product/[id]" options={{ title: "Ürün" }} />
  <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
</Stack>
```

### 2) Ekranın içinde (dinamik başlık)

```tsx
// app/product/[id].tsx
import { Stack } from "expo-router";

export default function ProductScreen() {
  const product = useProduct();
  return (
    <>
      <Stack.Screen
        options={{
          title: product?.title ?? "Yükleniyor...",
          headerRight: () => <FavoriteButton id={product?.id} />,
        }}
      />
      {/* ekran içeriği */}
    </>
  );
}
```

### Sık kullanılan seçenekler

| Seçenek                    | Görevi                                  |
| -------------------------- | --------------------------------------- |
| `title`                    | Başlık                                  |
| `headerShown`              | Başlığı göster/gizle                    |
| `headerBackTitle`          | Geri butonu metni (iOS)                 |
| `headerLargeTitle`         | iOS büyük başlık                        |
| `headerRight` / `headerLeft` | Başlıkta buton                        |
| `headerSearchBarOptions`   | Başlıkta arama çubuğu                   |
| `presentation`             | Modal / sheet (10.9)                    |

### ⚠️ iOS 26+ başlık davranışı (Liquid Glass, SDK 58)

- iOS 26+'da başlık varsayılan olarak **şeffaf (Liquid Glass)**; ekran içeriği başlığın **altına** girer. Android değişmedi.

```tsx
// Kaydırılabilir ekran: kök ScrollView / FlatList / SectionList'e ekle
<ScrollView contentInsetAdjustmentBehavior="automatic">...</ScrollView>

// Kaydırılmayan ekran: başlığı opak yap
<Stack.Screen options={{ headerTransparent: false }} />
```

> ⚠️ Header gösterilen ekranlarda içeriği aşağı itmek için `SafeAreaView` **kullanılmaz** (yalnızca durum çubuğu boşluğunu uygular; opak başlıkla çift boşluk oluşur). `SafeAreaView` header'ı gizlenen ekranlarda kullanılır.

> 🌐 **React'te:** Web'de header kendi çizdiğin bir component'tir. Mobilde başlık **navigasyonun parçasıdır**: geri butonu, animasyon, büyük başlık, arama çubuğu hazır gelir.

---

## 10.6 Dinamik Rotalar ve Parametreler ⭐

```tsx
// app/product/[id].tsx
import { useLocalSearchParams } from "expo-router";

export default function ProductScreen() {
  const { id } = useLocalSearchParams<{ id: string }>();
  // /product/42 → id = "42"
  return <Text>Ürün #{id}</Text>;
}
```

### Sorgu parametreleri

```tsx
router.push({ pathname: "/products", params: { category: "phone", sort: "price" } });
// → /products?category=phone&sort=price

const { category, sort = "latest" } = useLocalSearchParams<{ category?: string; sort?: string }>();
```

### Kurallar

- Parametreler **her zaman string**'dir → gerekirse `Number(id)`.
- **Büyük obje gönderilmez**; yalnızca `id` gönderilir, ekran veriyi kendisi çeker. (Deep link ile açıldığında da çalışır.)
- Varsayılan değer destructuring ile verilir. SDK 58'de layout'taki `initialParams` **kaldırıldı**.

| Hook                     | Kapsam                                                                       |
| ------------------------ | ---------------------------------------------------------------------------- |
| `useLocalSearchParams`   | **Bu ekranın** parametreleri (önerilen)                                      |
| `useGlobalSearchParams`  | Aktif URL'nin parametreleri (arka plandaki ekranlar da render olur; nadiren) |

### Tipli rotalar

```json
{ "expo": { "experiments": { "typedRoutes": true } } }
```

`href="/prodcut/42"` gibi yazım hataları TypeScript tarafından yakalanır, rotalar otomatik tamamlanır.

> 🌐 **React'te:** Next.js `params.id` / `useParams()` / `useSearchParams()`; React Router `useParams()`. Kavram ve kurallar aynı.

---

## 10.7 Sekmeler (Tabs)

|                | JavaScript Tabs (`Tabs`)                      | Native Tabs (`NativeTabs`)                                 |
| -------------- | --------------------------------------------- | ---------------------------------------------------------- |
| **Görünüm**    | JS ile çizilir, **çok özelleştirilebilir**    | Platformun gerçek sekme çubuğu (iOS'ta Liquid Glass)       |
| **İkon**       | Herhangi bir component (`@expo/vector-icons`) | SF Symbols (iOS) / Material Symbols (Android) / resim      |
| **Başlık**     | Kendi başlığı var                             | Yok; içine `Stack` konur                                   |
| **Sınırlar**   | Az                                            | Android'de en fazla 5 sekme, FlatList desteği sınırlı      |

### JavaScript Tabs

```
app/
├── _layout.tsx          → kök Stack
└── (tabs)/
    ├── _layout.tsx      → Tabs
    ├── index.tsx        → Ana Sayfa
    ├── search.tsx       → Ara
    └── profile.tsx      → Profil
```

```tsx
// app/_layout.tsx
import { Stack } from "expo-router";

export default function RootLayout() {
  return (
    <Stack>
      <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
    </Stack>
  );
}
```

```tsx
// app/(tabs)/_layout.tsx
import { Tabs } from "expo-router";
import Ionicons from "@expo/vector-icons/Ionicons";

export default function TabLayout() {
  return (
    <Tabs screenOptions={{ tabBarActiveTintColor: "#2563eb" }}>
      <Tabs.Screen
        name="index"
        options={{
          title: "Ana Sayfa",
          tabBarIcon: ({ color, size }) => <Ionicons name="home" size={size} color={color} />,
        }}
      />
      <Tabs.Screen
        name="search"
        options={{
          title: "Ara",
          tabBarIcon: ({ color, size }) => <Ionicons name="search" size={size} color={color} />,
        }}
      />
      <Tabs.Screen
        name="profile"
        options={{
          title: "Profil",
          tabBarBadge: 3,
          tabBarIcon: ({ color, size }) => <Ionicons name="person" size={size} color={color} />,
        }}
      />
    </Tabs>
  );
}
```

> ⚠️ **SDK 58:** Tabs / NativeTabs / Drawer yalnızca layout'ta **tanımlanan** ekranları gösterir. Yeni dosya eklenip `Tabs.Screen` yazılmazsa sekme çubuğunda görünmez.
> Rotanın var olup sekmede **görünmemesi** için: `options={{ href: null }}`

### Native Tabs

```tsx
// app/_layout.tsx
import { NativeTabs } from "expo-router/native-tabs"; // SDK 54–57: "expo-router/unstable-native-tabs"

export default function TabLayout() {
  return (
    <NativeTabs>
      <NativeTabs.Trigger name="index">
        <NativeTabs.Trigger.Label>Ana Sayfa</NativeTabs.Trigger.Label>
        <NativeTabs.Trigger.Icon sf="house.fill" md="home" />
      </NativeTabs.Trigger>
      <NativeTabs.Trigger name="messages">
        <NativeTabs.Trigger.Label>Mesajlar</NativeTabs.Trigger.Label>
        <NativeTabs.Trigger.Icon sf="message.fill" md="chat" />
        <NativeTabs.Trigger.Badge>3</NativeTabs.Trigger.Badge>
      </NativeTabs.Trigger>
    </NativeTabs>
  );
}
```

- `sf` → iOS SF Symbols ikon adı, `md` → Android Material Symbols ikon adı.

### Hangisi?

- Öğrenirken ve tasarımı tam kontrol etmek için → **JavaScript Tabs**
- Platformla birebir aynı his (iOS 26 Liquid Glass dahil) için → **Native Tabs**

### Sekme içinde stack

```
app/(tabs)/
├── _layout.tsx
├── profile.tsx
└── home/
    ├── _layout.tsx      → <Stack />
    ├── index.tsx        → liste
    └── [id].tsx         → detay (sekme çubuğu altta kalır)
```

> Detay ekranı sekme çubuğunun **üstünü kapatsın** isteniyorsa `(tabs)` dışına, kök stack'e konur: `app/product/[id].tsx`.

> 🌐 **React'te:** Web'de sekme çubuğu `<nav>` + linklerdir; geçişte sayfa değişir ve state kaybolur. Mobilde her sekme **ayrı bir dünya**dır: kendi stack'i ve kaydırma konumu korunur; aktif sekmeye tekrar dokununca başa dönülür.

---

## 10.8 Gruplar: `(parantezli klasörler)`

URL'yi **değiştirmeden** ekranları organize eder ve farklı layout'lar uygulanmasını sağlar:

```
app/
├── _layout.tsx
├── (auth)/
│   ├── _layout.tsx      → başlıksız, sade Stack
│   ├── sign-in.tsx      → /sign-in
│   └── sign-up.tsx      → /sign-up
└── (app)/
    ├── _layout.tsx      → Tabs
    ├── index.tsx        → /
    └── settings.tsx     → /settings
```

> 🌐 **React'te:** Next.js route group'larıyla **birebir aynı**.

---

## 10.9 Modal ve Sheet Ekranları

```tsx
// app/_layout.tsx
<Stack>
  <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
  <Stack.Screen name="filters" options={{ presentation: "modal", title: "Filtreler" }} />
  <Stack.Screen
    name="share"
    options={{
      presentation: "formSheet",
      sheetAllowedDetents: [0.4, 0.9], // ekranın %40 ve %90 yüksekliğinde durabilir
      sheetGrabberVisible: true,
      headerShown: false,
    }}
  />
</Stack>
```

```tsx
router.push("/filters"); // aç
router.back();           // kapat (veya router.dismiss())
```

| `presentation`       | Görünüm                                             |
| -------------------- | --------------------------------------------------- |
| `card`               | Normal stack geçişi (varsayılan)                    |
| `modal`              | Alttan açılan kart                                  |
| `fullScreenModal`    | Tam ekran modal                                     |
| `transparentModal`   | Şeffaf arka planlı modal                            |
| `formSheet`          | Belirli yüksekliklerde duran alt sayfa (bottom sheet) |

### `<Modal>` bileşeni (Konu 5) ile farkı

| Rota olarak modal                      | `<Modal>` bileşeni           |
| -------------------------------------- | ---------------------------- |
| URL'si var, deep link ile açılabilir   | URL yok                      |
| Geri hareketi / tuşu otomatik          | `onRequestClose` elle        |
| `router.push` ile açılır               | `visible` state'i ile açılır |

> 🌐 **React'te:** Web'de modal genelde state ile açılan component'tir. Next.js'te intercepting/parallel routes ile URL verilebilir ama karmaşıktır; mobilde tek bir seçenektir.

---

## 10.10 Korumalı Rotalar ve Giriş Akışı ⭐

```tsx
// app/_layout.tsx
import { Stack } from "expo-router";
import { AuthProvider, useAuth } from "@/context/auth";

function RootNavigator() {
  const { isSignedIn } = useAuth();

  return (
    <Stack screenOptions={{ headerShown: false }}>
      <Stack.Protected guard={isSignedIn}>
        <Stack.Screen name="(app)" />
      </Stack.Protected>

      <Stack.Protected guard={!isSignedIn}>
        <Stack.Screen name="sign-in" />
      </Stack.Protected>
    </Stack>
  );
}

export default function RootLayout() {
  return (
    <AuthProvider>
      <RootNavigator />
    </AuthProvider>
  );
}
```

### Nasıl çalışır?

- `guard` false olan ekranlara gidilemez → anchor rotaya (genelde index) veya ilk erişilebilir ekrana yönlendirilir.
- `guard` değişince (giriş / çıkış) yönlendirme **otomatik** olur; `router.replace` gerekmez.
- Koruma true → false olduğunda o ekranın **geçmiş kayıtları silinir** (çıkış yapan kullanıcı geri hareketiyle içeri dönemez).
- **SDK 58+:** Belirli rotaya yönlendirmek için `redirectTo`:

```tsx
<Stack.Protected guard={isSignedIn} redirectTo="/sign-in">
  <Stack.Screen name="account" />
</Stack.Protected>
```

- İç içe koruma mümkündür (ör. `isLoggedIn` içinde `isAdmin`).
- `Tabs.Protected` ve `Drawer` için de aynı yapı vardır.

> ⚠️ Bu **istemci tarafı** bir korumadır; arayüzü düzenler, **güvenlik sağlamaz**. Asıl yetki kontrolü sunucuda yapılmalıdır.

### Tek seferlik yönlendirme: `Redirect`

```tsx
import { Redirect } from "expo-router";

export default function OldRoute() {
  return <Redirect href="/new-route" />;
}
```

> 🌐 **React'te:** Next.js'te genelde **middleware** (sunucu) veya `redirect()`; React Router'da `<Navigate>` veya loader'lar. Mobilde yönlendirme istemci tarafında ve navigatör seviyesinde **bildirimsel** olarak tanımlanır.

---

## 10.11 Ekrandan Çıkışı Engellemek

```tsx
import { usePreventRemove } from "expo-router";

usePreventRemove(hasUnsavedChanges, ({ repeat }) => {
  Alert.alert("Değişiklikler kaybolacak", "Kaydetmeden çıkmak istiyor musun?", [
    { text: "Düzenlemeye devam", style: "cancel" },
    {
      text: "Çık",
      style: "destructive",
      onPress: () => {
        setHasUnsavedChanges(false);
        repeat(); // engellenen geri gitme işlemini uygula
      },
    },
  ]);
});
```

> Tek hook ile **header geri butonu**, **iOS geri kaydırması** ve **Android geri tuşu** birlikte yakalanır (`BackHandler` yalnızca Android geri tuşunu yakalar).

> 🌐 **React'te:** `window.onbeforeunload` ve React Router `useBlocker`.

---

## 10.12 Ekran Odağı ve Konum

```tsx
import { useCallback } from "react";
import { useFocusEffect, useIsFocused, usePathname, useSegments } from "expo-router";

// Ekran her öne geldiğinde
useFocusEffect(
  useCallback(() => {
    refetchCart();
  }, [])
);

// Ekran şu an görünüyor mu?
const isFocused = useIsFocused();

// Konum bilgisi
const pathname = usePathname(); // "/product/42"
const segments = useSegments(); // ["product", "[id]"]
```

> 🌐 **React'te:** `usePathname()` Next.js'te aynı isimle var. `useFocusEffect` / `useIsFocused`'ın web'de karşılığı yoktur.

---

## 10.13 Deep Linking (Derin Bağlantı)

Dosya tabanlı yönlendirme sayesinde **her ekranın otomatik bir URL'si vardır.**

```json
{ "expo": { "scheme": "magazam" } }
```

```
magazam://product/42   → app/product/[id].tsx, id = "42"
magazam://filters      → filtre modal'ı
```

**Kullanım alanları:** bildirime tıklayınca ilgili ekran (Konu 14), e-postadaki "şifreni sıfırla" bağlantısı, QR kodla ürün sayfası.

- `https://...` adresleriyle uygulama açmak (Universal Links / App Links) ek yapılandırma gerektirir.

Geliştirmede test:

```bash
npx uri-scheme open "exp://127.0.0.1:8081/--/product/42" --ios
```

> 🌐 **React'te:** Web'de her sayfanın zaten URL'si vardır. RN'de bunu kendiliğinden sağlamak Expo Router'ın en büyük katkılarından biridir.

---

## 10.14 Bulunamadı Ekranı

```tsx
// app/+not-found.tsx
import { Link, Stack } from "expo-router";
import { View, Text } from "react-native";

export default function NotFound() {
  return (
    <>
      <Stack.Screen options={{ title: "Bulunamadı" }} />
      <View style={{ flex: 1, alignItems: "center", justifyContent: "center", gap: 12 }}>
        <Text style={{ fontSize: 18 }}>Bu sayfa mevcut değil 🤔</Text>
        <Link href="/" style={{ color: "#2563eb" }}>Ana sayfaya dön</Link>
      </View>
    </>
  );
}
```

> Hatalı bir deep link geldiğinde uygulama çökmek yerine bu ekranı gösterir.

---

## 10.15 Örnek: Mini Mağaza Uygulaması

Giriş akışı, sekmeler, liste → detay, dinamik başlık ve modal. (dummyjson API'si)

> Gereken paket: `npx expo install expo-image`

```
app/
├── _layout.tsx              → AuthProvider + korumalı Stack
├── sign-in.tsx              → giriş ekranı
├── filters.tsx              → modal
├── product/
│   └── [id].tsx             → ürün detayı (tam ekran)
└── (tabs)/
    ├── _layout.tsx          → JavaScript Tabs
    ├── index.tsx            → ürün listesi
    └── profile.tsx          → profil + çıkış
context/
└── auth.tsx                 → basit giriş durumu
```

### `context/auth.tsx`

> Context detayları Konu 12'de.

```tsx
import { createContext, use, useState, type ReactNode } from "react";

type AuthContextType = {
  user: string | null;
  signIn: (name: string) => void;
  signOut: () => void;
};

const AuthContext = createContext<AuthContextType | null>(null);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<string | null>(null);
  return (
    <AuthContext value={{ user, signIn: setUser, signOut: () => setUser(null) }}>
      {children}
    </AuthContext>
  );
}

export function useAuth() {
  const ctx = use(AuthContext);
  if (!ctx) throw new Error("useAuth, AuthProvider içinde kullanılmalı");
  return ctx;
}
```

### `app/_layout.tsx`

```tsx
import { Stack } from "expo-router";
import { AuthProvider, useAuth } from "@/context/auth";

function RootNavigator() {
  const { user } = useAuth();
  const isSignedIn = user !== null;

  return (
    <Stack screenOptions={{ headerTintColor: "#2563eb" }}>
      <Stack.Protected guard={isSignedIn}>
        <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
        <Stack.Screen name="product/[id]" options={{ title: "", headerBackTitle: "Geri" }} />
        <Stack.Screen name="filters" options={{ presentation: "modal", title: "Filtreler" }} />
      </Stack.Protected>

      <Stack.Protected guard={!isSignedIn}>
        <Stack.Screen name="sign-in" options={{ headerShown: false }} />
      </Stack.Protected>
    </Stack>
  );
}

export default function RootLayout() {
  return (
    <AuthProvider>
      <RootNavigator />
    </AuthProvider>
  );
}
```

### `app/sign-in.tsx`

```tsx
import { useState } from "react";
import { View, Text, TextInput, Pressable, StyleSheet } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { useAuth } from "@/context/auth";

export default function SignIn() {
  const { signIn } = useAuth();
  const [name, setName] = useState("");

  return (
    <SafeAreaView style={styles.screen}>
      <View style={styles.box}>
        <Text style={styles.title}>Mağazaya hoş geldin 🛍️</Text>
        <TextInput value={name} onChangeText={setName} placeholder="Adın" style={styles.input} />
        <Pressable
          style={[styles.button, !name.trim() && { opacity: 0.5 }]}
          disabled={!name.trim()}
          onPress={() => signIn(name.trim())} // guard değişir → otomatik yönlendirme
        >
          <Text style={styles.buttonText}>Giriş Yap</Text>
        </Pressable>
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, justifyContent: "center", backgroundColor: "#f3f4f6" },
  box: { margin: 24, gap: 12 },
  title: { fontSize: 24, fontWeight: "700", marginBottom: 8 },
  input: { backgroundColor: "white", borderRadius: 10, padding: 14, borderWidth: 1, borderColor: "#e5e7eb" },
  button: { backgroundColor: "#2563eb", padding: 16, borderRadius: 10, alignItems: "center" },
  buttonText: { color: "white", fontWeight: "600" },
});
```

### `app/(tabs)/_layout.tsx`

```tsx
import { Tabs } from "expo-router";
import Ionicons from "@expo/vector-icons/Ionicons";

export default function TabLayout() {
  return (
    <Tabs screenOptions={{ tabBarActiveTintColor: "#2563eb" }}>
      <Tabs.Screen
        name="index"
        options={{
          title: "Ürünler",
          tabBarIcon: ({ color, size }) => <Ionicons name="grid" size={size} color={color} />,
        }}
      />
      <Tabs.Screen
        name="profile"
        options={{
          title: "Profil",
          tabBarIcon: ({ color, size }) => <Ionicons name="person" size={size} color={color} />,
        }}
      />
    </Tabs>
  );
}
```

### `app/(tabs)/index.tsx`

```tsx
import { useEffect, useState } from "react";
import { FlatList, Pressable, Text, View, ActivityIndicator, StyleSheet } from "react-native";
import { Link, useLocalSearchParams, useRouter } from "expo-router";
import { Image } from "expo-image";

type Product = { id: number; title: string; price: number; thumbnail: string; category: string };

export default function ProductList() {
  const router = useRouter();
  const { category } = useLocalSearchParams<{ category?: string }>(); // modal'dan gelen filtre
  const [products, setProducts] = useState<Product[]>([]);
  const [loading, setLoading] = useState(true);

  useEffect(() => {
    const url = category
      ? `https://dummyjson.com/products/category/${category}?select=title,price,thumbnail,category`
      : "https://dummyjson.com/products?limit=30&select=title,price,thumbnail,category";
    setLoading(true);
    fetch(url)
      .then(r => r.json())
      .then(d => setProducts(d.products))
      .finally(() => setLoading(false));
  }, [category]);

  return (
    <>
      <View style={styles.toolbar}>
        <Text style={styles.filterText}>{category ? `Kategori: ${category}` : "Tüm ürünler"}</Text>
        <Pressable onPress={() => router.push("/filters")}>
          <Text style={styles.link}>Filtrele</Text>
        </Pressable>
      </View>

      {loading ? (
        <ActivityIndicator style={{ marginTop: 40 }} />
      ) : (
        <FlatList
          data={products}
          keyExtractor={p => p.id.toString()}
          contentContainerStyle={{ padding: 16, gap: 10 }}
          renderItem={({ item }) => (
            <Link href={{ pathname: "/product/[id]", params: { id: item.id } }} asChild>
              <Pressable style={styles.row}>
                <Image source={item.thumbnail} style={styles.thumb} />
                <Text style={{ flex: 1 }} numberOfLines={1}>{item.title}</Text>
                <Text style={styles.price}>${item.price}</Text>
              </Pressable>
            </Link>
          )}
        />
      )}
    </>
  );
}

const styles = StyleSheet.create({
  toolbar: { flexDirection: "row", justifyContent: "space-between", padding: 16, paddingBottom: 0 },
  filterText: { color: "#6b7280" },
  link: { color: "#2563eb", fontWeight: "600" },
  row: { flexDirection: "row", alignItems: "center", gap: 12, backgroundColor: "white", padding: 10, borderRadius: 12 },
  thumb: { width: 48, height: 48, borderRadius: 8, backgroundColor: "#e5e7eb" },
  price: { fontWeight: "700", color: "#2563eb" },
});
```

### `app/product/[id].tsx`

```tsx
import { useEffect, useState } from "react";
import { ScrollView, Text, ActivityIndicator, StyleSheet } from "react-native";
import { Stack, useLocalSearchParams } from "expo-router";
import { Image } from "expo-image";

type ProductDetail = {
  id: number;
  title: string;
  description: string;
  price: number;
  images: string[];
  rating: number;
};

export default function ProductDetailScreen() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const [product, setProduct] = useState<ProductDetail | null>(null);

  useEffect(() => {
    fetch(`https://dummyjson.com/products/${id}`)
      .then(r => r.json())
      .then(setProduct);
  }, [id]);

  return (
    <>
      {/* Başlığı veriye göre dinamik ayarla */}
      <Stack.Screen options={{ title: product?.title ?? "" }} />

      {!product ? (
        <ActivityIndicator style={{ marginTop: 40 }} />
      ) : (
        <ScrollView contentInsetAdjustmentBehavior="automatic" contentContainerStyle={styles.container}>
          <Image source={product.images[0]} style={styles.image} contentFit="contain" />
          <Text style={styles.title}>{product.title}</Text>
          <Text style={styles.price}>${product.price}  ·  ⭐ {product.rating}</Text>
          <Text style={styles.desc}>{product.description}</Text>
        </ScrollView>
      )}
    </>
  );
}

const styles = StyleSheet.create({
  container: { padding: 16, gap: 12 },
  image: { width: "100%", aspectRatio: 1, backgroundColor: "white", borderRadius: 16 },
  title: { fontSize: 22, fontWeight: "700" },
  price: { fontSize: 18, color: "#2563eb", fontWeight: "600" },
  desc: { fontSize: 16, lineHeight: 24, color: "#374151" },
});
```

### `app/filters.tsx` (modal)

```tsx
import { View, Text, Pressable, StyleSheet } from "react-native";
import { useRouter } from "expo-router";

const CATEGORIES = ["smartphones", "laptops", "beauty", "fragrances", "groceries"];

export default function Filters() {
  const router = useRouter();

  const choose = (category?: string) => {
    // navigate: var olan ekrana gider, yenisini eklemez
    router.navigate({ pathname: "/", params: category ? { category } : {} });
  };

  return (
    <View style={styles.container}>
      <Pressable style={styles.option} onPress={() => choose()}>
        <Text>Tümü</Text>
      </Pressable>
      {CATEGORIES.map(c => (
        <Pressable key={c} style={styles.option} onPress={() => choose(c)}>
          <Text>{c}</Text>
        </Pressable>
      ))}
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16, gap: 8 },
  option: { padding: 16, backgroundColor: "#f3f4f6", borderRadius: 10 },
});
```

### `app/(tabs)/profile.tsx`

```tsx
import { View, Text, Pressable, StyleSheet } from "react-native";
import { useAuth } from "@/context/auth";

export default function Profile() {
  const { user, signOut } = useAuth();

  return (
    <View style={styles.container}>
      <Text style={styles.hello}>Merhaba, {user} 👋</Text>
      <Pressable style={styles.button} onPress={signOut}>
        {/* guard değişir → sign-in'e otomatik gider */}
        <Text style={styles.buttonText}>Çıkış Yap</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, alignItems: "center", justifyContent: "center", gap: 16 },
  hello: { fontSize: 22, fontWeight: "600" },
  button: { backgroundColor: "#ef4444", paddingVertical: 12, paddingHorizontal: 24, borderRadius: 10 },
  buttonText: { color: "white", fontWeight: "600" },
});
```

### Örnekte kullanılan kavramlar

| Kavram                                 | Nerede                                         |
| -------------------------------------- | ---------------------------------------------- |
| Bildirimsel giriş akışı                | `Stack.Protected` + `useAuth` (replace yok!)   |
| Grup + JavaScript Tabs                 | `(tabs)/_layout.tsx`                           |
| Liste → detay, `Link asChild`          | `index.tsx` → `product/[id].tsx`               |
| Dinamik başlık                         | `<Stack.Screen options={{ title }} />`         |
| iOS 26 başlık uyumu                    | `contentInsetAdjustmentBehavior="automatic"`   |
| Modal rota                             | `presentation: "modal"`                        |
| Parametreyle geri veri gönderme        | `router.navigate({ pathname, params })`        |
| Sorgu parametresi + varsayılan         | `useLocalSearchParams<{ category?: string }>()`|

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Ortak olanlar (özellikle Next.js App Router ile)

- Dosya tabanlı yönlendirme: klasör = URL
- `[id]` dinamik rota, `[...slug]` catch-all, `(grup)` klasörleri
- Layout dosyalarıyla ortak sarmalayıcı ve provider'lar
- `<Link href>` ve `useRouter().push / replace / back`
- `usePathname`; parametrelerin string olması; büyük obje taşımama
- Tipli rotalar

### ⚖️ Farklı olanlar

| Konu                       | React (Web) / Next.js                    | React Native / Expo Router                                      |
| -------------------------- | ---------------------------------------- | --------------------------------------------------------------- |
| **Sayfa dosyası**          | `page.tsx`                               | `index.tsx` / `ad.tsx`                                          |
| **Layout**                 | `layout.tsx` (görsel çerçeve)            | `_layout.tsx` (çerçeve + **navigasyon türü**)                   |
| **404**                    | `not-found.tsx`                          | `+not-found.tsx`                                                |
| **Parametre okuma**        | `useParams()`, `useSearchParams()`       | `useLocalSearchParams()`                                        |
| **Geçmiş**                 | Tek, doğrusal tarayıcı geçmişi           | İç içe **stack'ler**, her sekmenin kendi geçmişi                |
| **Önceki sayfa**           | Genelde unmount olur                     | **Mount'lu kalır** → `useFocusEffect`                           |
| **Geri**                   | Tarayıcı geri butonu                     | Header geri butonu, iOS kaydırma, Android geri tuşu             |
| **Header**                 | Kendi component'in                       | Navigasyonun parçası (`Stack.Screen options`)                   |
| **Sekmeler**               | `<nav>` + linkler, state kaybolur        | `Tabs` / `NativeTabs`, her sekme state'ini korur                |
| **Modal**                  | State ile açılan component               | `presentation: "modal"` / `"formSheet"` olan **rota**           |
| **Erişim kontrolü**        | Middleware (sunucu), `redirect()`        | `Stack.Protected guard` (istemci, bildirimsel)                  |
| **Çıkışı engelleme**       | `onbeforeunload`, `useBlocker`           | `usePreventRemove`                                              |
| **URL ile açma**           | Doğal                                    | `scheme` ile deep link (`magazam://product/42`)                 |
| **Ek işlemler**            | —                                        | `dismiss`, `dismissAll`, `canGoBack`, `navigate`                |

### Aynı yapının iki hali

```
Next.js (web)                          Expo Router (mobil)
app/                                   app/
├── layout.tsx                         ├── _layout.tsx          → <Stack>
├── page.tsx                → /        ├── (tabs)/
├── (shop)/                            │   ├── _layout.tsx      → <Tabs>
│   └── products/                      │   └── index.tsx        → /
│       └── [id]/                      ├── product/
│           └── page.tsx    → /products/42  │   └── [id].tsx    → /product/42
├── not-found.tsx                      ├── filters.tsx          → modal
└── middleware.ts           (koruma)   └── +not-found.tsx
```

```tsx
// Next.js
const router = useRouter();
const { id } = useParams<{ id: string }>();
router.push(`/products/${id}`);

// Expo Router
const router = useRouter();
const { id } = useLocalSearchParams<{ id: string }>();
router.push(`/product/${id}`);
```

---

## Özet

- Mobilde ekranlar **stack**'lerde üst üste biner; alttaki ekranlar **mount'lu kalır**; her **sekme** kendi geçmişini korur.
- **Dosya = rota:** `index.tsx`, `[id].tsx`, `[...slug].tsx`, `(grup)/`, `_layout.tsx`, `+not-found.tsx`.
- `_layout.tsx` hem sarmalayıcı hem **navigasyon türü** (`Stack`, `Tabs`, `NativeTabs`, `Drawer`, `Slot`).
- SDK 56+: `@react-navigation/*` yerine **`expo-router`** giriş noktalarından import.
- Geçiş: **`<Link href>`** (bildirimsel) ve **`useRouter()`** (`push`, `navigate`, `replace`, `back`, `dismiss`).
- Başlık: `Stack.Screen options` (layout'ta veya ekran içinde). iOS 26+'da başlık şeffaf → `contentInsetAdjustmentBehavior="automatic"` veya `headerTransparent: false`.
- Parametreler: **`useLocalSearchParams`**, her zaman string, yalnızca `id` gönder; SDK 58'de `initialParams` yok.
- Sekmeler: **JavaScript Tabs** (özelleştirilebilir) / **Native Tabs** (platform görünümü). SDK 58'de sekmeler layout'ta **açıkça tanımlanmalı**; gizlemek için `href: null`.
- Modal: `presentation: "modal"` / `"formSheet"` olan rota.
- Giriş akışı: **`Stack.Protected guard`** — bildirimsel, otomatik yönlendirme (SDK 58+: `redirectTo`). İstemci tarafı korumadır, güvenlik sunucuda.
- Kaydedilmemiş değişiklik: **`usePreventRemove`**.
- Her ekranın URL'si var → **deep link** (`scheme`).

---

**Önceki konu:** [09 - Formlar](./09-formlar.md) | **Sonraki konu:** [11 - API'den Veri Çekme](./11-veri-cekme.md)
