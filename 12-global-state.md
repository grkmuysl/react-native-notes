# 12 - Global State Yönetimi

> Kısa formül: **"Global state araçları iki platformda aynı; yalnızca 'kalıcı yapma' katmanı mobilde farklı bir depolamaya bağlanır."**

## İçindekiler

- [12.1 Bu Gerçekten Global State mi?](#121-önce-sor-bu-gerçekten-global-state-mi)
- [12.2 Prop Drilling Problemi](#122-prop-drilling-problemi)
- [12.3 Context API](#123-context-api-)
- [12.4 Context'in Performans Tuzağı](#124-contextin-performans-tuzağı-)
- [12.5 Context + useReducer](#125-context--usereducer)
- [12.6 Zustand](#126-zustand-)
- [12.7 Türetilmiş Değerler ve Store Organizasyonu](#127-türetilmiş-değerler-ve-store-organizasyonu)
- [12.8 Kalıcılık: persist Middleware](#128-kalıcılık-persist-middleware)
- [12.9 Diğer Seçenekler](#129-diğer-seçenekler)
- [12.10 Örnek: Sepet + Ayarlar + Oturum](#1210-örnek-sepet--ayarlar--oturum)
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

## 12.1 Önce Sor: Bu Gerçekten Global State mi?

```
Veri sunucudan mı geliyor? (ürünler, profil, siparişler)
   └─ Evet → TanStack Query (Konu 11). Global store'a KOYMA.

Yalnızca tek bir ekran / component mi kullanıyor?
   └─ Evet → useState / useReducer (Konu 7)

URL'de durması mantıklı mı? (seçili kategori, filtre, sekme)
   └─ Evet → Rota parametresi (Konu 10)

Form verisi mi?
   └─ Evet → React Hook Form (Konu 9)

Birbirinden uzak birçok ekran mı kullanıyor ve uygulamaya ait mi?
   └─ Evet → Global state: oturum, sepet, tema, dil, tercihler
```

> ⚠️ **En sık hata:** API'den gelen veriyi global store'a kopyalamak → iki kaynağı senkron tutma derdi. Sunucu verisi TanStack Query'de kalır; global store yalnızca **uygulamanın kendi** state'ini tutar.

> 🌐 **React'te:** Aynı karar şeması geçerlidir.

---

## 12.2 Prop Drilling Problemi

```
RootLayout (user burada)
  └── TabLayout          ← kullanmıyor ama aktarıyor
       └── ProfileScreen ← kullanmıyor ama aktarıyor
            └── Header   ← kullanmıyor ama aktarıyor
                 └── Avatar  ← yalnızca BURASI kullanıyor
```

- Aradaki her katman ihtiyacı olmayan prop'u yalnızca iletmek için alır → **prop drilling**.
- 2–3 katmanda sorun değildir (lifting state up); derinleştikçe kod kırılganlaşır.
- **Çözüm:** Veriyi bir "yayın kanalına" koymak; ihtiyacı olan doğrudan okur.

---

## 12.3 Context API ⭐

Üç adım: **oluştur → sağla → kullan.**

```tsx
// context/theme.tsx
import { createContext, use, useState, type ReactNode } from "react";

type Theme = "light" | "dark";
type ThemeContextValue = {
  theme: Theme;
  toggleTheme: () => void;
};

// 1) Oluştur
const ThemeContext = createContext<ThemeContextValue | null>(null);

// 2) Sağla
export function ThemeProvider({ children }: { children: ReactNode }) {
  const [theme, setTheme] = useState<Theme>("light");
  const toggleTheme = () => setTheme(t => (t === "light" ? "dark" : "light"));

  return <ThemeContext value={{ theme, toggleTheme }}>{children}</ThemeContext>;
}

// 3) Kullan (custom hook ile)
export function useTheme() {
  const ctx = use(ThemeContext);
  if (!ctx) throw new Error("useTheme, ThemeProvider içinde kullanılmalı");
  return ctx;
}
```

```tsx
// app/_layout.tsx
<ThemeProvider>
  <Stack />
</ThemeProvider>

// Herhangi bir derinlikte
function ThemeSwitch() {
  const { theme, toggleTheme } = useTheme();
  return <Switch value={theme === "dark"} onValueChange={toggleTheme} />;
}
```

### Yazım notları (React 19)

| Yeni yazım                    | Eski yazım                              |
| ----------------------------- | --------------------------------------- |
| `<ThemeContext value={...}>`  | `<ThemeContext.Provider value={...}>`   |
| `use(ThemeContext)`           | `useContext(ThemeContext)`              |

> İkisi de çalışır. `use`, `if` içinde de çağrılabilir.

### Neden `null` + custom hook?

- Provider unutulduğunda **anlaşılır hata** verir.
- Component'ler Context'e değil hook'a bağlı olur → ileride araç değişirse yalnızca bu dosya değişir.

> 🌐 **React'te:** Context API **birebir aynı**.

---

## 12.4 Context'in Performans Tuzağı ⭐

> **`value` değiştiğinde, o Context'i kullanan TÜM component'ler yeniden render olur** — değerin yalnızca bir kısmını kullansalar bile.

```tsx
// Tek büyük Context → sepet değişince yalnızca theme okuyan buton da render olur
<AppContext value={{ user, cart, theme, language }}>
```

Ayrıca `value={{ ... }}` her render'da **yeni obje** yaratır.

### Çözümler

**1) Context'leri böl**

```tsx
<AuthProvider>
  <ThemeProvider>
    <CartProvider>
      <Stack />
    </CartProvider>
  </ThemeProvider>
</AuthProvider>
```

**2) `value`'yu sabitle**

```tsx
const value = useMemo(() => ({ theme, toggleTheme }), [theme]);
// toggleTheme de useCallback ile sabitlenmeli (React Compiler açıksa otomatik)
```

**3) State ile fonksiyonları ayır**

```tsx
const CartStateContext = createContext<CartItem[]>([]);
const CartActionsContext = createContext<CartActions | null>(null);
```

### Context ne için ideal?

**Seyrek değişen** veriler: oturum, tema, dil, bağımlılık enjeksiyonu (`QueryClient`, analytics nesnesi).
Sık değişen ve çok yerde okunan veriler için → **Zustand**.

> 🌐 **React'te:** Aynı tuzak, aynı çözümler. Mobilde düşük güçlü cihazlarda gereksiz render'lar daha hissedilir.

---

## 12.5 Context + useReducer

```tsx
type AuthState = { status: "loading" | "signedOut" | "signedIn"; user: User | null };
type AuthAction =
  | { type: "SIGN_IN"; user: User }
  | { type: "SIGN_OUT" }
  | { type: "RESTORED"; user: User | null };

function authReducer(state: AuthState, action: AuthAction): AuthState {
  switch (action.type) {
    case "SIGN_IN":  return { status: "signedIn", user: action.user };
    case "SIGN_OUT": return { status: "signedOut", user: null };
    case "RESTORED": return { status: action.user ? "signedIn" : "signedOut", user: action.user };
  }
}

export function AuthProvider({ children }: { children: ReactNode }) {
  const [state, dispatch] = useReducer(authReducer, { status: "loading", user: null });

  const actions = useMemo(
    () => ({
      signIn: async (email: string, password: string) => {
        const user = await api<User>("/auth/login", { method: "POST", body: { email, password } });
        dispatch({ type: "SIGN_IN", user });
      },
      signOut: () => dispatch({ type: "SIGN_OUT" }),
    }),
    []
  );

  return <AuthContext value={{ ...state, ...actions }}>{children}</AuthContext>;
}
```

> `status: "loading"` → kayıtlı oturum kontrol edilene kadar ne giriş ne ana ekran gösterilir (ekranın "zıplamasını" önler). Splash screen ile tamamlanması Konu 13'te.

> 🌐 **React'te:** Birebir aynı kalıp.

---

## 12.6 Zustand ⭐

Küçük, basit ve hızlı state kütüphanesi.

```bash
npx expo install zustand
```

### Temel kullanım

```tsx
// stores/counter.ts
import { create } from "zustand";

type CounterState = {
  count: number;
  increment: () => void;
  reset: () => void;
};

export const useCounterStore = create<CounterState>()(set => ({
  count: 0,
  increment: () => set(state => ({ count: state.count + 1 })),
  reset: () => set({ count: 0 }),
}));
```

```tsx
// Herhangi bir component — Provider YOK
function Counter() {
  const count = useCounterStore(state => state.count);
  const increment = useCounterStore(state => state.increment);

  return (
    <Pressable onPress={increment}>
      <Text>{count}</Text>
    </Pressable>
  );
}
```

### Context'e göre farklar

| | Context | Zustand |
| --- | --- | --- |
| **Provider** | Gerekir | **Gerekmez** (store bir modül) |
| **Render** | `value` değişince tüm tüketiciler | Yalnızca **seçtiği değer** değişen component |
| **React dışından erişim** | Mümkün değil | `getState` / `setState` / `subscribe` |
| **Güncelleme** | `setState` + spread | `set` → **shallow merge** (iç içe objelerde spread yine gerekir) |

### ⚠️ Seçicide yeni obje döndürme tuzağı

```tsx
// ❌ Her render'da yeni obje → sonsuz render / uyarı
const { count, increment } = useCounterStore(s => ({ count: s.count, increment: s.increment }));

// ✅ Ayrı ayrı seç
const count = useCounterStore(s => s.count);
const increment = useCounterStore(s => s.increment);

// ✅ veya useShallow
import { useShallow } from "zustand/react/shallow";
const { count, increment } = useCounterStore(
  useShallow(s => ({ count: s.count, increment: s.increment }))
);
```

- Zustand seçicinin sonucunu `===` ile karşılaştırır; yeni obje/dizi = "değişti".
- `useShallow` objenin **içini** karşılaştırır.
- ⚠️ Seçicisiz kullanım (`useCounterStore()`) **her** değişiklikte render eder → kaçınılmalı.

### `get` ile mevcut state

```tsx
create<CartState>()((set, get) => ({
  items: [],
  addItem: product => {
    const existing = get().items.find(i => i.id === product.id);
    // ...
  },
}));
```

### React dışından erişim

```tsx
// lib/api.ts — her isteğe token ekle
import { useAuthStore } from "@/stores/auth";

const token = useAuthStore.getState().token;            // anlık değer
useAuthStore.getState().signOut();                       // action çağır (ör. 401)
useAuthStore.setState({ token: null });                  // doğrudan yaz

const unsubscribe = useAuthStore.subscribe(state => {    // değişiklikleri dinle
  console.log("Yeni state:", state);
});
```

> 🌐 **React'te:** Zustand **birebir aynı**; store dosyası web projesinde değişmeden çalışır.

---

## 12.7 Türetilmiş Değerler ve Store Organizasyonu

Hesaplanabilen değer **store'a konmaz**; seçicide hesaplanır:

```tsx
// stores/cart.ts
export const selectTotalCount = (s: CartState) => s.items.reduce((sum, i) => sum + i.quantity, 0);
export const selectTotalPrice = (s: CartState) => s.items.reduce((sum, i) => sum + i.price * i.quantity, 0);

// Kullanım
const total = useCartStore(selectTotalPrice);
```

- Seçici **sayı** döndürdüğünden sonuç aynıysa component render olmaz.
- **Tek dev store yerine alanlara göre küçük store'lar:** `useAuthStore`, `useCartStore`, `useSettingsStore`.

---

## 12.8 Kalıcılık: persist Middleware

```bash
npx expo install @react-native-async-storage/async-storage
```

```tsx
import { create } from "zustand";
import { persist, createJSONStorage } from "zustand/middleware";
import AsyncStorage from "@react-native-async-storage/async-storage";

export const useSettingsStore = create<SettingsState>()(
  persist(
    set => ({
      theme: "system",
      language: "tr",
      setTheme: theme => set({ theme }),
    }),
    {
      name: "settings",                                 // depolama anahtarı
      storage: createJSONStorage(() => AsyncStorage),   // ⭐ RN'de localStorage yok
      partialize: state => ({ theme: state.theme, language: state.language }), // yalnızca bunları kaydet
    }
  )
);
```

### Dikkat edilecekler

- **RN'de `localStorage` yoktur** → `storage` seçeneği **zorunludur**.
- AsyncStorage **asenkron**dur → açılışta kayıtlı veri bir an sonra yüklenir (hydration). Gerekirse beklenir:

```tsx
const hasHydrated = useSettingsStore.persist.hasHydrated();
useSettingsStore.persist.onFinishHydration(() => { /* ... */ });
```

- ⚠️ AsyncStorage **şifrelenmemiştir** → token / şifre **konmaz**; `expo-secure-store` kullanılır.
- **MMKV** daha hızlı ve **senkron** bir alternatiftir (Konu 13).

> 🌐 **React'te:** `persist` aynı; web'de `storage` vermeye gerek yoktur ve `localStorage` **senkron**dur.

---

## 12.9 Diğer Seçenekler

| Kütüphane          | Yaklaşım                                                     | Ne zaman?                                                          |
| ------------------ | ------------------------------------------------------------ | ------------------------------------------------------------------ |
| **Context**        | Yerleşik, Provider tabanlı                                   | Seyrek değişen veri, bağımlılık enjeksiyonu                        |
| **Zustand**        | Küçük store'lar, seçicilerle abonelik                        | Çoğu uygulama için **varsayılan** tercih                           |
| **Redux Toolkit**  | Tek merkezi store, action/reducer, güçlü araçlar             | Büyük ekipler, katı kurallar, mevcut Redux projeleri               |
| **Jotai**          | Atom tabanlı küçük parçalar                                  | Birbirine bağımlı çok sayıda küçük state                           |
| **Legend State**   | Observable, çok hızlı, yerleşik kalıcılık/senkronizasyon     | Performans kritik, offline-first uygulamalar                       |

> **Öğrenme sırası:** Context'i iyi anla → Zustand'ı varsayılan yap. Redux ile karşılaşınca "store + action + seçici" fikri tanıdık gelecektir.

> 🌐 **React'te:** Seçenekler ve tercih sebepleri aynı.

---

## 12.10 Örnek: Sepet + Ayarlar + Oturum

> Gereken paketler: `npx expo install zustand @react-native-async-storage/async-storage expo-haptics`

### Hangi veri nerede?

| Veri                     | Araç                 | Neden?                                                         |
| ------------------------ | -------------------- | -------------------------------------------------------------- |
| Ürünler, ürün detayı     | TanStack Query       | Sunucu verisi; önbellek, yenileme, sayfalama                   |
| Oturum                   | Context              | Seyrek değişir; navigatör seviyesinde kullanılır               |
| Sepet                    | Zustand + persist    | Sık değişir, birçok yerde okunur (rozet, detay, sepet), kalıcı |
| Tema tercihi             | Zustand + persist    | Kalıcı tercih; seçiciyle yalnızca ilgili yerler render olur    |
| Form girdileri           | React Hook Form      | Ekrana özel                                                    |
| Seçili kategori          | Rota parametresi     | URL'ye ait                                                     |

### `stores/cart.ts`

```tsx
import { create } from "zustand";
import { persist, createJSONStorage } from "zustand/middleware";
import AsyncStorage from "@react-native-async-storage/async-storage";

export type CartItem = { id: number; title: string; price: number; thumbnail: string; quantity: number };

type CartState = {
  items: CartItem[];
  addItem: (product: Omit<CartItem, "quantity">) => void;
  removeItem: (id: number) => void;
  setQuantity: (id: number, quantity: number) => void;
  clear: () => void;
};

export const useCartStore = create<CartState>()(
  persist(
    (set, get) => ({
      items: [],

      addItem: product => {
        const existing = get().items.find(i => i.id === product.id);
        set({
          items: existing
            ? get().items.map(i => (i.id === product.id ? { ...i, quantity: i.quantity + 1 } : i))
            : [...get().items, { ...product, quantity: 1 }],
        });
      },

      removeItem: id => set(state => ({ items: state.items.filter(i => i.id !== id) })),

      setQuantity: (id, quantity) =>
        set(state => ({
          items:
            quantity <= 0
              ? state.items.filter(i => i.id !== id)
              : state.items.map(i => (i.id === id ? { ...i, quantity } : i)),
        })),

      clear: () => set({ items: [] }),
    }),
    {
      name: "cart",
      storage: createJSONStorage(() => AsyncStorage),
      partialize: state => ({ items: state.items }), // fonksiyonları değil, veriyi kaydet
    }
  )
);

// Seçiciler (türetilmiş değerler)
export const selectCartCount = (s: CartState) => s.items.reduce((sum, i) => sum + i.quantity, 0);
export const selectCartTotal = (s: CartState) => s.items.reduce((sum, i) => sum + i.price * i.quantity, 0);
export const selectQuantityOf = (id: number) => (s: CartState) =>
  s.items.find(i => i.id === id)?.quantity ?? 0;
```

### `stores/settings.ts`

```tsx
import { create } from "zustand";
import { persist, createJSONStorage } from "zustand/middleware";
import AsyncStorage from "@react-native-async-storage/async-storage";

export type ThemePreference = "system" | "light" | "dark";

type SettingsState = {
  theme: ThemePreference;
  setTheme: (theme: ThemePreference) => void;
};

export const useSettingsStore = create<SettingsState>()(
  persist(
    set => ({
      theme: "system",
      setTheme: theme => set({ theme }),
    }),
    { name: "settings", storage: createJSONStorage(() => AsyncStorage) }
  )
);
```

### `hooks/useAppColorScheme.ts`

```tsx
import { useColorScheme } from "react-native";
import { useSettingsStore } from "@/stores/settings";

export function useAppColorScheme(): "light" | "dark" {
  const system = useColorScheme() ?? "light";
  const preference = useSettingsStore(s => s.theme);
  return preference === "system" ? system : preference;
}
```

### `lib/query-client.ts`

```tsx
import { QueryClient } from "@tanstack/react-query";

export const queryClient = new QueryClient({
  defaultOptions: { queries: { staleTime: 60_000 } },
});
```

### `app/(tabs)/_layout.tsx` — sepet rozeti

```tsx
import { Tabs } from "expo-router";
import Ionicons from "@expo/vector-icons/Ionicons";
import { useCartStore, selectCartCount } from "@/stores/cart";

export default function TabLayout() {
  const cartCount = useCartStore(selectCartCount); // yalnızca sayı değişince render

  return (
    <Tabs screenOptions={{ tabBarActiveTintColor: "#2563eb" }}>
      <Tabs.Screen
        name="index"
        options={{ title: "Ürünler", tabBarIcon: ({ color, size }) => <Ionicons name="grid" size={size} color={color} /> }}
      />
      <Tabs.Screen
        name="cart"
        options={{
          title: "Sepet",
          tabBarBadge: cartCount > 0 ? cartCount : undefined,
          tabBarIcon: ({ color, size }) => <Ionicons name="cart" size={size} color={color} />,
        }}
      />
      <Tabs.Screen
        name="settings"
        options={{ title: "Ayarlar", tabBarIcon: ({ color, size }) => <Ionicons name="settings" size={size} color={color} /> }}
      />
    </Tabs>
  );
}
```

### `components/AddToCartButton.tsx`

```tsx
import { Pressable, Text, View, StyleSheet } from "react-native";
import * as Haptics from "expo-haptics";
import { useCartStore, selectQuantityOf } from "@/stores/cart";
import type { Product } from "@/features/products/queries";

export function AddToCartButton({ product }: { product: Product }) {
  const quantity = useCartStore(selectQuantityOf(product.id)); // yalnızca BU ürünün adedi
  const addItem = useCartStore(s => s.addItem);
  const setQuantity = useCartStore(s => s.setQuantity);

  if (quantity === 0) {
    return (
      <Pressable
        style={styles.add}
        onPress={() => {
          Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);
          addItem({ id: product.id, title: product.title, price: product.price, thumbnail: product.thumbnail });
        }}
      >
        <Text style={styles.addText}>Sepete Ekle</Text>
      </Pressable>
    );
  }

  return (
    <View style={styles.stepper}>
      <Pressable style={styles.stepBtn} onPress={() => setQuantity(product.id, quantity - 1)} accessibilityLabel="Azalt">
        <Text style={styles.stepText}>−</Text>
      </Pressable>
      <Text style={styles.qty}>{quantity}</Text>
      <Pressable style={styles.stepBtn} onPress={() => setQuantity(product.id, quantity + 1)} accessibilityLabel="Artır">
        <Text style={styles.stepText}>+</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  add: { backgroundColor: "#2563eb", padding: 16, borderRadius: 12, alignItems: "center" },
  addText: { color: "white", fontSize: 16, fontWeight: "600" },
  stepper: { flexDirection: "row", alignItems: "center", justifyContent: "center", gap: 24 },
  stepBtn: { width: 48, height: 48, borderRadius: 24, backgroundColor: "#e0e7ff", alignItems: "center", justifyContent: "center" },
  stepText: { fontSize: 24, color: "#2563eb", fontWeight: "600" },
  qty: { fontSize: 20, fontWeight: "700", minWidth: 32, textAlign: "center" },
});
```

### `app/(tabs)/cart.tsx`

```tsx
import { View, Text, FlatList, Pressable, Alert, StyleSheet } from "react-native";
import { Image } from "expo-image";
import { useCartStore, selectCartTotal } from "@/stores/cart";

export default function CartScreen() {
  const items = useCartStore(s => s.items);
  const total = useCartStore(selectCartTotal);
  const setQuantity = useCartStore(s => s.setQuantity);
  const clear = useCartStore(s => s.clear);

  const handleCheckout = () =>
    Alert.alert("Siparişi onayla", `Toplam: $${total.toFixed(2)}`, [
      { text: "Vazgeç", style: "cancel" },
      { text: "Onayla", onPress: clear },
    ]);

  return (
    <View style={{ flex: 1 }}>
      <FlatList
        data={items}
        keyExtractor={i => i.id.toString()}
        contentInsetAdjustmentBehavior="automatic"
        contentContainerStyle={items.length === 0 ? styles.empty : { padding: 16, gap: 8 }}
        ListEmptyComponent={<Text style={{ color: "#6b7280", fontSize: 16 }}>Sepetin boş 🛒</Text>}
        renderItem={({ item }) => (
          <View style={styles.row}>
            <Image source={item.thumbnail} style={styles.thumb} />
            <View style={{ flex: 1 }}>
              <Text numberOfLines={1} style={{ fontWeight: "600" }}>{item.title}</Text>
              <Text style={{ color: "#6b7280" }}>${item.price} × {item.quantity}</Text>
            </View>
            <Pressable onPress={() => setQuantity(item.id, item.quantity - 1)} hitSlop={8}>
              <Text style={styles.op}>−</Text>
            </Pressable>
            <Pressable onPress={() => setQuantity(item.id, item.quantity + 1)} hitSlop={8}>
              <Text style={styles.op}>+</Text>
            </Pressable>
          </View>
        )}
      />

      {items.length > 0 && (
        <View style={styles.footer}>
          <Text style={styles.total}>Toplam: ${total.toFixed(2)}</Text>
          <Pressable style={styles.checkout} onPress={handleCheckout}>
            <Text style={{ color: "white", fontWeight: "600", fontSize: 16 }}>Siparişi Tamamla</Text>
          </Pressable>
        </View>
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  empty: { flex: 1, alignItems: "center", justifyContent: "center" },
  row: { flexDirection: "row", alignItems: "center", gap: 12, backgroundColor: "white", padding: 12, borderRadius: 12 },
  thumb: { width: 48, height: 48, borderRadius: 8, backgroundColor: "#e5e7eb" },
  op: { fontSize: 22, color: "#2563eb", paddingHorizontal: 8 },
  footer: { padding: 16, gap: 12, borderTopWidth: StyleSheet.hairlineWidth, borderTopColor: "#d1d5db", backgroundColor: "white" },
  total: { fontSize: 20, fontWeight: "700" },
  checkout: { backgroundColor: "#16a34a", padding: 16, borderRadius: 12, alignItems: "center" },
});
```

### `app/(tabs)/settings.tsx`

```tsx
import { View, Text, Pressable, StyleSheet } from "react-native";
import { useSettingsStore, type ThemePreference } from "@/stores/settings";
import { useAuth } from "@/context/auth";

const OPTIONS: { value: ThemePreference; label: string }[] = [
  { value: "system", label: "Sistem" },
  { value: "light", label: "Açık" },
  { value: "dark", label: "Koyu" },
];

export default function Settings() {
  const theme = useSettingsStore(s => s.theme);
  const setTheme = useSettingsStore(s => s.setTheme);
  const { user, signOut } = useAuth();

  return (
    <View style={styles.container}>
      <Text style={styles.label}>Tema</Text>
      <View style={styles.segment}>
        {OPTIONS.map(o => (
          <Pressable
            key={o.value}
            onPress={() => setTheme(o.value)}
            style={[styles.segItem, theme === o.value && styles.segActive]}
            accessibilityRole="radio"
            accessibilityState={{ selected: theme === o.value }}
          >
            <Text style={theme === o.value ? styles.segActiveText : undefined}>{o.label}</Text>
          </Pressable>
        ))}
      </View>

      <Text style={styles.label}>Hesap</Text>
      <Text>{user}</Text>
      <Pressable onPress={signOut}>
        <Text style={{ color: "#ef4444", fontWeight: "600" }}>Çıkış Yap</Text>
      </Pressable>
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16, gap: 12 },
  label: { fontSize: 13, fontWeight: "600", color: "#6b7280", textTransform: "uppercase", marginTop: 12 },
  segment: { flexDirection: "row", backgroundColor: "#e5e7eb", borderRadius: 10, padding: 3 },
  segItem: { flex: 1, paddingVertical: 8, alignItems: "center", borderRadius: 8 },
  segActive: { backgroundColor: "white" },
  segActiveText: { fontWeight: "600" },
});
```

### `app/_layout.tsx` — her şeyin bir araya geldiği yer

```tsx
import { Stack, ThemeProvider, DarkTheme, DefaultTheme } from "expo-router";
import { QueryClientProvider } from "@tanstack/react-query";
import { AuthProvider, useAuth } from "@/context/auth";
import { useAppColorScheme } from "@/hooks/useAppColorScheme";
import { queryClient } from "@/lib/query-client";

function RootNavigator() {
  const { user } = useAuth();
  const scheme = useAppColorScheme();

  return (
    <ThemeProvider value={scheme === "dark" ? DarkTheme : DefaultTheme}>
      <Stack>
        <Stack.Protected guard={!!user}>
          <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
          <Stack.Screen name="product/[id]" options={{ title: "", headerBackTitle: "Geri" }} />
        </Stack.Protected>
        <Stack.Protected guard={!user}>
          <Stack.Screen name="sign-in" options={{ headerShown: false }} />
        </Stack.Protected>
      </Stack>
    </ThemeProvider>
  );
}

export default function RootLayout() {
  return (
    <QueryClientProvider client={queryClient}> {/* sunucu verisi */}
      <AuthProvider>                            {/* oturum: Context */}
        <RootNavigator />                       {/* sepet & ayarlar: Zustand, Provider gerekmez */}
      </AuthProvider>
    </QueryClientProvider>
  );
}
```

> - `context/auth.tsx` → Konu 10.15'teki dosya.
> - `ThemeProvider`, `DarkTheme`, `DefaultTheme` SDK 56+ ile `expo-router`'dan import edilir; navigasyon başlık ve arka plan renklerini belirler.
> - Bir ürünün adedi değiştiğinde yalnızca o ürünün butonu, sepet rozeti ve sepet ekranı render olur; ürün listesi ve ayarlar etkilenmez.

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Ortak olanlar (konunun neredeyse tamamı)

- "Bu gerçekten global mi?" karar şeması; sunucu verisini store'a kopyalamama
- Prop drilling problemi
- Context API: `createContext`, `<Context value>`, `use` / `useContext`, custom hook kalıbı
- Context'in performans tuzağı ve çözümleri (bölme, `useMemo`, state/action ayırma)
- Context + `useReducer`
- **Zustand'ın tamamı:** `create`, seçiciler, `useShallow`, `get`, `getState` / `setState` / `subscribe`, türetilmiş seçiciler, alanlara göre store'lar, `persist`
- Redux Toolkit, Jotai, Legend State seçenekleri

### ⚖️ Farklı olanlar

| Konu                          | React (Web)                                  | React Native                                                   |
| ----------------------------- | -------------------------------------------- | -------------------------------------------------------------- |
| **`persist` depolaması**      | `localStorage` (varsayılan, ayar gerekmez)   | **`storage` zorunlu**: AsyncStorage / MMKV                     |
| **Depolama senkron mu?**      | `localStorage` senkron                       | AsyncStorage **asenkron** (hydration süresi); MMKV senkron     |
| **Hassas veri**               | Genelde HttpOnly cookie                      | `expo-secure-store` (Keychain / Keystore)                      |
| **Tema kaynağı**              | `prefers-color-scheme`                       | `useColorScheme` + navigasyon `ThemeProvider`                  |
| **Gereksiz render etkisi**    | Genelde fark edilmez                         | Düşük güçlü cihazlarda belirgin → seçicilere erken dikkat      |

### Aynı store'un iki hali

```tsx
// React (Web)
export const useCartStore = create<CartState>()(
  persist(
    (set, get) => ({ /* ... */ }),
    { name: "cart" } // localStorage varsayılan
  )
);

// React Native
export const useCartStore = create<CartState>()(
  persist(
    (set, get) => ({ /* ... */ }),
    { name: "cart", storage: createJSONStorage(() => AsyncStorage) } // depolama açıkça verilir
  )
);
```

---

## Özet

- Önce sor: **sunucu verisi** → TanStack Query, **ekrana özel** → `useState`, **URL'ye ait** → rota parametresi, **form** → RHF; yalnızca gerçekten uygulama geneli veri global state'e.
- **Prop drilling** derinleşince global state'e geçilir.
- **Context:** oluştur → sağla (`<Context value>`) → kullan (`use` + custom hook). Seyrek değişen veri için ideal.
- Context'te `value` değişince **tüm tüketiciler** render olur → böl, `useMemo`, state/action ayır.
- **Zustand:** Provider yok, **seçicilerle** abonelik, React dışından `getState`; seçicide yeni obje döndürme → `useShallow`.
- Türetilmiş değerler **seçicide** hesaplanır; alanlara göre **küçük store'lar**.
- **persist** RN'de `storage: createJSONStorage(() => AsyncStorage)` ister; AsyncStorage asenkron ve şifresizdir → hassas veri `expo-secure-store`'a.
- Öğrenme önerisi: **Context'i anla → Zustand'ı varsayılan yap.**

---

**Önceki konu:** [11 - API'den Veri Çekme](./11-veri-cekme.md) | **Sonraki konu:** [13 - Yerel Veri Saklama](./13-yerel-veri.md)
