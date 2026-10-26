# 06 - Stil Verme: StyleSheet ve Flexbox

> React Native'de **CSS yoktur**, ancak CSS'e çok benzeyen JS tabanlı bir stil sistemi vardır. Yerleşimin tamamı **Flexbox** ile yapılır.
> Kısa formül: **"Her şey bir flex kutusu, yön dikey, seçici yok, birim yok."**

## İçindekiler

- [6.1 Stil Sisteminin Temeli](#61-stil-sisteminin-temeli)
- [6.2 StyleSheet.create](#62-stylesheetcreate)
- [6.3 Stilleri Birleştirme ve Koşullu Stil](#63-stilleri-birleştirme-ve-koşullu-stil)
- [6.4 Box Model](#64-box-model)
- [6.5 Flexbox Temelleri](#65-flexbox-temelleri-)
- [6.6 flex: Alanı Paylaştırmak](#66-flex-alanı-paylaştırmak-)
- [6.7 gap](#67-gap)
- [6.8 Web Flexbox'tan Farklı Varsayılanlar](#68-️-web-flexboxtan-farklı-varsayılanlar)
- [6.9 Konumlandırma: position ve zIndex](#69-konumlandırma-position-ve-zindex)
- [6.10 Renkler](#610-renkler)
- [6.11 Gölge](#611-gölge)
- [6.12 Metin Stilleri ve Özel Font](#612-metin-stilleri-ve-özel-font)
- [6.13 Responsive Tasarım](#613-responsive-tasarım)
- [6.14 Dark Mode](#614-dark-mode)
- [6.15 Tema Dosyası](#615-tema-dosyası)
- [6.16 Alternatif Stil Kütüphaneleri](#616-alternatif-stil-kütüphaneleri)
- [6.17 Örnek: Ürün Kartı Listesi](#617-örnek-ürün-kartı-listesi)
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

## 6.1 Stil Sisteminin Temeli

Stiller **JavaScript objeleridir**:

```tsx
<View style={{ backgroundColor: "white", padding: 16, borderRadius: 8 }} />
```

### Kurallar

- Özellik adları **camelCase**: `background-color` → `backgroundColor`
- Sayılar **birimsizdir**: `padding: 16`
- String değerler tırnakla: `color: "red"`, `width: "50%"`
- **Seçici yok**: `.card > p`, `:hover`, `:nth-child` kullanılamaz
- **Cascade yok**: stil yalnızca verildiği elemanı etkiler (Text → Text hariç)

### Birimsiz sayılar

`16` = 16 **dp** (density-independent pixel; iOS'ta "point").
Ekranın piksel yoğunluğundan bağımsız mantıksal birimdir; her cihazda **görsel olarak aynı büyüklükte** görünür.

> 🌐 **React'te:** Web'de stil genelde `.css` dosyasında yazılıp `className` ile bağlanır. Inline stil yazımı (`style={{ ... }}`) web'de de aynıdır; web'de `16` → `16px`, RN'de → `16dp`. `em`, `rem`, `vh`, `vw` RN'de **yoktur**.

---

## 6.2 StyleSheet.create

```tsx
import { View, Text, StyleSheet } from "react-native";

export default function Card() {
  return (
    <View style={styles.card}>
      <Text style={styles.title}>Başlık</Text>
    </View>
  );
}

const styles = StyleSheet.create({
  card: {
    backgroundColor: "white",
    padding: 16,
    borderRadius: 12,
  },
  title: {
    fontSize: 18,
    fontWeight: "bold",
  },
});
```

### Neden `StyleSheet.create`?

- **Okunabilirlik:** JSX sade kalır, stiller tek yerde toplanır.
- **Tip güvenliği:** Yanlış özellik/değer TypeScript tarafından yakalanır.
- **Tekrar kullanılabilirlik:** Aynı stil birçok yerde kullanılır.

### Inline stil ne zaman?

Değer **dinamik** olduğunda (state/props'a bağlı):

```tsx
<View style={[styles.bar, { width: `${progress}%` }]} />
```

> 🌐 **React'te:** Karşılığı CSS dosyası / CSS Modules'tür (`styles.card` yazımı CSS Modules'e çok benzer). Fark: stiller aynı `.tsx` dosyasında JS objesi olarak durur.

---

## 6.3 Stilleri Birleştirme ve Koşullu Stil

`style` prop'u **dizi** kabul eder:
- Sağdaki, soldakini ezer.
- `false`, `null`, `undefined` yok sayılır.

```tsx
<View
  style={[
    styles.button,                          // temel
    variant === "danger" && styles.danger,  // koşullu
    disabled && styles.disabled,            // koşullu
    { marginTop: 8 },                       // inline ek
  ]}
/>
```

### Dışarıdan stil alan component

```tsx
import type { ReactNode } from "react";
import type { StyleProp, ViewStyle } from "react-native";

type CardProps = {
  children: ReactNode;
  style?: StyleProp<ViewStyle>;
};

function Card({ children, style }: CardProps) {
  return <View style={[styles.card, style]}>{children}</View>;
}

// Varsayılan stil korunur, üzerine eklenir
<Card style={{ marginBottom: 24 }}>...</Card>
```

| Tip          | Kullanıldığı yer |
| ------------ | ---------------- |
| `ViewStyle`  | View             |
| `TextStyle`  | Text             |
| `ImageStyle` | Image            |

> 🌐 **React'te:** `className={clsx("button", isDanger && "danger")}`. Mantık aynı; class isimleri yerine stil objeleri birleştirilir.

---

## 6.4 Box Model

```tsx
box: {
  // Boyut
  width: 200,            // sabit
  height: "50%",         // üst elemana göre yüzde
  minHeight: 100,
  maxWidth: 400,
  aspectRatio: 16 / 9,   // genişliğe göre yüksekliği hesaplar

  // Margin
  margin: 16,
  marginHorizontal: 16,  // sol + sağ
  marginVertical: 8,     // üst + alt
  marginTop: 4,

  // Padding
  padding: 12,
  paddingHorizontal: 20,
  paddingVertical: 10,

  // Border
  borderWidth: 1,
  borderColor: "#ddd",
  borderRadius: 12,
  borderTopLeftRadius: 0,
  borderBottomWidth: StyleSheet.hairlineWidth, // cihazdaki en ince çizgi
}
```

- **Shorthand yok:** `padding: "10px 20px"` ❌ → `paddingVertical` / `paddingHorizontal` ✅
- **`border: "1px solid red"` yok:** `borderWidth`, `borderColor`, `borderStyle` ayrı yazılır.
- **Box-sizing:** width/height'a padding ve border **dahildir** (web'deki `border-box` gibi).

> 🌐 **React'te:** Kavramlar aynı. Farklar: shorthand yok, `marginHorizontal` / `paddingVertical` gibi RN'e özgü kolaylıklar var, varsayılan `border-box`.

---

## 6.5 Flexbox Temelleri ⭐

RN'de yerleşim **yalnızca Flexbox** ile yapılır (Grid, float yok). Her `View` zaten bir flex container'dır.

### İki eksen

```
flexDirection: "column" (varsayılan)       flexDirection: "row"

   ANA EKSEN ↓                              ANA EKSEN →
  ┌─────────┐                              ┌────┬────┬────┐
  │    A    │                              │ A  │ B  │ C  │
  ├─────────┤                              └────┴────┴────┘
  │    B    │                                ÇAPRAZ EKSEN ↓
  ├─────────┤
  │    C    │
  └─────────┘
  ÇAPRAZ EKSEN →
```

| Özellik          | Eksen             | Görevi                   |
| ---------------- | ----------------- | ------------------------ |
| `justifyContent` | **Ana** eksen     | Elemanları dağıtır       |
| `alignItems`     | **Çapraz** eksen  | Elemanları hizalar       |

> **İpucu:** Önce `flexDirection`'a bak, ana ekseni bul.

### flexDirection

```tsx
flexDirection: "column"          // ↓ (varsayılan)
flexDirection: "row"             // →
flexDirection: "column-reverse"  // ↑
flexDirection: "row-reverse"     // ←
```

### justifyContent (ana eksen)

```
flex-start    [A B C . . . . .]       (varsayılan)
center        [. . . A B C . . .]
flex-end      [. . . . . A B C]
space-between [A . . . B . . . C]
space-around  [. A . . B . . C .]
space-evenly  [. . A . . B . . C . .]
```

### alignItems (çapraz eksen)

```tsx
alignItems: "stretch"     // çapraz eksende genişler (varsayılan)
alignItems: "flex-start"
alignItems: "center"
alignItems: "flex-end"
alignItems: "baseline"    // metin taban çizgisine göre
```

> ⚠️ `stretch` varsayılan olduğundan `column` yönünde çocuklar **tam genişlik** kaplar. `alignItems: "center"` yapılırsa çocuklar içerikleri kadar daralır.

### alignSelf

Tek bir çocuğun ebeveynin `alignItems` kuralını ezmesi:

```tsx
<View style={{ alignItems: "flex-start" }}>
  <Text>Solda</Text>
  <Text style={{ alignSelf: "flex-end" }}>Ben sağdayım</Text>
</View>
```

### Ekranın tam ortası

```tsx
container: {
  flex: 1,
  justifyContent: "center",
  alignItems: "center",
}
```

---

## 6.6 `flex`: Alanı Paylaştırmak ⭐

`flex`, elemanın **kalan boş alanın ne kadarını** alacağını belirler.

### Header / içerik / footer düzeni

```tsx
<View style={{ flex: 1 }}>                                  {/* tüm ekran */}
  <View style={{ height: 60, backgroundColor: "navy" }} />  {/* header: sabit 60 */}
  <View style={{ flex: 1, backgroundColor: "white" }} />    {/* içerik: kalan alan */}
  <View style={{ height: 50, backgroundColor: "gray" }} />  {/* footer: sabit 50 */}
</View>
```

### Oranlı paylaşım

```tsx
<View style={{ flex: 1, flexDirection: "row" }}>
  <View style={{ flex: 1 }} />  {/* 1/3 */}
  <View style={{ flex: 2 }} />  {/* 2/3 */}
</View>
```

> ⚠️ **En sık hata:** Ekranın kök View'ine `flex: 1` verilmemesi. Verilmezse View yalnızca içeriği kadar yer kaplar ve `justifyContent: "center"` çalışmıyor gibi görünür.

### flexGrow, flexShrink, flexBasis, flexWrap

```tsx
flexGrow: 1      // boş alan varsa büyü
flexShrink: 1    // alan yetmezse küçül
flexBasis: 100   // büyüme/küçülme öncesi başlangıç boyutu
flexWrap: "wrap" // sığmayan elemanlar alt satıra geçsin
```

---

## 6.7 gap

Çocuklar arasına boşluk koymanın en temiz yolu:

```tsx
container: {
  flexDirection: "row",
  gap: 12,          // hepsi arası
  rowGap: 8,        // satırlar arası (wrap varken)
  columnGap: 16,    // sütunlar arası
}
```

> Her çocuğa `marginRight` vermek yerine `gap` kullanılmalı; son elemandan sonra fazladan boşluk kalmaz.

---

## 6.8 ⚠️ Web Flexbox'tan Farklı Varsayılanlar

| Özellik         | Web (CSS)                                | React Native                |
| --------------- | ---------------------------------------- | --------------------------- |
| `display`       | `block` (div)                            | **`flex`** (her View)       |
| `flexDirection` | `row`                                    | **`column`**                |
| `alignContent`  | `normal` (≈ stretch)                     | **`flex-start`**            |
| `flexShrink`    | `1`                                      | **`0`**                     |
| `flex`          | Çok değerli (`flex: 1` = `1 1 0%`)       | **Tek sayı**                |
| `position`      | `static`                                 | **`relative`**              |
| `box-sizing`    | `content-box`                            | **`border-box`** gibi       |

### Pratik sonuçları

- Web'den kopyalanan yatay düzen RN'de **alt alta** dizilir → `flexDirection: "row"` eklenmeli.
- `flexShrink: 0` olduğundan uzun metin yan yana düzende **taşabilir** → metne `flex: 1` veya `flexShrink: 1` verilmeli.
- `display: "flex"` yazmaya gerek yoktur. `display` pratikte yalnızca `"none"` (gizleme) için kullanılır.

### Klasik taşma sorunu ve çözümü

```tsx
<View style={{ flexDirection: "row", alignItems: "center", gap: 8 }}>
  <Image source={...} style={{ width: 40, height: 40 }} />
  <Text style={{ flex: 1 }} numberOfLines={1}>
    Çok uzun bir başlık ekrandan taşmasın diye flex: 1 verildi
  </Text>
  <Text>›</Text>
</View>
```

---

## 6.9 Konumlandırma: position ve zIndex

Her eleman varsayılan olarak `position: "relative"`'tir; `absolute` bir çocuk en yakın ebeveynine göre konumlanır (web'deki gibi ekstra `relative` yazmaya gerek yoktur).

```tsx
<View style={{ width: 60, height: 60 }}>
  <Image source={...} style={{ width: 60, height: 60, borderRadius: 30 }} />
  {/* Sağ üstte bildirim rozeti */}
  <View
    style={{
      position: "absolute",
      top: -4,
      right: -4,
      backgroundColor: "red",
      borderRadius: 10,
      paddingHorizontal: 6,
      zIndex: 1,
    }}
  >
    <Text style={{ color: "white", fontSize: 12 }}>3</Text>
  </View>
</View>
```

### Kısayollar

```tsx
StyleSheet.absoluteFill  // { position: "absolute", top: 0, left: 0, right: 0, bottom: 0 }
inset: 0                 // aynı etki, kısa yazım
```

> ⚠️ `position: "fixed"` ve `"sticky"` **yoktur**. Sabit alt buton için buton ScrollView'in **dışına**, flex düzeniyle konur.

---

## 6.10 Renkler

```tsx
color: "red"                  // isim
color: "#2563eb"              // hex
color: "#2563eb80"            // hex + şeffaflık (80 ≈ %50)
color: "rgb(37, 99, 235)"
color: "rgba(0, 0, 0, 0.5)"
color: "hsl(220, 83%, 53%)"
backgroundColor: "transparent"
opacity: 0.5                  // eleman + tüm içeriğinin şeffaflığı
```

> 🌐 **React'te:** Renk formatları aynı.

---

## 6.11 Gölge

### Modern yöntem: `boxShadow` (Yeni Mimari)

iOS ve Android'de aynı çalışır:

```tsx
card: {
  backgroundColor: "white",
  borderRadius: 12,
  boxShadow: "0 4px 12px rgba(0, 0, 0, 0.1)",
}
```

### Eski yöntem (eski kodlarda görülür, hâlâ çalışır)

```tsx
card: {
  // iOS
  shadowColor: "#000",
  shadowOffset: { width: 0, height: 4 },
  shadowOpacity: 0.1,
  shadowRadius: 12,
  // Android
  elevation: 4,
}
```

> ⚠️ Gölgenin görünmesi için elemanın bir **`backgroundColor`**'u olmalıdır.

> 🌐 **React'te:** `box-shadow` ile aynı yazım. Eski RN kodlarındaki platform ayrımı web'de yoktu.

---

## 6.12 Metin Stilleri ve Özel Font

```tsx
text: {
  fontSize: 16,
  fontWeight: "600",               // string! "normal" | "bold" | "100"..."900"
  fontStyle: "italic",
  fontFamily: "Inter-Regular",
  color: "#111",
  lineHeight: 24,                  // ⚠️ mutlak değer, çarpan değil
  letterSpacing: 0.5,
  textAlign: "center",             // left | center | right | justify
  textTransform: "uppercase",
  textDecorationLine: "underline", // none | underline | line-through
}
```

### ⚠️ Dikkat

- `fontWeight` **string**'tir: `"700"` ✅, `700` ❌
- `lineHeight: 1.5` → satır yüksekliği **1.5 dp** olur, metin üst üste biner. Mutlak değer verilmeli (`fontSize: 16` → `lineHeight: 24`).
- Metin stilleri yalnızca `<Text>`'e uygulanır, `<View>`'e değil.

### Özel font (Expo)

```bash
npx expo install expo-font @expo-google-fonts/inter
```

```tsx
import { useFonts, Inter_400Regular, Inter_700Bold } from "@expo-google-fonts/inter";

const [loaded] = useFonts({ Inter_400Regular, Inter_700Bold });
if (!loaded) return null;

<Text style={{ fontFamily: "Inter_700Bold" }}>Merhaba</Text>
```

> Bu kod genelde ana `_layout.tsx` dosyasında bir kez yazılır.

> 🌐 **React'te:** Web'de `lineHeight: 1.5` çarpan olarak çalışır, RN'de çalışmaz. Web'de font `@font-face` veya Google Fonts linkiyle yüklenir. Web'de `fontWeight: 700` sayı da olabilir.

---

## 6.13 Responsive Tasarım

RN'de **media query yoktur**. Ekran boyutuna göre davranmak için `useWindowDimensions` kullanılır:

```tsx
import { useWindowDimensions } from "react-native";

function ProductGrid() {
  const { width } = useWindowDimensions();
  const isTablet = width >= 768;
  const columns = isTablet ? 3 : 2;

  return (
    <View style={{ flexDirection: "row", flexWrap: "wrap", gap: 12, padding: 12 }}>
      {products.map(p => (
        <View key={p.id} style={{ width: (width - 12 * (columns + 1)) / columns }}>
          {/* ... */}
        </View>
      ))}
    </View>
  );
}
```

- `useWindowDimensions`, ekran döndüğünde veya pencere boyutu değiştiğinde (tablet, katlanabilir) **otomatik güncellenir**.
- Çoğu ihtiyaç yüzdeler (`width: "48%"`) ve `flex` ile de karşılanır.

> 🌐 **React'te:** `@media (min-width: 768px) { ... }`. RN'de aynı mantık JS içinde `if` ile kurulur.

---

## 6.14 Dark Mode

```tsx
import { useColorScheme } from "react-native";

function Screen() {
  const isDark = useColorScheme() === "dark"; // "light" | "dark"

  return (
    <View style={{ flex: 1, backgroundColor: isDark ? "#000" : "#fff" }}>
      <Text style={{ color: isDark ? "#fff" : "#000" }}>Merhaba</Text>
    </View>
  );
}
```

> Expo'da `app.json` içinde `"userInterfaceStyle": "automatic"` olmalıdır (şablonda genelde varsayılan).

> 🌐 **React'te:** CSS'te `@media (prefers-color-scheme: dark)`. RN'de JS ile.

---

## 6.15 Tema Dosyası

Renk, boşluk ve font boyutları tek yerde toplanır:

```tsx
// constants/theme.ts
export const colors = {
  light: { background: "#ffffff", text: "#111111", primary: "#2563eb", muted: "#6b7280", card: "#f3f4f6" },
  dark:  { background: "#0b0b0c", text: "#f5f5f5", primary: "#60a5fa", muted: "#9ca3af", card: "#1c1c1e" },
};

export const spacing = { xs: 4, sm: 8, md: 16, lg: 24, xl: 32 };
export const radius = { sm: 6, md: 12, lg: 20 };
export const fontSize = { sm: 13, md: 16, lg: 20, xl: 28 };
```

```tsx
// hooks/useTheme.ts
import { useColorScheme } from "react-native";
import { colors } from "@/constants/theme";

export function useTheme() {
  const scheme = useColorScheme() ?? "light";
  return colors[scheme];
}
```

```tsx
// Kullanım
const theme = useTheme();
<View style={{ backgroundColor: theme.background, padding: spacing.md }} />
```

**Faydası:** Tasarım değiştiğinde tek dosya düzenlenir; dark mode otomatik gelir.

> 🌐 **React'te:** Karşılığı CSS değişkenleri (`--color-primary`) veya Tailwind config'idir.

---

## 6.16 Alternatif Stil Kütüphaneleri

| Kütüphane             | Yaklaşım                                                     |
| --------------------- | ------------------------------------------------------------ |
| **NativeWind**        | Tailwind CSS'i RN'de kullanır: `className="flex-1 p-4"`      |
| **Unistyles**         | StyleSheet benzeri API + tema, breakpoint, yüksek performans |
| **Tamagui**           | Tasarım sistemi + derleyici optimizasyonu                    |
| **styled-components** | Web'deki gibi CSS-in-JS                                      |

> Öneri: Önce `StyleSheet` iyice öğrenilmeli; kütüphaneler bunun üzerine kuruludur. Web'de Tailwind kullananlar için NativeWind çok tanıdık gelir.

---

## 6.17 Örnek: Ürün Kartı Listesi

> Gereken paket: `npx expo install expo-image`

```tsx
import { View, Text, ScrollView, Pressable, StyleSheet, useWindowDimensions, useColorScheme } from "react-native";
import { Image } from "expo-image";
import { SafeAreaView } from "react-native-safe-area-context";

const products = [
  { id: "1", name: "Kablosuz Kulaklık", price: 1299, image: "https://picsum.photos/id/1/400", discount: 20 },
  { id: "2", name: "Akıllı Saat", price: 2499, image: "https://picsum.photos/id/2/400", discount: 0 },
  { id: "3", name: "Bluetooth Hoparlör ve uzun bir ürün adı", price: 899, image: "https://picsum.photos/id/3/400", discount: 10 },
  { id: "4", name: "Powerbank", price: 599, image: "https://picsum.photos/id/4/400", discount: 0 },
];

export default function Shop() {
  const { width } = useWindowDimensions();
  const isDark = useColorScheme() === "dark";
  const columns = width >= 768 ? 3 : 2;
  const gap = 12;
  const cardWidth = (width - gap * (columns + 1)) / columns;

  return (
    <SafeAreaView style={[styles.screen, isDark && styles.screenDark]}>
      {/* Header */}
      <View style={styles.header}>
        <Text style={[styles.title, isDark && styles.textDark]}>Mağaza</Text>
        <View>
          <Text style={styles.cartIcon}>🛒</Text>
          <View style={styles.badge}>
            <Text style={styles.badgeText}>2</Text>
          </View>
        </View>
      </View>

      {/* Izgara */}
      <ScrollView contentContainerStyle={[styles.grid, { gap, padding: gap }]}>
        {products.map(p => (
          <Pressable
            key={p.id}
            style={({ pressed }) => [
              styles.card,
              isDark && styles.cardDark,
              { width: cardWidth },
              pressed && { opacity: 0.8 },
            ]}
          >
            <View>
              <Image source={p.image} style={styles.image} contentFit="cover" />
              {p.discount > 0 && (
                <View style={styles.discount}>
                  <Text style={styles.discountText}>%{p.discount}</Text>
                </View>
              )}
            </View>
            <View style={styles.cardBody}>
              <Text style={[styles.name, isDark && styles.textDark]} numberOfLines={2}>
                {p.name}
              </Text>
              <Text style={styles.price}>{p.price.toLocaleString("tr-TR")} ₺</Text>
            </View>
          </Pressable>
        ))}
      </ScrollView>

      {/* Sabit alt buton */}
      <View style={styles.footer}>
        <Pressable style={styles.checkout}>
          <Text style={styles.checkoutText}>Sepete Git</Text>
        </Pressable>
      </View>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, backgroundColor: "#f3f4f6" },
  screenDark: { backgroundColor: "#0b0b0c" },
  textDark: { color: "#f5f5f5" },

  header: {
    flexDirection: "row",
    justifyContent: "space-between",
    alignItems: "center",
    paddingHorizontal: 16,
    paddingVertical: 12,
  },
  title: { fontSize: 28, fontWeight: "700", color: "#111" },
  cartIcon: { fontSize: 26 },
  badge: {
    position: "absolute",
    top: -6,
    right: -8,
    backgroundColor: "#ef4444",
    borderRadius: 10,
    minWidth: 20,
    paddingHorizontal: 5,
    alignItems: "center",
  },
  badgeText: { color: "white", fontSize: 12, fontWeight: "700" },

  grid: { flexDirection: "row", flexWrap: "wrap" },
  card: {
    backgroundColor: "white",
    borderRadius: 12,
    overflow: "hidden",
    boxShadow: "0 2px 8px rgba(0,0,0,0.08)",
  },
  cardDark: { backgroundColor: "#1c1c1e" },
  image: { width: "100%", aspectRatio: 1 },
  discount: {
    position: "absolute",
    top: 8,
    left: 8,
    backgroundColor: "#16a34a",
    borderRadius: 6,
    paddingHorizontal: 6,
    paddingVertical: 2,
  },
  discountText: { color: "white", fontWeight: "700", fontSize: 12 },
  cardBody: { padding: 10, gap: 4 },
  name: { fontSize: 14, color: "#111", lineHeight: 20 },
  price: { fontSize: 16, fontWeight: "700", color: "#2563eb" },

  footer: { padding: 16, borderTopWidth: StyleSheet.hairlineWidth, borderTopColor: "#d1d5db" },
  checkout: { backgroundColor: "#2563eb", padding: 16, borderRadius: 12, alignItems: "center" },
  checkoutText: { color: "white", fontSize: 16, fontWeight: "600" },
});
```

### Örnekte kullanılan teknikler

| Teknik                                   | Nerede            |
| ---------------------------------------- | ----------------- |
| `row` + `space-between`                  | Header            |
| `position: "absolute"`                   | Sepet rozeti, indirim etiketi |
| `flexWrap` + `gap` + `useWindowDimensions` | Responsive ızgara |
| `aspectRatio` + `overflow: "hidden"`     | Kart resmi        |
| `boxShadow`                              | Kart gölgesi      |
| Koşullu stil dizisi                      | Dark mode, pressed |
| ScrollView dışında flex                  | Sabit alt buton   |

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Ortak olanlar

- Flexbox kavramları ve özellik isimleri (`justifyContent`, `alignItems`, `flexWrap`, `gap`...)
- Box model (margin, padding, border, borderRadius)
- Renk formatları, `opacity`, `boxShadow` yazımı
- `position: absolute` + `top/left/right/bottom` + `zIndex` mantığı
- Inline stil yazımı (`style={{ ... }}`)
- Tema / tasarım sabitleri kurma fikri

### ⚖️ Farklı olanlar

| Konu                       | React (Web)                                     | React Native                                  |
| -------------------------- | ----------------------------------------------- | --------------------------------------------- |
| **Stil nerede**            | CSS dosyası, `className`                        | JS objesi, `style`, `StyleSheet.create`       |
| **Seçiciler, cascade**     | Var                                             | **Yok**                                       |
| **Kalıtım**                | Tüm ağaçta                                      | Yalnızca Text → Text                          |
| **Birimler**               | px, em, rem, vh, vw, %                          | Birimsiz dp ve %                              |
| **Shorthand**              | `padding: "10px 20px"`, `border: "1px solid"`   | Yok; `paddingVertical`, `borderWidth` vb.     |
| **Yerleşim**               | Flexbox, Grid, block, float                     | **Yalnızca Flexbox**                          |
| **flexDirection varsayılanı** | `row`                                        | **`column`**                                  |
| **flexShrink varsayılanı** | `1`                                             | **`0`**                                       |
| **`flex`**                 | Çok değerli                                     | Tek sayı                                      |
| **position**               | static, relative, absolute, fixed, sticky       | relative (varsayılan), absolute               |
| **:hover / :active**       | CSS ile                                         | Hover yok, `pressed` ile                      |
| **lineHeight**             | `1.5` çarpan çalışır                            | Mutlak değer şart                             |
| **fontWeight**             | Sayı veya string                                | Yalnızca string                               |
| **Responsive**             | Media query                                     | `useWindowDimensions` + JS                    |
| **Dark mode**              | `prefers-color-scheme`                          | `useColorScheme`                              |
| **Tailwind**               | Tailwind CSS                                    | NativeWind                                    |

### Aynı kartın iki hali

```tsx
// React (Web) — CSS dosyası
.card {
  display: flex;
  flex-direction: column;
  padding: 16px;
  border-radius: 12px;
  box-shadow: 0 2px 8px rgba(0,0,0,0.08);
}
.card:hover { opacity: 0.8; }

<div className="card">...</div>

// React Native
const styles = StyleSheet.create({
  card: {
    padding: 16,
    borderRadius: 12,
    boxShadow: "0 2px 8px rgba(0,0,0,0.08)",
    // display: flex ve column zaten varsayılan
  },
});

<Pressable style={({ pressed }) => [styles.card, pressed && { opacity: 0.8 }]}>...</Pressable>
```

---

## Özet

- Stiller **JS objeleridir**: camelCase, birimsiz (dp), seçici ve cascade yok.
- **`StyleSheet.create`** standart yöntemdir; dinamik değerler için inline stil.
- `style` **dizi** alır → birleştirme ve koşullu stil (`cond && styles.x`).
- Yerleşim **yalnızca Flexbox**; varsayılan yön **`column`**, `flexShrink` **0**.
- `justifyContent` → ana eksen, `alignItems` → çapraz eksen.
- `flex: 1` → kalan alanı kapla; ekran kök View'ine verilmeyi unutma.
- Boşluk için **`gap`**; rozet/etiket için **`position: "absolute"`**; `fixed`/`sticky` yok.
- Gölge için modern **`boxShadow`**; görünmesi için `backgroundColor` şart.
- `fontWeight` string, `lineHeight` mutlak değer.
- Responsive → `useWindowDimensions`; dark mode → `useColorScheme`; tutarlılık → **tema dosyası**.

---

**Önceki konu:** [05 - Core Components](./05-core-components.md) | **Sonraki konu:** [07 - State ve Hooks](./07-state-hooks.md)
