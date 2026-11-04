# 15 - Animasyonlar

> Kısa formül: **"Reanimated 4 sayesinde CSS animasyon bilgin doğrudan React Native'e taşınır. Fark, iki thread'li dünyada çalışmaktır: sürekli değişen değerler state yerine shared value'da, hareketler ise Gesture Handler ile UI thread'inde."**
>
> 📌 **Sürüm notu:** Bu not **Reanimated 4** ve **Gesture Handler 3** ile yazılmıştır. İkisi de Expo şablonlarında hazır gelir ve Expo Go'da çalışır. Eski yazımlar ayrıca belirtilmiştir.

## İçindekiler

- [15.1 İki Thread: Neden Ayrı Bir Konu?](#151-i̇ki-thread-neden-ayrı-bir-konu)
- [15.2 Araç Haritası](#152-araç-haritası)
- [15.3 Reanimated CSS Transitions](#153-reanimated-css-transitions-)
- [15.4 Reanimated CSS Animations](#154-reanimated-css-animations)
- [15.5 Layout Animations](#155-layout-animations-giriş-çıkış-yer-değiştirme-)
- [15.6 Shared Values ve Worklets](#156-shared-values-ve-worklets-kare-kare-kontrol)
- [15.7 Kaydırmaya Bağlı Animasyon](#157-kaydırmaya-bağlı-animasyon-scroll-driven)
- [15.8 Hareketler: Gesture Handler](#158-hareketler-gesture-handler-)
- [15.9 Yerleşik Animated API](#159-yerleşik-animated-api)
- [15.10 Hazır Animasyon ve Çizim Kütüphaneleri](#1510-hazır-animasyon-ve-çizim-kütüphaneleri)
- [15.11 Performans ve Erişilebilirlik](#1511-performans-ve-erişilebilirlik)
- [15.12 Örnek: Canlı Yapılacaklar Listesi](#1512-örnek-canlı-yapılacaklar-listesi)
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

## 15.1 İki Thread: Neden Ayrı Bir Konu?

```
JS thread:  [React render] [API cevabı işle] [state güncelle] [liste filtrele] ...
UI thread:  [kare 1] [kare 2] [kare 3] ... saniyede 60–120 kare
```

- Akıcı animasyon için her kare **~16 ms** (60 FPS) veya **~8 ms** (120 FPS) içinde hazırlanmalı.
- Animasyon kareleri JS thread'inde hesaplanırsa, JS meşgulken kareler gecikir → **takılma**.
- Tüm RN animasyon araçlarının ortak fikri: **animasyonu UI thread'inde çalıştırmak.**

> ⚠️ **Altın kural:** Animasyonun her karesinde **`setState` çağrılmaz.** State değişikliği = render = JS thread.

> 🌐 **React'te:** Aynı sorun: CSS animasyonları ve `transform`/`opacity` compositor thread'inde akıcıdır; her karede JS ile stil değiştirmek takılır.

---

## 15.2 Araç Haritası

| Araç                                     | Ne için?                                                        | Nerede çalışır?                     |
| ---------------------------------------- | --------------------------------------------------------------- | ----------------------------------- |
| **Reanimated – CSS transitions**         | State değişince stilin yumuşak değişmesi                        | UI thread                           |
| **Reanimated – CSS animations**          | Kendi başına dönen / tekrarlayan (spinner, pulse, shimmer)      | UI thread                           |
| **Reanimated – layout animations**       | Giriş / çıkış, liste yeniden düzenlenmesi                       | UI thread                           |
| **Reanimated – shared values + worklets**| Hareket ve kaydırmaya bağlı, kare kare kontrol                  | UI thread                           |
| **Gesture Handler**                      | Sürükleme, kaydırma, sıkıştırma, uzun basma                     | UI thread                           |
| `Animated` (yerleşik)                    | Basit animasyonlar, eski kodlar                                 | `useNativeDriver: true` ile UI thread |
| Lottie, Skia, Rive                       | Tasarımcı animasyonları, özel çizimler                          | —                                   |

### Karar şeması

```
State'e bağlı bir değer yumuşak geçsin mi?            → CSS transition
Sürekli dönen / nabız gibi atan bir şey mi?          → CSS animation
Öğe ekleniyor / siliniyor / yeri değişiyor mu?        → Layout animation
Parmağı veya kaydırmayı takip mi ediyor?              → Shared value + gesture / scroll handler
```

### Kurulum

```bash
npx expo install react-native-reanimated react-native-worklets react-native-gesture-handler
```

- Reanimated 4'te worklet kodu ayrı pakete (`react-native-worklets`) taşındı.
- Expo'nun Babel ayarı gerekli eklentiyi otomatik ekler → Expo'da ek ayar gerekmez.
- Reanimated 4 yalnızca **Yeni Mimari**'yi destekler.

> 🌐 **React'te:** CSS `transition`, `@keyframes`, Framer Motion `layout` / `AnimatePresence`, `drag` / `useMotionValue`.

---

## 15.3 Reanimated CSS Transitions ⭐

```tsx
import { useState } from "react";
import { Pressable, Text } from "react-native";
import Animated from "react-native-reanimated";

export function ExpandingCard() {
  const [expanded, setExpanded] = useState(false);

  return (
    <Pressable onPress={() => setExpanded(e => !e)}>
      <Animated.View
        style={{
          width: expanded ? 300 : 180,
          height: expanded ? 200 : 100,
          backgroundColor: expanded ? "#7c3aed" : "#2563eb",
          borderRadius: expanded ? 24 : 12,

          // Bu değerler değiştiğinde yumuşak geçiş
          transitionProperty: ["width", "height", "backgroundColor", "borderRadius"],
          transitionDuration: 300,
          transitionTimingFunction: "ease-in-out",
        }}
      >
        <Text style={{ color: "white", padding: 16 }}>Dokun</Text>
      </Animated.View>
    </Pressable>
  );
}
```

### Kurallar

- `View` yerine **`Animated.View`** (ayrıca `Animated.Text`, `Animated.Image`, `Animated.ScrollView`, `Animated.FlatList`).
- State değişir → stil değişir → geçiş UI thread'inde çizilir.
- `transitionProperty: "all"` yerine **yalnızca gerekeni** yaz.
- Zamanlama: `"ease"`, `"linear"`, `"ease-in"`, `"ease-out"`, `"ease-in-out"`, `cubicBezier(...)`, `steps(...)`.

**Kullanım:** seçili sekme göstergesi, açılıp kapanan kart, renk değiştiren buton, aktif/pasif durumlar.

> 🌐 **React'te:** Birebir aynı fikir:
> ```css
> .card { transition: width 300ms ease-in-out, background-color 300ms ease-in-out; }
> ```

---

## 15.4 Reanimated CSS Animations

```tsx
import Animated from "react-native-reanimated";

// Nabız gibi atan nokta
export function PulseDot() {
  return (
    <Animated.View
      style={{
        width: 12,
        height: 12,
        borderRadius: 6,
        backgroundColor: "#ef4444",
        animationName: {
          from: { transform: [{ scale: 1 }], opacity: 1 },
          to: { transform: [{ scale: 1.8 }], opacity: 0 },
        },
        animationDuration: "1s",
        animationIterationCount: "infinite",
        animationTimingFunction: "ease-out",
      }}
    />
  );
}

// Yükleniyor iskeleti (shimmer)
export function Skeleton({ width = "100%", height = 16 }: { width?: number | `${number}%`; height?: number }) {
  return (
    <Animated.View
      style={{
        width,
        height,
        borderRadius: 8,
        backgroundColor: "#e5e7eb",
        animationName: {
          "0%": { opacity: 1 },
          "50%": { opacity: 0.4 },
          "100%": { opacity: 1 },
        },
        animationDuration: "1.2s",
        animationIterationCount: "infinite",
      }}
    />
  );
}
```

| Özellik                    | Anlamı                                         |
| -------------------------- | ---------------------------------------------- |
| `animationName`            | Keyframe'ler: `from`/`to` veya yüzdeler        |
| `animationDuration`        | Süre (`"1s"`, `300`)                           |
| `animationIterationCount`  | Tekrar sayısı veya `"infinite"`                |
| `animationDirection`       | `"normal"`, `"reverse"`, `"alternate"`         |
| `animationDelay`           | Başlamadan önce bekleme                        |
| `animationFillMode`        | Bitince son karede kal (`"forwards"`)          |
| `animationPlayState`       | `"running"` / `"paused"`                       |

> 🌐 **React'te:** `@keyframes` + `animation: pulse 1s ease-out infinite;` ile birebir aynı kavramlar; keyframe'ler stil objesinin içinde tanımlanır.

---

## 15.5 Layout Animations: Giriş, Çıkış, Yer Değiştirme ⭐

```tsx
import Animated, { FadeInDown, FadeOut, LinearTransition } from "react-native-reanimated";

function TodoList({ todos }: { todos: Todo[] }) {
  return (
    <View style={{ gap: 8 }}>
      {todos.map((todo, index) => (
        <Animated.View
          key={todo.id}
          entering={FadeInDown.delay(index * 40).springify()} // eklenince aşağıdan gelsin
          exiting={FadeOut.duration(200)}                     // silinince sönsün
          layout={LinearTransition.springify()}               // diğerleri yeni yerine kaysın
          style={styles.row}
        >
          <Text>{todo.title}</Text>
        </Animated.View>
      ))}
    </View>
  );
}
```

| Prop        | Ne zaman?                                | Örnek animasyonlar                                                    |
| ----------- | ---------------------------------------- | --------------------------------------------------------------------- |
| `entering`  | Mount olurken                            | `FadeIn`, `FadeInUp/Down/Left/Right`, `SlideIn...`, `ZoomIn`, `BounceIn` |
| `exiting`   | Unmount olurken (bitene kadar görünür kalır) | `FadeOut`, `SlideOutLeft`, `ZoomOut`                              |
| `layout`    | Konum / boyut değişince                  | `LinearTransition`, `FadingTransition`, `SequencedTransition`         |

- Zincirleme ayarlar: `.duration(300)`, `.delay(100)`, `.springify()`, `.damping(15)`.
- FlatList'te: `Animated.FlatList` + satırda `entering`/`exiting`, ayrıca `itemLayoutAnimation={LinearTransition}`.
- State'ten öğe silmek → otomatik sönerek gider, diğerleri kayarak yer açar; **ek mantık gerekmez**.

> 🌐 **React'te:** Framer Motion `<AnimatePresence>` + `initial`/`exit` + `layout`. Saf CSS ile çıkış animasyonu zordur (eleman DOM'dan hemen kalkar).

---

## 15.6 Shared Values ve Worklets: Kare Kare Kontrol

Parmağı takip eden kart, kaydırmaya göre daralan başlık gibi **her karede** değişen değerler için:

```tsx
import Animated, { useSharedValue, useAnimatedStyle, withSpring, withTiming } from "react-native-reanimated";

function LikeButton() {
  const scale = useSharedValue(1); // UI thread'inde yaşayan değer

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }], // her karede UI thread'inde çalışır
  }));

  return (
    <Pressable
      onPressIn={() => (scale.value = withTiming(0.85, { duration: 100 }))}
      onPressOut={() => (scale.value = withSpring(1, { damping: 8 }))}
    >
      <Animated.View style={[styles.button, animatedStyle]}>
        <Text>❤️</Text>
      </Animated.View>
    </Pressable>
  );
}
```

| Kavram                          | Açıklama                                                                       |
| ------------------------------- | ------------------------------------------------------------------------------ |
| `useSharedValue(x)`             | UI thread ile paylaşılan değer; `.value` ile okunur/yazılır; **render etmez**  |
| `useAnimatedStyle(() => ...)`   | Shared value'lardan stil üretir; **worklet** olarak UI thread'inde çalışır     |
| **Worklet**                     | UI thread'inde çalışabilen küçük JS fonksiyonu (animated style, gesture ve scroll callback'leri otomatik worklet'tir) |

### Animasyon fonksiyonları

```tsx
scale.value = withTiming(1, { duration: 300 });                // süre bazlı
scale.value = withSpring(1, { damping: 12, stiffness: 150 });  // yay fiziği
opacity.value = withDelay(200, withTiming(1));                  // gecikmeli
rotation.value = withRepeat(withTiming(360, { duration: 1000 }), -1); // -1 = sonsuz
x.value = withSequence(                                          // sallanma (hatalı şifre)
  withTiming(-10, { duration: 50 }),
  withTiming(10, { duration: 50 }),
  withTiming(0)
);
```

### interpolate

```tsx
import { interpolate, interpolateColor, Extrapolation } from "react-native-reanimated";

const style = useAnimatedStyle(() => ({
  opacity: interpolate(progress.value, [0, 1], [0.3, 1]),
  transform: [{ translateY: interpolate(progress.value, [0, 1], [50, 0], Extrapolation.CLAMP) }],
  backgroundColor: interpolateColor(progress.value, [0, 1], ["#e5e7eb", "#2563eb"]),
}));
```

> `Extrapolation.CLAMP` → değer aralık dışına çıksa da sonuç sınırlarda kalır.

### UI thread'inden JS'e dönmek

```tsx
import { scheduleOnRN } from "react-native-worklets";

offset.value = withTiming(-400, {}, finished => {
  if (finished) scheduleOnRN(onDismiss, itemId); // JS thread'inde onDismiss(itemId)
});
```

> Eski kodlarda: `runOnJS(onDismiss)(itemId)`.

> 🌐 **React'te:** Framer Motion `useMotionValue` + `useTransform` + `animate()` ile aynı fikir. `interpolate` ≈ `useTransform`, `withSpring` ≈ `type: "spring"`.

---

## 15.7 Kaydırmaya Bağlı Animasyon (Scroll-Driven)

```tsx
import Animated, {
  useSharedValue, useAnimatedScrollHandler, useAnimatedStyle, interpolate, Extrapolation,
} from "react-native-reanimated";

const HEADER_MAX = 220;
const HEADER_MIN = 80;

export function ProfileScreen() {
  const scrollY = useSharedValue(0);

  const onScroll = useAnimatedScrollHandler(e => {
    scrollY.value = e.contentOffset.y; // UI thread'inde, her karede — render yok
  });

  const headerStyle = useAnimatedStyle(() => ({
    height: interpolate(scrollY.value, [0, HEADER_MAX - HEADER_MIN], [HEADER_MAX, HEADER_MIN], Extrapolation.CLAMP),
  }));

  const avatarStyle = useAnimatedStyle(() => ({
    opacity: interpolate(scrollY.value, [0, 100], [1, 0], Extrapolation.CLAMP),
    transform: [{ scale: interpolate(scrollY.value, [-100, 0, 100], [1.3, 1, 0.6], Extrapolation.CLAMP) }],
  }));

  return (
    <View style={{ flex: 1 }}>
      <Animated.View style={[styles.header, headerStyle]}>
        <Animated.Image source={{ uri: AVATAR }} style={[styles.avatar, avatarStyle]} />
      </Animated.View>

      <Animated.ScrollView onScroll={onScroll} scrollEventThrottle={16}>
        {/* içerik */}
      </Animated.ScrollView>
    </View>
  );
}
```

> Aynısı `useState` + `onScroll` ile yapılırsa her karede render olur → takılır.

> 🌐 **React'te:** CSS `animation-timeline: scroll()` veya Framer Motion `useScroll` + `useTransform`.

---

## 15.8 Hareketler: Gesture Handler ⭐

### Kurulum: kökü sar

```tsx
// app/_layout.tsx
import { GestureHandlerRootView } from "react-native-gesture-handler";

export default function RootLayout() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <Stack />
    </GestureHandlerRootView>
  );
}
```

> ⚠️ Bu sarmalayıcı olmadan hareketler çalışmaz (en sık kurulum hatası).

### Sürüklenebilir kart (Gesture Handler 3 – hook API)

```tsx
import { GestureDetector, usePanGesture } from "react-native-gesture-handler";
import Animated, { useSharedValue, useAnimatedStyle, withSpring } from "react-native-reanimated";

export function DraggableCard() {
  const x = useSharedValue(0);
  const y = useSharedValue(0);
  const startX = useSharedValue(0);
  const startY = useSharedValue(0);

  const pan = usePanGesture({
    onBegin: () => {
      startX.value = x.value;
      startY.value = y.value;
    },
    onUpdate: e => {
      x.value = startX.value + e.translationX; // parmağı takip et
      y.value = startY.value + e.translationY;
    },
    onDeactivate: () => {
      x.value = withSpring(0); // bırakınca yerine dön
      y.value = withSpring(0);
    },
  });

  const style = useAnimatedStyle(() => ({
    transform: [{ translateX: x.value }, { translateY: y.value }],
  }));

  return (
    <GestureDetector gesture={pan}>
      <Animated.View style={[styles.card, style]} />
    </GestureDetector>
  );
}
```

**Hareket hook'ları:** `usePanGesture`, `useTapGesture`, `useLongPressGesture`, `usePinchGesture`, `useRotationGesture`, `useFlingGesture`
**Birlikte çalıştırma:** `useSimultaneousGestures(pinch, rotation)`

### 📌 Eski yazım (Gesture Handler 2)

| Gesture Handler 2                 | Gesture Handler 3                      |
| --------------------------------- | -------------------------------------- |
| `Gesture.Pan().onUpdate(...)`     | `usePanGesture({ onUpdate: ... })`     |
| `.onStart(...)`                   | `onActivate`                           |
| `.onEnd(...)`                     | `onDeactivate`                         |
| `Gesture.Simultaneous(a, b)`      | `useSimultaneousGestures(a, b)`        |
| `Gesture.Race(a, b)`              | `useCompetingGestures(a, b)`           |

> Projedeki sürüm `package.json`'dan kontrol edilir; kavramlar iki sürümde aynıdır.

### Kaydırarak silme (swipe-to-delete)

```tsx
import ReanimatedSwipeable from "react-native-gesture-handler/ReanimatedSwipeable";

<ReanimatedSwipeable
  friction={2}
  rightThreshold={40}
  renderRightActions={() => (
    <Pressable style={styles.deleteAction} onPress={() => onDelete(item.id)}>
      <Text style={{ color: "white", fontWeight: "600" }}>Sil</Text>
    </Pressable>
  )}
>
  <View style={styles.row}>
    <Text>{item.title}</Text>
  </View>
</ReanimatedSwipeable>
```

> Silinen satıra `exiting` layout animasyonu eklenirse sönerek gider, diğerleri kayar.

> 🌐 **React'te:** Pointer olayları, Framer Motion `drag`, `@use-gesture/react`. Kaydırarak silme web'de nadirdir; mobilde kullanıcılar **bekler**.

---

## 15.9 Yerleşik Animated API

Eski kodlarda ve bazı kütüphanelerde sıkça görülür:

```tsx
import { Animated, useAnimatedValue } from "react-native";

function FadeInView({ children }: { children: React.ReactNode }) {
  const opacity = useAnimatedValue(0);

  useEffect(() => {
    Animated.timing(opacity, {
      toValue: 1,
      duration: 500,
      useNativeDriver: true, // ⭐ UI thread'ine gönder
    }).start();
  }, []);

  return <Animated.View style={{ opacity }}>{children}</Animated.View>;
}
```

- `useNativeDriver: true` yalnızca `transform` ve `opacity` için çalışır; layout özellikleri (`width`, `height`, `backgroundColor`) için `false` → JS thread.
- Basit giriş/çıkış için yeterli; hareket, kaydırma ve karmaşık senaryolarda **Reanimated** tercih edilir.

---

## 15.10 Hazır Animasyon ve Çizim Kütüphaneleri

| Kütüphane                          | Ne zaman?                                                                   |
| ---------------------------------- | --------------------------------------------------------------------------- |
| **lottie-react-native**            | Tasarımcının After Effects animasyonları (onboarding, başarı/hata, boş durum) |
| **@shopify/react-native-skia**     | Özel 2D çizim, grafikler, gölge/bulanıklık, shader'lar                      |
| **Rive**                           | Etkileşimli, durum makineli vektör animasyonlar                             |
| **Moti**                           | Reanimated üzerine Framer Motion benzeri bildirimsel API                    |

---

## 15.11 Performans ve Erişilebilirlik

### Performans kuralları

1. **Her karede `setState` yok** → sürekli değişen değerler shared value'da.
2. **`transform` ve `opacity`** tercih et; `width`, `height`, `top`, `margin` layout'u yeniden hesaplatır.
3. **Yalnızca gerekeni canlandır** (`transitionProperty: "all"` yerine liste).
4. **Release build'de test et** — dev mode çok daha yavaştır (Konu 17).
5. **Düşük güçlü Android cihazda test et.**

### Hareketi azalt (Reduce Motion)

```tsx
import { useReducedMotion, ReduceMotion } from "react-native-reanimated";

const reduceMotion = useReducedMotion();

<Animated.View entering={reduceMotion ? undefined : FadeInDown} />

// veya animasyon bazında
withSpring(1, { reduceMotion: ReduceMotion.System }); // sistem ayarına uy
```

> 🌐 **React'te:** `@media (prefers-reduced-motion: reduce)` ve Framer Motion `useReducedMotion`.

---

## 15.12 Örnek: Canlı Yapılacaklar Listesi

> Gereken paketler: `npx expo install react-native-reanimated react-native-worklets react-native-gesture-handler expo-haptics`

### `app/_layout.tsx`

```tsx
import { Stack } from "expo-router";
import { GestureHandlerRootView } from "react-native-gesture-handler";

export default function RootLayout() {
  return (
    <GestureHandlerRootView style={{ flex: 1 }}>
      <Stack screenOptions={{ title: "Bugün" }} />
    </GestureHandlerRootView>
  );
}
```

### `app/index.tsx`

```tsx
import { useEffect, useState } from "react";
import { View, Text, TextInput, Pressable, ScrollView, StyleSheet } from "react-native";
import Animated, {
  FadeInDown, FadeOut, LinearTransition, useSharedValue, useAnimatedStyle,
  withTiming, withSpring, withSequence, useReducedMotion,
} from "react-native-reanimated";
import ReanimatedSwipeable from "react-native-gesture-handler/ReanimatedSwipeable";
import * as Haptics from "expo-haptics";

type Todo = { id: string; title: string; done: boolean };

// --- Basınca küçülen buton (shared value + worklet) ---
function BouncyButton({ onPress, label, disabled }: { onPress: () => void; label: string; disabled?: boolean }) {
  const scale = useSharedValue(1);
  const style = useAnimatedStyle(() => ({ transform: [{ scale: scale.value }] }));

  return (
    <Pressable
      disabled={disabled}
      onPressIn={() => (scale.value = withTiming(0.9, { duration: 80 }))}
      onPressOut={() => (scale.value = withSpring(1, { damping: 6 }))}
      onPress={onPress}
    >
      <Animated.View style={[styles.addBtn, disabled && { opacity: 0.5 }, style]}>
        <Text style={styles.addBtnText}>{label}</Text>
      </Animated.View>
    </Pressable>
  );
}

// --- Yüklenirken iskelet (CSS animation) ---
function SkeletonRow() {
  return (
    <Animated.View
      style={[
        styles.row,
        {
          backgroundColor: "#e5e7eb",
          height: 52,
          animationName: { "0%": { opacity: 1 }, "50%": { opacity: 0.4 }, "100%": { opacity: 1 } },
          animationDuration: "1.2s",
          animationIterationCount: "infinite",
        },
      ]}
    />
  );
}

// --- Satır: kaydırarak silme + tamamlanınca renk geçişi (CSS transition) ---
function TodoRow({ todo, onToggle, onDelete, index }: {
  todo: Todo;
  onToggle: (id: string) => void;
  onDelete: (id: string) => void;
  index: number;
}) {
  const reduceMotion = useReducedMotion();

  return (
    <Animated.View
      entering={reduceMotion ? undefined : FadeInDown.delay(index * 40).springify()}
      exiting={reduceMotion ? undefined : FadeOut.duration(200)}
      layout={reduceMotion ? undefined : LinearTransition.springify()}
    >
      <ReanimatedSwipeable
        friction={2}
        rightThreshold={40}
        renderRightActions={() => (
          <Pressable style={styles.deleteAction} onPress={() => onDelete(todo.id)}>
            <Text style={{ color: "white", fontWeight: "700" }}>Sil</Text>
          </Pressable>
        )}
      >
        <Pressable onPress={() => onToggle(todo.id)}>
          <Animated.View
            style={[
              styles.row,
              {
                backgroundColor: todo.done ? "#dcfce7" : "white",
                borderColor: todo.done ? "#86efac" : "#e5e7eb",
                transitionProperty: ["backgroundColor", "borderColor"],
                transitionDuration: 250,
              },
            ]}
          >
            <Animated.View
              style={[
                styles.check,
                {
                  backgroundColor: todo.done ? "#16a34a" : "transparent",
                  borderColor: todo.done ? "#16a34a" : "#9ca3af",
                  transform: [{ scale: todo.done ? 1.1 : 1 }],
                  transitionProperty: ["backgroundColor", "borderColor", "transform"],
                  transitionDuration: 200,
                },
              ]}
            >
              {todo.done && <Text style={{ color: "white", fontSize: 12, fontWeight: "700" }}>✓</Text>}
            </Animated.View>
            <Text style={[styles.title, todo.done && styles.done]}>{todo.title}</Text>
          </Animated.View>
        </Pressable>
      </ReanimatedSwipeable>
    </Animated.View>
  );
}

export default function TodosScreen() {
  const [todos, setTodos] = useState<Todo[]>([]);
  const [loading, setLoading] = useState(true);
  const [text, setText] = useState("");
  const shake = useSharedValue(0);

  // Sahte yükleme (iskeleti göstermek için)
  useEffect(() => {
    const t = setTimeout(() => {
      setTodos([
        { id: "1", title: "React Native notlarını GitHub'a gönder", done: true },
        { id: "2", title: "Animasyonlar konusunu bitir", done: false },
        { id: "3", title: "Kahve molası ☕", done: false },
      ]);
      setLoading(false);
    }, 1200);
    return () => clearTimeout(t);
  }, []);

  const doneCount = todos.filter(t => t.done).length;
  const progress = todos.length ? (doneCount / todos.length) * 100 : 0;

  const inputStyle = useAnimatedStyle(() => ({ transform: [{ translateX: shake.value }] }));

  const addTodo = () => {
    const title = text.trim();
    if (!title) {
      // Boş girişte input'u salla
      shake.value = withSequence(
        withTiming(-8, { duration: 50 }), withTiming(8, { duration: 50 }),
        withTiming(-6, { duration: 50 }), withTiming(0, { duration: 50 })
      );
      Haptics.notificationAsync(Haptics.NotificationFeedbackType.Warning);
      return;
    }
    setTodos(prev => [{ id: Date.now().toString(), title, done: false }, ...prev]);
    setText("");
  };

  const toggle = (id: string) => {
    Haptics.selectionAsync();
    setTodos(prev => prev.map(t => (t.id === id ? { ...t, done: !t.done } : t)));
  };

  const remove = (id: string) => {
    Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Medium);
    setTodos(prev => prev.filter(t => t.id !== id));
  };

  return (
    <ScrollView
      contentInsetAdjustmentBehavior="automatic"
      contentContainerStyle={styles.container}
      keyboardShouldPersistTaps="handled"
    >
      {/* İlerleme çubuğu (CSS transition) */}
      <View style={styles.progressTrack}>
        <Animated.View
          style={[
            styles.progressFill,
            {
              width: `${progress}%`,
              transitionProperty: "width",
              transitionDuration: 400,
              transitionTimingFunction: "ease-out",
            },
          ]}
        />
      </View>
      <Text style={styles.summary}>{doneCount} / {todos.length} tamamlandı</Text>

      {/* Ekleme satırı */}
      <View style={styles.inputRow}>
        <Animated.View style={[{ flex: 1 }, inputStyle]}>
          <TextInput
            value={text}
            onChangeText={setText}
            onSubmitEditing={addTodo}
            placeholder="Yeni görev..."
            returnKeyType="done"
            style={styles.input}
          />
        </Animated.View>
        <BouncyButton label="Ekle" onPress={addTodo} />
      </View>

      {/* Liste */}
      {loading ? (
        <View style={{ gap: 8 }}>
          <SkeletonRow />
          <SkeletonRow />
          <SkeletonRow />
        </View>
      ) : (
        <View style={{ gap: 8 }}>
          {todos.map((todo, index) => (
            <TodoRow key={todo.id} todo={todo} index={index} onToggle={toggle} onDelete={remove} />
          ))}
        </View>
      )}

      {!loading && todos.length > 0 && (
        <Text style={styles.hint}>İpucu: Silmek için satırı sola kaydır 👈</Text>
      )}
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: { padding: 16, gap: 14 },
  progressTrack: { height: 8, backgroundColor: "#e5e7eb", borderRadius: 4, overflow: "hidden" },
  progressFill: { height: "100%", backgroundColor: "#16a34a", borderRadius: 4 },
  summary: { color: "#6b7280", marginTop: -6 },
  inputRow: { flexDirection: "row", gap: 8, alignItems: "center" },
  input: {
    backgroundColor: "white", borderRadius: 12, padding: 14,
    borderWidth: 1, borderColor: "#e5e7eb", fontSize: 16,
  },
  addBtn: { backgroundColor: "#2563eb", paddingHorizontal: 18, paddingVertical: 14, borderRadius: 12 },
  addBtnText: { color: "white", fontWeight: "700" },
  row: {
    flexDirection: "row", alignItems: "center", gap: 12, padding: 14,
    borderRadius: 12, borderWidth: 1,
  },
  check: {
    width: 22, height: 22, borderRadius: 11, borderWidth: 2,
    alignItems: "center", justifyContent: "center",
  },
  title: { flex: 1, fontSize: 16 },
  done: { textDecorationLine: "line-through", color: "#6b7280" },
  deleteAction: {
    backgroundColor: "#ef4444", justifyContent: "center", alignItems: "center",
    width: 80, borderRadius: 12, marginLeft: 8,
  },
  hint: { textAlign: "center", color: "#9ca3af", fontSize: 13 },
});
```

### Örnekteki animasyonlar

| Animasyon                                           | Araç                                              | Neden bu araç?                    |
| --------------------------------------------------- | ------------------------------------------------- | --------------------------------- |
| Satır rengi, onay kutusu, ilerleme çubuğu           | CSS transition                                    | State değişince yumuşak geçiş     |
| Yükleniyor iskeleti                                 | CSS animation                                     | Kendi kendine tekrarlıyor         |
| Ekleme / silme, diğerlerinin kayması                | Layout animation                                  | Mount / unmount ve yer değişimi   |
| Basınca küçülen buton, sallanan input               | Shared value + `withTiming` / `withSpring` / `withSequence` | Anlık, etkileşimli      |
| Kaydırarak silme                                    | Gesture Handler (`ReanimatedSwipeable`)           | Parmağı takip eden hareket        |
| Hareketi azalt                                      | `useReducedMotion`                                | Erişilebilirlik                   |

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Ortak olanlar

- "Animasyonu ana JS akışından ayır, `transform` / `opacity` tercih et, her karede state güncelleme" ilkesi
- **CSS transitions ve animations kavramları birebir aynı** (Reanimated 4): `transitionProperty`, `transitionDuration`, timing fonksiyonları, keyframe'ler, `iterationCount`, `direction`, `fillMode`
- Giriş / çıkış / layout animasyonu fikri (Framer Motion `AnimatePresence` / `layout`)
- Render tetiklemeyen animasyon değeri (`useMotionValue` ↔ `useSharedValue`)
- Yay (spring) fiziği, interpolasyon
- Reduce motion'a saygı

### ⚖️ Farklı olanlar

| Konu                          | React (Web)                                          | React Native                                                       |
| ----------------------------- | ---------------------------------------------------- | ------------------------------------------------------------------ |
| **CSS animasyonları nerede**  | `.css` dosyası, `@keyframes` bloğu                   | Stil objesi içinde (`animationName: { from, to }`)                 |
| **Animasyonlu bileşen**       | Her `div`                                            | **`Animated.View`**, `Animated.Text`, `Animated.ScrollView`...      |
| **Kare kare değer**           | Framer Motion `useMotionValue`                       | `useSharedValue` + `useAnimatedStyle` (**worklet**, UI thread)     |
| **Giriş / çıkış**             | `AnimatePresence` + `initial` / `exit`               | `entering` / `exiting` prop'ları                                   |
| **Liste yeniden düzenleme**   | `layout` prop'u                                      | `layout={LinearTransition}`                                        |
| **Kaydırmaya bağlı**          | `animation-timeline: scroll()`, `useScroll`          | `useAnimatedScrollHandler`                                         |
| **Sürükleme / hareket**       | Pointer olayları, Framer `drag`, `@use-gesture`      | **Gesture Handler** + kökte `GestureHandlerRootView`               |
| **Kaydırarak silme**          | Nadir                                                | Yaygın, hazır `ReanimatedSwipeable`                                |
| **JS'e geri dönme**           | Gerek yok (tek thread)                               | `scheduleOnRN` (eski: `runOnJS`)                                   |
| **Vektör animasyon**          | Lottie web, Rive                                     | lottie-react-native, Rive, Skia                                    |
| **Reduce motion**             | `prefers-reduced-motion`                             | `useReducedMotion`, `ReduceMotion.System`                          |
| **Performans testi**          | Tarayıcı DevTools                                    | **Release build** + düşük güçlü Android cihaz                      |

### Aynı geçişin iki hali

```css
/* React (Web) — CSS */
.card {
  width: 180px;
  background-color: #2563eb;
  transition: width 300ms ease-in-out, background-color 300ms ease-in-out;
}
.card.expanded {
  width: 300px;
  background-color: #7c3aed;
}
```

```tsx
// React Native — Reanimated 4
<Animated.View
  style={{
    width: expanded ? 300 : 180,
    backgroundColor: expanded ? "#7c3aed" : "#2563eb",
    transitionProperty: ["width", "backgroundColor"],
    transitionDuration: 300,
    transitionTimingFunction: "ease-in-out",
  }}
/>
```

---

## Özet

- RN'de **iki thread** vardır; akıcı animasyon UI thread'inde çalışır. **Her karede `setState` yok.**
- **CSS transition** → state'e bağlı yumuşak geçiş; **CSS animation** → kendi kendine tekrarlayan; ikisi de `Animated.View` + stil objesinde.
- **Layout animation** → `entering` / `exiting` / `layout`; ek mantık olmadan ekleme/silme/yer değiştirme.
- **Shared value + worklet** → `useSharedValue`, `useAnimatedStyle`, `withTiming` / `withSpring` / `withSequence` / `withRepeat`, `interpolate`; JS'e dönüş `scheduleOnRN`.
- **Scroll-driven** → `useAnimatedScrollHandler` + `interpolate` (state yok).
- **Gesture Handler** → kökte `GestureHandlerRootView`; GH3'te hook API (`usePanGesture`, `onActivate` / `onDeactivate`); kaydırarak silme için `ReanimatedSwipeable`.
- **Yerleşik Animated** → `useNativeDriver: true` (yalnızca `transform` / `opacity`).
- **Performans:** `transform` / `opacity`, yalnızca gerekeni canlandır, release build + düşük güçlü cihazda test.
- **Erişilebilirlik:** `useReducedMotion`.

---

**Önceki konu:** [14 - Native Özellikler](./14-native-ozellikler.md) | **Sonraki konu:** [16 - Performans, Test ve Debugging](./16-performans-test-debug.md)
