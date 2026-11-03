# 07 - State ve Hooks

> Bu konunun büyük çoğunluğu React (web) ile **birebir aynıdır**. React Native'e özgü farklar (ekran odağı, uygulama durumu, klavye, geri tuşu) özellikle **7.7**'de toplanmıştır.
> Kısa formül: **"Hook'lar aynı; dinlenen dış dünya farklı."**

## İçindekiler

- [7.1 State Nedir?](#71-state-nedir)
- [7.2 useState Detayları](#72-usestate-detayları)
- [7.3 Render Döngüsü](#73-render-döngüsü)
- [7.4 State'i Yukarı Taşımak](#74-statei-yukarı-taşımak-lifting-state-up)
- [7.5 Türetilmiş Değer](#75-türetilmiş-değer-derived-state)
- [7.6 useEffect](#76-useeffect-)
- [7.7 RN'e Özgü: Ekran Odağı ve Uygulama Durumu](#77-rne-özgü-ekran-odağı-ve-uygulama-durumu-)
- [7.8 useRef](#78-useref)
- [7.9 useMemo, useCallback, memo](#79-usememo-usecallback-memo)
- [7.10 useReducer](#710-usereducer)
- [7.11 Custom Hook](#711-custom-hook-)
- [7.12 Hook Kuralları](#712-hook-kuralları)
- [7.13 RN'e Özgü Hook'lar](#713-rne-özgü-hooklar)
- [7.14 Örnek: Odaklanma Sayacı + Yapılacaklar](#714-örnek-odaklanma-sayacı--yapılacaklar)
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

## 7.1 State Nedir?

### Normal değişken neden yetmez?

```tsx
// ❌ Çalışmaz
export default function Counter() {
  let count = 0;

  return (
    <Pressable onPress={() => { count = count + 1; }}>
      <Text>Sayı: {count}</Text>
    </Pressable>
  );
}
```

1. Normal değişkenin değişmesi React'e **"yeniden çiz"** demez.
2. Component yeniden render olsa bile `let count = 0` tekrar **sıfırlanır**.

### Çözüm: State

**State = render'lar arasında hatırlanan ve değişince ekranı güncelleyen veri.**

```tsx
import { useState } from "react";

export default function Counter() {
  const [count, setCount] = useState(0);

  return (
    <Pressable onPress={() => setCount(count + 1)}>
      <Text>Sayı: {count}</Text>
    </Pressable>
  );
}
```

> 🌐 **React'te:** Birebir aynı.

---

## 7.2 useState Detayları

```tsx
const [value, setValue] = useState(başlangıçDeğeri);
```

| Parça       | Anlamı                                                   |
| ----------- | -------------------------------------------------------- |
| `value`     | Şu anki değer                                            |
| `setValue`  | Değeri değiştirip yeniden render'ı **tetikleyen** fonksiyon |

İsimlendirme: `[x, setX]` → `[isOpen, setIsOpen]`, `[todos, setTodos]`

### State bir "anlık görüntü"dür (snapshot) ⭐

```tsx
const handlePress = () => {
  setCount(count + 1);
  console.log(count); // ❗ Hâlâ ESKİ değer
};
```

`setCount` değeri hemen değiştirmez; **bir sonraki render için** kayıt düşer. O render içindeki `count` sabittir.

### Fonksiyonel güncelleme

```tsx
// ❌ Yalnızca +1 olur (hepsi aynı snapshot'ı görür)
setCount(count + 1);
setCount(count + 1);
setCount(count + 1);

// ✅ +3 olur (her biri öncekinin sonucunu alır)
setCount(c => c + 1);
setCount(c => c + 1);
setCount(c => c + 1);
```

> **Kural:** Yeni state eskisinden hesaplanıyorsa `prev => ...` kullanılmalı. Zamanlayıcılarda ve async işlemlerde özellikle önemlidir.

### Obje ve dizi state'i (immutability)

```tsx
const [user, setUser] = useState({ name: "Ali", age: 30 });
setUser(prev => ({ ...prev, age: 31 }));         // obje güncelle

const [todos, setTodos] = useState<Todo[]>([]);
setTodos(prev => [...prev, newTodo]);             // ekle
setTodos(prev => prev.filter(t => t.id !== id));  // sil
setTodos(prev =>
  prev.map(t => (t.id === id ? { ...t, done: !t.done } : t)) // güncelle
);
```

### Lazy initial state

Başlangıç değeri pahalıysa fonksiyon verilir; yalnızca **ilk render'da** çalışır:

```tsx
const [data, setData] = useState(() => computeExpensiveValue());
```

### TypeScript ile

```tsx
const [name, setName] = useState("");                 // string (çıkarım)
const [items, setItems] = useState<string[]>([]);     // boş dizi → tip ver
const [user, setUser] = useState<User | null>(null);  // null olabilir
const [status, setStatus] = useState<"idle" | "loading" | "error">("idle");
```

### Ayrı state mi, tek obje mi?

- Birbirinden **bağımsız** değerler → **ayrı** state'ler
- **Hep birlikte** değişen değerler (ör. form alanları) → tek obje olabilir

```tsx
const [email, setEmail] = useState("");
const [password, setPassword] = useState("");
const [loading, setLoading] = useState(false);
```

> 🌐 **React'te:** Hepsi birebir aynı.

---

## 7.3 Render Döngüsü

```
1. Tetikleme  →  setState çağrılır
2. Render     →  Component fonksiyonu yeniden çalışır, yeni JSX üretilir
3. Commit     →  Önceki sonuçla karşılaştırılır, YALNIZCA değişen kısım ekrana uygulanır
```

- **Batching:** Aynı olay içindeki birden fazla `setState` **tek render**'da toplanır.
- Yeni değer eskisiyle aynıysa (`Object.is`) React render'ı atlayabilir.
- Bir component render olduğunda **tüm çocukları da** render olur.

> 🌐 **React'te:** Aynı. Tek fark 3. adım: web'de React DOM tarayıcı DOM'unu, RN'de Fabric native view'ları günceller.

---

## 7.4 State'i Yukarı Taşımak (Lifting State Up)

İki kardeş component aynı veriye ihtiyaç duyuyorsa state **ortak ebeveyne** taşınır:

```tsx
function Parent() {
  const [query, setQuery] = useState("");

  return (
    <>
      <SearchBar value={query} onChange={setQuery} /> {/* yazar */}
      <ResultList query={query} />                     {/* okur */}
    </>
  );
}

function SearchBar({ value, onChange }: { value: string; onChange: (t: string) => void }) {
  return <TextInput value={value} onChangeText={onChange} placeholder="Ara..." />;
}
```

> Çok katmandan geçirmek zorlaşırsa → Context / global state (Konu 12).

> 🌐 **React'te:** Birebir aynı.

---

## 7.5 Türetilmiş Değer (Derived State)

```tsx
const [todos, setTodos] = useState<Todo[]>([]);

// ❌ Gereksiz state + senkronize tutma derdi
const [doneCount, setDoneCount] = useState(0);

// ✅ Render sırasında hesapla
const doneCount = todos.filter(t => t.done).length;
const remaining = todos.length - doneCount;
```

> **Kural:** Mevcut state veya props'tan hesaplanabiliyorsa **state'e konmaz.** İki state'i senkron tutmaya çalışmak hataların bir numaralı kaynağıdır.

> 🌐 **React'te:** Aynı ilke.

---

## 7.6 useEffect ⭐

**Yan etki:** API isteği, zamanlayıcı, olay dinleyici, abonelik gibi dış dünyayla etkileşim. Effect, render **ekrana uygulandıktan sonra** çalışır.

```tsx
useEffect(() => {
  // yan etki
  return () => {
    // temizlik (cleanup) — opsiyonel
  };
}, [bağımlılıklar]);
```

### Bağımlılık dizisinin üç hali

| Yazım                            | Ne zaman çalışır                              |
| -------------------------------- | --------------------------------------------- |
| `useEffect(() => {...})`         | **Her** render'dan sonra (nadiren istenir)    |
| `useEffect(() => {...}, [])`     | Yalnızca ilk mount'ta                         |
| `useEffect(() => {...}, [id])`   | İlk mount'ta ve `id` değiştiğinde             |

### Cleanup (temizlik)

Effect bir şey **başlatıyorsa**, cleanup onu **durdurmalıdır**. Cleanup çalışma anları:
- Component ekrandan kalkınca
- Effect yeniden çalışmadan hemen önce

```tsx
useEffect(() => {
  const id = setInterval(() => {
    setSeconds(s => s + 1); // fonksiyonel güncelleme
  }, 1000);

  return () => clearInterval(id); // temizlik
}, []);
```

Cleanup yazılmazsa: bellek sızıntısı ve ekrandan çıkıldıktan sonra çalışmaya devam eden işlemler.

### Veri çekme örneği

```tsx
type User = { id: number; name: string; email: string };

function UserDetail({ userId }: { userId: number }) {
  const [user, setUser] = useState<User | null>(null);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function load() {
      setLoading(true);
      setError(null);
      try {
        const res = await fetch(`https://jsonplaceholder.typicode.com/users/${userId}`, {
          signal: controller.signal,
        });
        if (!res.ok) throw new Error("Kullanıcı bulunamadı");
        setUser(await res.json());
      } catch (e) {
        if (!controller.signal.aborted) setError((e as Error).message);
      } finally {
        if (!controller.signal.aborted) setLoading(false);
      }
    }

    load();
    return () => controller.abort(); // userId değişirse eski isteği iptal et
  }, [userId]);

  if (loading) return <ActivityIndicator />;
  if (error) return <Text>Hata: {error}</Text>;
  return <Text>{user?.name} — {user?.email}</Text>;
}
```

- Effect fonksiyonu `async` **olamaz**; içeride async fonksiyon tanımlanıp çağrılır.
- `AbortController` → **race condition**'ı engeller (eski cevabın yeninin üstüne yazması).
- Gerçek projelerde veri çekme için genelde **TanStack Query** kullanılır (Konu 11).

### Strict Mode'da iki kez çalışma

Geliştirme modunda React effect'leri **mount → unmount → mount** şeklinde iki kez çalıştırır. Amacı eksik cleanup'ları yakalamaktır. Production'da olmaz.

### Sık yapılan hatalar

```tsx
// ❌ Sonsuz döngü: effect state değiştiriyor, dizi yok
useEffect(() => { setCount(count + 1); });

// ❌ Eksik bağımlılık: "query" kullanılıyor ama dizide yok
useEffect(() => { search(query); }, []);

// ❌ Her render'da yeni obje → effect her seferinde çalışır
const options = { limit: 10 };
useEffect(() => { load(options); }, [options]);
```

> ESLint `react-hooks/exhaustive-deps` kuralı bunları yakalar (`npx expo lint`). **Uyarılar ciddiye alınmalı.**

### Effect'e ihtiyaç olmayabilir

```tsx
// ❌ Gereksiz effect
const [fullName, setFullName] = useState("");
useEffect(() => { setFullName(`${first} ${last}`); }, [first, last]);

// ✅ Render'da hesapla
const fullName = `${first} ${last}`;
```

```tsx
// ❌ Kullanıcı eylemine effect ile tepki
useEffect(() => { if (submitted) sendForm(); }, [submitted]);

// ✅ Event handler'da yap
const handleSubmit = () => sendForm();
```

| Durum                               | Nereye ait?        |
| ----------------------------------- | ------------------ |
| Hesaplanabilen değer                | Render             |
| Kullanıcı eylemiyle olan iş         | Event handler      |
| Dış sistemle senkronizasyon         | **useEffect**      |

> 🌐 **React'te:** useEffect'in tamamı (bağımlılıklar, cleanup, Strict Mode, AbortController, "effect'e ihtiyacın olmayabilir") birebir aynı.

---

## 7.7 RN'e Özgü: Ekran Odağı ve Uygulama Durumu ⭐

### Ekranlar unmount olmaz → `useFocusEffect`

- Web'de başka sayfaya gidince eski sayfa genelde **unmount** olur.
- Mobilde stack navigasyonda yeni ekran açılınca **alttaki ekran bellekte kalır.**
- Geri dönüldüğünde `useEffect(..., [])` **tekrar çalışmaz.**

"Ekran her göründüğünde çalış" için:

```tsx
import { useCallback } from "react";
import { useFocusEffect } from "expo-router";

useFocusEffect(
  useCallback(() => {
    loadNotifications(); // ekran odaklandığında
    return () => {
      // ekrandan ayrılınca
    };
  }, [])
);
```

### Uygulama arka plana gidince: `AppState`

```tsx
import { AppState } from "react-native";

useEffect(() => {
  const sub = AppState.addEventListener("change", state => {
    // "active" | "background" | "inactive"
    if (state === "active") refreshData();
  });
  return () => sub.remove();
}, []);
```

### Klavye: `Keyboard`

```tsx
import { Keyboard } from "react-native";

useEffect(() => {
  const show = Keyboard.addListener("keyboardDidShow", () => setKeyboardOpen(true));
  const hide = Keyboard.addListener("keyboardDidHide", () => setKeyboardOpen(false));
  return () => {
    show.remove();
    hide.remove();
  };
}, []);
```

### Android geri tuşu: `BackHandler`

```tsx
import { BackHandler } from "react-native";

useEffect(() => {
  const sub = BackHandler.addEventListener("hardwareBackPress", () => {
    if (hasUnsavedChanges) {
      askToDiscard();
      return true; // true = varsayılan geri davranışını engelle
    }
    return false;
  });
  return () => sub.remove();
}, [hasUnsavedChanges]);
```

> **Ortak kalıp:** Effect'te **abone ol** → cleanup'ta **`.remove()`**.

> 🌐 **React'te:** Kalıp aynı, olaylar farklı:
> | React Native       | Web karşılığı                                   |
> | ------------------ | ----------------------------------------------- |
> | `useFocusEffect`   | Yok (sayfa geçişinde unmount olur)              |
> | `AppState`         | `document` üzerinde `visibilitychange`          |
> | `Keyboard`         | Yok                                             |
> | `BackHandler`      | Tarayıcı geri / `popstate`                      |

---

## 7.8 useRef

### 1) Component'e erişmek

```tsx
import { useRef } from "react";
import { TextInput } from "react-native";

function LoginForm() {
  const passwordRef = useRef<TextInput>(null);

  return (
    <>
      <TextInput
        placeholder="E-posta"
        returnKeyType="next"
        onSubmitEditing={() => passwordRef.current?.focus()} // Enter → şifreye geç
      />
      <TextInput ref={passwordRef} placeholder="Şifre" secureTextEntry />
    </>
  );
}
```

Diğer örnekler:
- `scrollRef.current?.scrollTo({ y: 0 })` → başa dön
- `inputRef.current?.blur()` → klavyeyi kapat

> 📌 **Sürüm notu:** React Native 0.88 / Expo SDK 58 ile **Strict TypeScript API** varsayılan oldu. Ref'ler instance tipleriyle yazılır:
> - SDK 57: `useRef<TextInput>(null)`
> - SDK 58: `useRef<TextInputInstance>(null)` (`ViewInstance` vb.)
>
> Mantık aynı, yalnızca tip adı değişir.

### 2) Render tetiklemeyen, hatırlanan değer

```tsx
const timerRef = useRef<ReturnType<typeof setTimeout> | null>(null);
const renderCount = useRef(0);

renderCount.current += 1; // değişir ama yeniden render ETMEZ
```

### state vs ref

|                                          | useState | useRef |
| ---------------------------------------- | :------: | :----: |
| Render'lar arası hatırlanır              | ✅       | ✅     |
| Değişince yeniden render                 | ✅       | ❌     |
| Ekranda gösterilecek veri                | ✅       | ❌     |
| Zamanlayıcı ID, önceki değer, component referansı | ❌ | ✅ |

> ⚠️ `ref.current` render sırasında okunup ekrana basılmamalı; değişince ekran güncellenmez.

> 🌐 **React'te:** Aynı hook, aynı iki kullanım. Web'de ref bir **DOM elemanını** (`HTMLInputElement`), RN'de bir **native component örneğini** tutar.

---

## 7.9 useMemo, useCallback, memo

> ⚠️ Bunlar **optimizasyon araçlarıdır**; performans sorunu görülmedikçe gerekmez.

```tsx
// useMemo → pahalı HESAPLAMANIN sonucunu hatırla
const sorted = useMemo(
  () => [...products].sort((a, b) => a.price - b.price),
  [products]
);

// useCallback → FONKSİYONUN referansını hatırla
const handleDelete = useCallback((id: string) => {
  setTodos(prev => prev.filter(t => t.id !== id));
}, []);

// memo → props değişmediyse component'i yeniden render ETME
const TodoItem = memo(function TodoItem({ todo, onDelete }: Props) {
  /* ... */
});
```

### Neden birlikte kullanılırlar?

Her render'da `const handleDelete = () => ...` **yeni bir fonksiyon** yaratır → `memo`'lu çocuk "props değişti" sanıp yine render olur. `useCallback` referansı sabitler, `memo` işe yarar hale gelir.

### React Compiler

- Hatırlama (memoization) işlerini derleme sırasında **otomatik** yapar.
- Etkin olduğunda `useMemo` / `useCallback` / `memo` elle yazma ihtiyacı büyük ölçüde kalkar.
- Expo'da `app.json` → `experiments.reactCompiler` ayarı ile açılır.
- Mevcut kodların çoğunda bu hook'lar olduğu için **okuyabilmek** yine de şarttır.

> 🌐 **React'te:** Birebir aynı (React Compiler dahil). RN'de uzun listelerde (FlatList) bu optimizasyonlar daha sık önem kazanır (Konu 8).

---

## 7.10 useReducer

Karmaşık güncelleme mantığını tek fonksiyonda toplamak için:

```tsx
type Action =
  | { type: "add"; title: string }
  | { type: "toggle"; id: string }
  | { type: "delete"; id: string };

function todosReducer(state: Todo[], action: Action): Todo[] {
  switch (action.type) {
    case "add":
      return [...state, { id: Date.now().toString(), title: action.title, done: false }];
    case "toggle":
      return state.map(t => (t.id === action.id ? { ...t, done: !t.done } : t));
    case "delete":
      return state.filter(t => t.id !== action.id);
  }
}

const [todos, dispatch] = useReducer(todosReducer, []);
dispatch({ type: "add", title: "Süt al" });
```

**Avantajları:** Tüm değişiklikler tek yerde, test etmesi kolay.

> 🌐 **React'te:** Birebir aynı (Redux'ın temel fikri de budur).

---

## 7.11 Custom Hook ⭐

Tekrarlanan state + effect mantığı, adı **`use`** ile başlayan bir fonksiyona çıkarılır.

### useToggle

```tsx
// hooks/useToggle.ts
import { useState, useCallback } from "react";

export function useToggle(initial = false) {
  const [value, setValue] = useState(initial);
  const toggle = useCallback(() => setValue(v => !v), []);
  return [value, toggle] as const;
}

// Kullanım
const [isOpen, toggleOpen] = useToggle();
```

### useDebounce

Kullanıcı yazmayı bırakınca değer güncellenir (arama kutuları için):

```tsx
// hooks/useDebounce.ts
import { useEffect, useState } from "react";

export function useDebounce<T>(value: T, delay = 400) {
  const [debounced, setDebounced] = useState(value);

  useEffect(() => {
    const id = setTimeout(() => setDebounced(value), delay);
    return () => clearTimeout(id);
  }, [value, delay]);

  return debounced;
}

// Kullanım
const [query, setQuery] = useState("");
const debouncedQuery = useDebounce(query);

useEffect(() => {
  if (debouncedQuery) search(debouncedQuery);
}, [debouncedQuery]);
```

> **Önemli:** Custom hook **state paylaşmaz**, **mantık paylaşır.** İki component aynı hook'u kullanırsa her birinin kendi bağımsız state'i olur.

> 🌐 **React'te:** Birebir aynı. DOM / `window` kullanmayan web hook'ları RN'de olduğu gibi çalışır.

---

## 7.12 Hook Kuralları

1. **Yalnızca en üst seviyede çağrılır.** `if`, `for`, iç fonksiyon veya erken `return` sonrası çağrılmaz.
2. **Yalnızca React fonksiyonlarında çağrılır:** component'ler ve custom hook'lar.

```tsx
// ❌ Koşul içinde hook
if (isLoggedIn) {
  const [name, setName] = useState("");
}

// ❌ Erken return'den sonra hook
if (!user) return null;
const [x, setX] = useState(0);

// ✅
const [name, setName] = useState("");
if (!user) return null;
```

**Neden?** React hook'ları **çağrılma sırasına** göre eşleştirir. Sıra değişirse state'ler karışır.

> ESLint `react-hooks/rules-of-hooks` kuralı bunu yakalar.

> 🌐 **React'te:** Birebir aynı.

---

## 7.13 RN'e Özgü Hook'lar

| Hook                  | Kaynak                          | Görevi                      |
| --------------------- | ------------------------------- | --------------------------- |
| `useWindowDimensions` | `react-native`                  | Ekran boyutu                |
| `useColorScheme`      | `react-native`                  | Açık / koyu tema            |
| `useSafeAreaInsets`   | `react-native-safe-area-context`| Çentik boşlukları           |
| `useFonts`            | `expo-font`                     | Font yükleme                |
| `useFocusEffect`      | `expo-router`                   | Ekran odaklanınca çalışma   |

Hepsi aynı hook kurallarına uyar.

---

## 7.14 Örnek: Odaklanma Sayacı + Yapılacaklar

```tsx
import { useState, useEffect, useRef } from "react";
import { View, Text, TextInput, Pressable, ScrollView, StyleSheet } from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";

type Todo = { id: string; title: string; done: boolean };

// --- Custom hook: geri sayım ---
function useCountdown(initialSeconds: number) {
  const [seconds, setSeconds] = useState(initialSeconds);
  const [running, setRunning] = useState(false);

  useEffect(() => {
    if (!running) return;
    const id = setInterval(() => {
      setSeconds(s => {
        if (s <= 1) {
          setRunning(false);
          return 0;
        }
        return s - 1;
      });
    }, 1000);
    return () => clearInterval(id); // cleanup
  }, [running]);

  const reset = () => {
    setRunning(false);
    setSeconds(initialSeconds);
  };

  return {
    seconds,
    running,
    start: () => setRunning(true),
    pause: () => setRunning(false),
    reset,
  };
}

export default function FocusScreen() {
  const timer = useCountdown(25 * 60);
  const [todos, setTodos] = useState<Todo[]>([]);
  const [text, setText] = useState("");
  const inputRef = useRef<TextInput>(null); // SDK 58'de: TextInputInstance

  // Türetilmiş değerler (state değil!)
  const doneCount = todos.filter(t => t.done).length;
  const minutes = String(Math.floor(timer.seconds / 60)).padStart(2, "0");
  const secs = String(timer.seconds % 60).padStart(2, "0");

  const addTodo = () => {
    const title = text.trim();
    if (!title) return;
    setTodos(prev => [...prev, { id: Date.now().toString(), title, done: false }]);
    setText("");
    inputRef.current?.focus(); // eklemeden sonra input'ta kal
  };

  const toggleTodo = (id: string) =>
    setTodos(prev => prev.map(t => (t.id === id ? { ...t, done: !t.done } : t)));

  const deleteTodo = (id: string) =>
    setTodos(prev => prev.filter(t => t.id !== id));

  return (
    <SafeAreaView style={styles.screen}>
      <ScrollView contentContainerStyle={styles.container} keyboardShouldPersistTaps="handled">
        {/* Zamanlayıcı */}
        <View style={styles.timerCard}>
          <Text style={styles.timer}>{minutes}:{secs}</Text>
          <View style={styles.row}>
            <Pressable style={styles.btn} onPress={timer.running ? timer.pause : timer.start}>
              <Text style={styles.btnText}>{timer.running ? "Duraklat" : "Başlat"}</Text>
            </Pressable>
            <Pressable style={[styles.btn, styles.btnGhost]} onPress={timer.reset}>
              <Text style={[styles.btnText, { color: "#2563eb" }]}>Sıfırla</Text>
            </Pressable>
          </View>
        </View>

        {/* Görev ekleme */}
        <View style={styles.row}>
          <TextInput
            ref={inputRef}
            value={text}
            onChangeText={setText}
            onSubmitEditing={addTodo}
            returnKeyType="done"
            placeholder="Bu oturumda ne yapacaksın?"
            style={styles.input}
          />
          <Pressable style={styles.btn} onPress={addTodo}>
            <Text style={styles.btnText}>Ekle</Text>
          </Pressable>
        </View>

        {todos.length > 0 && (
          <Text style={styles.summary}>{doneCount} / {todos.length} tamamlandı</Text>
        )}

        {todos.map(todo => (
          <View key={todo.id} style={styles.todo}>
            <Pressable style={{ flex: 1 }} onPress={() => toggleTodo(todo.id)}>
              <Text style={[styles.todoText, todo.done && styles.done]}>
                {todo.done ? "✅" : "⬜"} {todo.title}
              </Text>
            </Pressable>
            <Pressable onPress={() => deleteTodo(todo.id)} hitSlop={10} accessibilityLabel="Sil">
              <Text>🗑️</Text>
            </Pressable>
          </View>
        ))}
      </ScrollView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, backgroundColor: "#f3f4f6" },
  container: { padding: 16, gap: 12 },
  timerCard: { backgroundColor: "white", borderRadius: 16, padding: 24, alignItems: "center", gap: 16 },
  timer: { fontSize: 64, fontWeight: "200", fontVariant: ["tabular-nums"] },
  row: { flexDirection: "row", gap: 8, alignItems: "center" },
  btn: { backgroundColor: "#2563eb", paddingVertical: 12, paddingHorizontal: 18, borderRadius: 10 },
  btnGhost: { backgroundColor: "transparent", borderWidth: 1, borderColor: "#2563eb" },
  btnText: { color: "white", fontWeight: "600" },
  input: { flex: 1, backgroundColor: "white", borderRadius: 10, padding: 12, borderWidth: 1, borderColor: "#e5e7eb" },
  summary: { color: "#6b7280" },
  todo: { flexDirection: "row", alignItems: "center", backgroundColor: "white", padding: 14, borderRadius: 10 },
  todoText: { fontSize: 16 },
  done: { textDecorationLine: "line-through", color: "#9ca3af" },
});
```

### Örnekte kullanılan kavramlar

| Kavram                        | Nerede                                  |
| ----------------------------- | --------------------------------------- |
| `useState` (basit + dizi)     | `text`, `todos`, `seconds`, `running`   |
| Fonksiyonel güncelleme        | `setSeconds(s => ...)`, `setTodos(prev => ...)` |
| Cleanup'lı `useEffect`        | `setInterval` / `clearInterval`         |
| Custom hook                   | `useCountdown`                          |
| `useRef` ile odak             | `inputRef.current?.focus()`             |
| Türetilmiş değer              | `doneCount`, `minutes`, `secs`          |

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Tamamen ortak olanlar (konunun ~%90'ı)

- `useState`, snapshot davranışı, fonksiyonel güncelleme, immutability, lazy init
- Render döngüsü ve batching
- Lifting state up, türetilmiş değer ilkesi
- `useEffect`: bağımlılıklar, cleanup, Strict Mode, AbortController, "effect'e ihtiyacın olmayabilir"
- `useRef`'in iki kullanımı
- `useMemo`, `useCallback`, `memo`, React Compiler
- `useReducer`, custom hook'lar, hook kuralları ve ESLint kuralları

### ⚖️ Farklı olanlar

| Konu                          | React (Web)                              | React Native                                              |
| ----------------------------- | ---------------------------------------- | --------------------------------------------------------- |
| **Sayfadan çıkınca**          | Sayfa genelde unmount olur               | Stack'te alttaki ekran **mount kalır**                    |
| **"Sayfa göründüğünde"**      | `useEffect(..., [])` yeterli             | `useFocusEffect` gerekir                                  |
| **Arka plana gitme**          | `visibilitychange`                       | `AppState`                                                |
| **Klavye olayları**           | Yok                                      | `Keyboard.addListener`                                    |
| **Geri tuşu**                 | Tarayıcı geri / `popstate`               | `BackHandler` (Android)                                   |
| **Ref neyi tutar**            | DOM elemanı (`HTMLInputElement`)         | Native component örneği (`TextInput`)                     |
| **Dinleyici ekleme/kaldırma** | `addEventListener` / `removeEventListener` | `X.addEventListener(...)` → `sub.remove()`              |
| **Optimizasyon ihtiyacı**     | Genelde daha az                          | Uzun listelerde daha sık                                  |

### Aynı effect'in iki hali

```tsx
// React (Web) — sekme tekrar görünür olunca yenile
useEffect(() => {
  const onVisible = () => {
    if (document.visibilityState === "visible") refreshData();
  };
  document.addEventListener("visibilitychange", onVisible);
  return () => document.removeEventListener("visibilitychange", onVisible);
}, []);

// React Native — uygulama ön plana gelince yenile
useEffect(() => {
  const sub = AppState.addEventListener("change", state => {
    if (state === "active") refreshData();
  });
  return () => sub.remove();
}, []);
```

---

## Özet

- **State** = render'lar arası hatırlanan, değişince ekranı güncelleyen veri.
- State bir **snapshot**'tır; eskisine bağlı güncellemelerde **`prev => ...`** kullanılır.
- Obje/dizi state'i **immutable** güncellenir (spread, `map`, `filter`).
- Hesaplanabilen değer **state'e konmaz** (derived state).
- **useEffect** yalnızca dış sistemle senkronizasyon içindir; başlatılan her şey **cleanup**'ta durdurulur.
- RN'de ekranlar unmount olmayabilir → **`useFocusEffect`**; uygulama durumu → **`AppState`**; klavye → **`Keyboard`**; Android geri → **`BackHandler`**.
- **useRef** → component erişimi (focus, scrollTo) ve render tetiklemeyen değerler.
- **useMemo / useCallback / memo** → optimizasyon; React Compiler bunları otomatikleştirir.
- **useReducer** → karmaşık güncelleme mantığı; **custom hook** → mantık paylaşımı.
- **Hook kuralları:** en üst seviyede ve yalnızca React fonksiyonlarında.

---

**Önceki konu:** [06 - Stil ve Flexbox](./06-stil-flexbox.md) | **Sonraki konu:** [08 - Listeler: FlatList ve SectionList](./08-listeler.md)
