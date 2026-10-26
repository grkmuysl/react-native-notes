# 04 - React Temelleri: Component, JSX, Props

> Bu konudaki bilgilerin büyük çoğunluğu React (web) ile **birebir aynıdır**. Her bölümde 🌐 **React'te** notuyla web karşılığı belirtilmiştir.

## İçindekiler

- [4.1 Component Nedir?](#41-component-nedir)
- [4.2 Component Ağacı (Composition)](#42-component-ağacı-composition)
- [4.3 JSX](#43-jsx)
- [4.4 Props](#44-props)
- [4.5 children Prop'u](#45-children-propu)
- [4.6 Fonksiyon Prop'ları: Alttan Üste İletişim](#46-fonksiyon-propları-alttan-üste-iletişim)
- [4.7 Liste Render ve key](#47-liste-render-ve-key)
- [4.8 Koşullu Render](#48-koşullu-render)
- [4.9 Component'ler Saf (Pure) Olmalı](#49-componentler-saf-pure-olmalı)
- [4.10 Dosya Organizasyonu](#410-dosya-organizasyonu)
- [4.11 Örnek: Profil Kartı](#411-örnek-profil-kartı)
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

## 4.1 Component Nedir?

Component, **arayüzün yeniden kullanılabilir bir parçasıdır.**
Teknik tanım: **JSX döndüren bir JavaScript fonksiyonu.**

```tsx
import { Text } from "react-native";

function Greeting() {
  return <Text>Merhaba!</Text>;
}

// Kullanım
<Greeting />
```

### Kurallar

- İsim **büyük harfle** başlar (PascalCase): `Greeting`, `UserCard`. Küçük harfle başlarsa React onu yerleşik bir etiket sanar.
- Bir component **içinde** başka bir component **tanımlanmaz** (her render'da yeniden yaratılır, state kaybolur).

```tsx
// ❌ Yanlış
function Screen() {
  function Header() { return <Text>Başlık</Text>; }
  return <Header />;
}

// ✅ Doğru
function Header() { return <Text>Başlık</Text>; }
function Screen() { return <Header />; }
```

> 🌐 **React'te:** Birebir aynı. Tek fark döndürülen elemanlar (`<Text>` yerine `<h1>`, `<p>` vb.).

---

## 4.2 Component Ağacı (Composition)

Uygulama, component'lerin iç içe geçmesiyle oluşan bir **ağaçtır**:

```
App
├── Header
│   └── Avatar
├── TodoList
│   ├── TodoItem
│   ├── TodoItem
│   └── TodoItem
└── AddButton
```

**Ne zaman bölmeli?**
- Bir parça **tekrar kullanılıyorsa**
- Component **çok uzadıysa** (~150+ satır)
- Bir parçanın **tek ve net bir görevi** varsa

> 🌐 **React'te:** Aynı düşünce, aynı ağaç yapısı.

---

## 4.3 JSX

JSX, JavaScript içinde HTML benzeri yazım sağlayan bir **sözdizimidir**. Derleme sırasında normal fonksiyon çağrılarına çevrilir:

```tsx
// Yazılan
<Text style={styles.title}>Merhaba</Text>

// Derlenmiş hali (kabaca)
jsx(Text, { style: styles.title, children: "Merhaba" })
```

### JSX Kuralları

**1. Tek kök eleman döndürülür.** Ekstra kapsayıcı istenmiyorsa **Fragment** (`<>...</>`):

```tsx
// ❌ İki kök
return (
  <Text>Başlık</Text>
  <Text>Alt başlık</Text>
);

// ✅ Fragment
return (
  <>
    <Text>Başlık</Text>
    <Text>Alt başlık</Text>
  </>
);
```

**2. Her etiket kapatılmalıdır:** `<Image source={...} />`

**3. `{ }` içine JavaScript ifadesi yazılır:**

```tsx
<Text>{name.toUpperCase()}</Text>
<Text>{2 + 3}</Text>
<Text>{isOnline ? "Çevrimiçi" : "Çevrimdışı"}</Text>
```

Yalnızca **ifade** (değer üreten) yazılır; `if`, `for` gibi **deyimler** yazılamaz.

**4. Özellikler camelCase'dir:** `onPress`, `numberOfLines`, `backgroundColor`

**5. Stil bir objedir** (dıştaki `{}` JS'i, içteki `{}` objeyi belirtir):

```tsx
<View style={{ padding: 16, backgroundColor: "white" }} />
```

**6. Yorum satırı:**

```tsx
{/* Bu bir yorum */}
```

> 🌐 **React'te:** Kurallar aynı. Web'e özgü farklar:
> - Web'de `className` + CSS kullanılır. **RN'de `className` yoktur**, stil `style` prop'u ile verilir (NativeWind gibi kütüphaneler hariç).
> - Web'de `<div>Merhaba</div>` geçerlidir; **RN'de metin her zaman `<Text>` içinde olmalıdır.**
> - Web'de stil değerleri birimlidir (`"16px"`); RN'de birimsiz sayıdır (`16`).

---

## 4.4 Props

Props, **üst component'in alt component'e verdiği parametrelerdir.** Aynı component, farklı props ile farklı sonuç üretir.

```tsx
type GreetingProps = {
  name: string;
  age: number;
};

function Greeting({ name, age }: GreetingProps) {
  return <Text>Merhaba {name}, {age} yaşındasın.</Text>;
}

<Greeting name="Ali" age={30} />
<Greeting name="Ayşe" age={25} />
```

### Props'a değer verme yolları

```tsx
<UserCard
  name="Ali"                    // string: tırnakla
  age={30}                      // number: süslü parantezle
  isAdmin={true}                // boolean
  isOnline                      // yalnızca ad = true
  tags={["react", "rn"]}        // dizi
  address={{ city: "Hatay" }}   // obje
  onPress={() => alert("Tık")}  // fonksiyon
/>
```

> ⚠️ `age="30"` yazılırsa değer string olur, sayı değil.

### Varsayılan değerler

```tsx
type ButtonProps = {
  title: string;
  variant?: "primary" | "secondary"; // opsiyonel
};

function MyButton({ title, variant = "primary" }: ButtonProps) { /* ... */ }
```

### Props salt okunurdur (read-only)

Component kendisine gelen props'u **asla değiştirmez**. Değişmesi gereken veri **state**'tir.

| | Props | State |
| --- | --- | --- |
| **Nereden gelir?** | Üst component'ten | Component'in kendi içinden |
| **Kim değiştirir?** | Yalnızca üst component | Component'in kendisi |
| **Benzetme** | Fonksiyon parametresi | Fonksiyonun hafızası |

> 🌐 **React'te:** Props sistemi, tipleme, varsayılan değerler ve salt okunurluk birebir aynı.

---

## 4.5 `children` Prop'u

Açılış ve kapanış etiketleri **arasına** yazılan her şey otomatik olarak `children` prop'una gelir. **Kapsayıcı (wrapper)** component'ler bununla yapılır.

```tsx
import { View, StyleSheet } from "react-native";
import type { ReactNode } from "react";

type CardProps = {
  children: ReactNode; // her türlü JSX gelebilir
};

function Card({ children }: CardProps) {
  return <View style={styles.card}>{children}</View>;
}

// Kullanım
<Card>
  <Text>Başlık</Text>
  <Text>İçerik burada</Text>
</Card>

const styles = StyleSheet.create({
  card: {
    padding: 16,
    borderRadius: 12,
    backgroundColor: "white",
  },
});
```

Kullanım alanları: `Card`, `Screen`, `Section` gibi tasarım tutarlılığı sağlayan component'ler.

> 🌐 **React'te:** Birebir aynı (`ReactNode` tipi dahil). Web'de `<div className="card">{children}</div>` yazılır.

---

## 4.6 Fonksiyon Prop'ları: Alttan Üste İletişim

React'te veri **yukarıdan aşağı** akar (**one-way data flow**). Alt component'in üste haber vermesi için: **üst component bir fonksiyonu prop olarak verir, alt component onu çağırır.**

```tsx
type MyButtonProps = {
  title: string;
  onPress: () => void;
};

function MyButton({ title, onPress }: MyButtonProps) {
  return (
    <Pressable onPress={onPress}>
      <Text>{title}</Text>
    </Pressable>
  );
}

// Üst component
function Screen() {
  const handleSave = () => {
    console.log("Kaydedildi!");
  };

  return <MyButton title="Kaydet" onPress={handleSave} />;
}
```

```
Screen  ── title, onPress ──▶  MyButton
   ▲                               │
   └──────── onPress() çağrısı ────┘
```

### İsimlendirme geleneği

| Nerede | Kalıp | Örnek |
| --- | --- | --- |
| Prop adı | `onXxx` | `onPress`, `onDelete`, `onChange` |
| Üstteki fonksiyon | `handleXxx` | `handlePress`, `handleDelete` |

### Parametreli örnek

```tsx
type TodoItemProps = {
  id: number;
  title: string;
  onDelete: (id: number) => void;
};

function TodoItem({ id, title, onDelete }: TodoItemProps) {
  return (
    <Pressable onPress={() => onDelete(id)}>
      <Text>{title} 🗑️</Text>
    </Pressable>
  );
}
```

> 🌐 **React'te:** Birebir aynı mantık. Yalnızca event adı farklı: `onClick` ↔ `onPress`.

---

## 4.7 Liste Render ve `key`

```tsx
const fruits = [
  { id: "1", name: "Elma" },
  { id: "2", name: "Armut" },
  { id: "3", name: "Kiraz" },
];

function FruitList() {
  return (
    <View>
      {fruits.map(fruit => (
        <Text key={fruit.id}>{fruit.name}</Text>
      ))}
    </View>
  );
}
```

### `key` neden zorunlu?

Liste değiştiğinde (ekleme, silme, sıralama) React hangi elemanın hangisi olduğunu `key` ile takip eder ve yalnızca değişeni günceller.

### Kurallar

- `key` kardeşler arasında **benzersiz** ve **sabit** olmalı → veritabanı `id`'si idealdir.
- Dizi `index`'i key yapılmamalı (sıralama/silme olan listelerde hataya yol açar). Yalnızca sabit listelerde son çare.
- `key`, component'e prop olarak **ulaşmaz**; React'in kendi kullanımı içindir.

> 📌 Uzun listeler için `map` yerine **`FlatList`** kullanılır (Konu 8). FlatList yalnızca ekranda görünen elemanları çizer.

> 🌐 **React'te:** `map` + `key` aynı. Web'de `FlatList` yoktur; uzun listeler için `react-window` gibi kütüphaneler kullanılır.

---

## 4.8 Koşullu Render

`null` döndürmek **"hiçbir şey çizme"** demektir:

```tsx
function Badge({ count }: { count: number }) {
  if (count === 0) return null; // early return

  return <Text>{count > 99 ? "99+" : count}</Text>;
}
```

- JSX **dışında** (component gövdesinde) normal `if` kullanılabilir.
- JSX **içinde** ternary ve `&&` kullanılır.

> 🌐 **React'te:** Birebir aynı. Hatırlatma: `{count && ...}` web'de ekrana "0" basar, **RN'de uygulama çöker.**

---

## 4.9 Component'ler Saf (Pure) Olmalı

**Aynı props → aynı sonuç.** Render sırasında dışarıdaki hiçbir şey değiştirilmez.

```tsx
let counter = 0;

// ❌ Saf değil: render sırasında dış değişkeni değiştiriyor
function Bad() {
  counter++;
  return <Text>{counter}</Text>;
}
```

### Neden önemli?

- React bir component'i **ne zaman ve kaç kez** render edeceğine kendisi karar verir.
- Geliştirme modunda (**Strict Mode**) hataları yakalamak için bilerek **iki kez** render edebilir.
- Yan etkiler (API isteği, zamanlayıcı vb.) render'da değil, **event handler**'larda veya **`useEffect`**'te yapılır (Konu 7).

### Component ne zaman yeniden render olur?

- Kendi **state'i** değiştiğinde
- **Üst component'i** render olduğunda

> 🌐 **React'te:** Birebir aynı kurallar.

---

## 4.10 Dosya Organizasyonu

```
app/
└── index.tsx       → ekran (Expo Router, default export)
components/
├── Card.tsx
├── MyButton.tsx
└── TodoItem.tsx
```

```tsx
// components/MyButton.tsx
export default function MyButton(/* ... */) { /* ... */ }

// app/index.tsx
import MyButton from "@/components/MyButton";
```

**`@/`** → Expo şablonunda tanımlı **path alias**; proje kök dizinini gösterir. `../../components/...` karmaşasını önler.

> 🌐 **React'te:** Aynı organizasyon. Vite / Next.js projelerinde de `@/` alias'ı yaygındır.

---

## 4.11 Örnek: Profil Kartı

Konudaki tüm kavramları (component, props, children, fonksiyon prop'u, liste + key, koşullu render, TypeScript) bir arada kullanan örnek:

```tsx
import { View, Text, Pressable, StyleSheet } from "react-native";
import type { ReactNode } from "react";

// --- Tipler ---
type User = {
  id: string;
  name: string;
  role: string;
  skills: string[];
  isOnline: boolean;
};

// --- Kapsayıcı component (children) ---
function Card({ children }: { children: ReactNode }) {
  return <View style={styles.card}>{children}</View>;
}

// --- Fonksiyon prop'lu buton ---
type ActionButtonProps = {
  title: string;
  onPress: () => void;
};

function ActionButton({ title, onPress }: ActionButtonProps) {
  return (
    <Pressable style={styles.button} onPress={onPress}>
      <Text style={styles.buttonText}>{title}</Text>
    </Pressable>
  );
}

// --- Profil kartı (props + liste + koşullu render) ---
type ProfileCardProps = {
  user: User;
  onFollow: (id: string) => void;
};

function ProfileCard({ user, onFollow }: ProfileCardProps) {
  return (
    <Card>
      <Text style={styles.name}>
        {user.name} {user.isOnline && "🟢"}
      </Text>
      <Text style={styles.role}>{user.role}</Text>

      <View style={styles.skills}>
        {user.skills.map(skill => (
          <Text key={skill} style={styles.skill}>
            {skill}
          </Text>
        ))}
      </View>

      <ActionButton title="Takip Et" onPress={() => onFollow(user.id)} />
    </Card>
  );
}

// --- Ekran ---
const users: User[] = [
  { id: "1", name: "Ayşe", role: "Mobil Geliştirici", skills: ["React Native", "TypeScript"], isOnline: true },
  { id: "2", name: "Mehmet", role: "Tasarımcı", skills: ["Figma", "UI/UX"], isOnline: false },
];

export default function Index() {
  const handleFollow = (id: string) => {
    console.log("Takip edildi:", id);
  };

  return (
    <View style={styles.container}>
      {users.map(user => (
        <ProfileCard key={user.id} user={user} onFollow={handleFollow} />
      ))}
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 16, gap: 16, justifyContent: "center", backgroundColor: "#f2f2f2" },
  card: { padding: 16, borderRadius: 12, backgroundColor: "white", gap: 8 },
  name: { fontSize: 20, fontWeight: "bold" },
  role: { color: "gray" },
  skills: { flexDirection: "row", gap: 6 },
  skill: { backgroundColor: "#e8f0fe", paddingHorizontal: 8, paddingVertical: 4, borderRadius: 6 },
  button: { backgroundColor: "#2563eb", padding: 10, borderRadius: 8, alignItems: "center" },
  buttonText: { color: "white", fontWeight: "600" },
});
```

> `console.log` çıktısı, `npx expo start` çalıştırılan **terminalde** görünür.

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Tamamen ortak olanlar

- Component kavramı ve isimlendirme kuralları
- Component ağacı ve composition
- JSX kuralları (tek kök, Fragment, `{}`, kapanış etiketi, camelCase)
- Props (tipleme, varsayılan değer, salt okunurluk)
- `children` ve `ReactNode`
- Fonksiyon prop'larıyla alttan üste iletişim (one-way data flow)
- `map` + `key` ile liste render
- Koşullu render ve `null` döndürme
- Saflık (purity) kuralı ve Strict Mode
- Dosya organizasyonu ve path alias

### ⚖️ Farklı olanlar (yalnızca yapı taşları)

| | React (Web) | React Native |
| --- | --- | --- |
| **Kapsayıcı** | `<div>` | `<View>` |
| **Metin** | `<p>`, `<span>`, `<h1>` veya çıplak metin | Yalnızca `<Text>` |
| **Tıklanabilir** | `<button onClick>` | `<Pressable onPress>` |
| **Stil** | `className` + CSS, birimli (`"16px"`) | `style` + `StyleSheet`, birimsiz (`16`) |
| **Uzun liste** | `map` (veya react-window) | `FlatList` |
| **`{0 && ...}`** | Ekrana "0" yazar | Uygulama çöker |
| **Log çıktısı** | Tarayıcı konsolu | Terminal / DevTools |

### Aynı component'in iki hali

```tsx
// React (Web)
function Card({ children }: { children: ReactNode }) {
  return <div className="card">{children}</div>;
}

function MyButton({ title, onPress }: MyButtonProps) {
  return <button onClick={onPress}>{title}</button>;
}

// React Native
function Card({ children }: { children: ReactNode }) {
  return <View style={styles.card}>{children}</View>;
}

function MyButton({ title, onPress }: MyButtonProps) {
  return (
    <Pressable onPress={onPress}>
      <Text>{title}</Text>
    </Pressable>
  );
}
```

---

## Özet

- **Component** = JSX döndüren fonksiyon; adı büyük harfle başlar.
- **JSX** = okunaklı bir yazım; derlemede fonksiyon çağrısına dönüşür. Tek kök, `{}` içinde ifade.
- **Props** = üstten alta veri; salt okunur. Değişen veri state'tir.
- **children** = etiketler arasındaki içerik; kapsayıcı component'ler için.
- **Fonksiyon prop'ları** = alttan üste iletişim (`onXxx` / `handleXxx`).
- **Listeler** = `map` + benzersiz ve sabit `key`.
- **Koşullu render** = ternary, `&&` (dikkat: `0`), `null` döndürme.
- **Saflık** = aynı props → aynı sonuç; yan etkiler render'da yapılmaz.
- React biliniyorsa bu konu zaten bilinir; değişen yalnızca yapı taşlarıdır.

---

**Önceki konu:** [03 - JS / TS Temelleri](./03-js-ts-temelleri.md) | **Sonraki konu:** [05 - Core Components](./05-core-components.md)
