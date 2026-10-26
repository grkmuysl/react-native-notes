# 03 - React Native İçin JavaScript ve TypeScript Temelleri

> Bu not tam bir JS kursu değildir; React Native yazarken her gün kullanılan özelliklere odaklanır.
> Denemek için: Tarayıcı Console (F12) veya [TypeScript Playground](https://www.typescriptlang.org/play)

## İçindekiler

**JavaScript**
- [3.1 Değişkenler: const ve let](#31-değişkenler-const-ve-let)
- [3.2 Veri Tipleri ve Truthy/Falsy](#32-veri-tipleri-ve-truthyfalsy)
- [3.3 Template Literal](#33-template-literal)
- [3.4 Fonksiyonlar ve Arrow Function](#34-fonksiyonlar-ve-arrow-function)
- [3.5 Objeler ve Diziler](#35-objeler-ve-diziler)
- [3.6 Destructuring](#36-destructuring-)
- [3.7 Spread ve Rest](#37-spread-ve-rest--)
- [3.8 Dizi Metotları](#38-dizi-metotları-)
- [3.9 Koşullu İfadeler](#39-koşullu-ifadeler-)
- [3.10 Modüller: import / export](#310-modüller-import--export)
- [3.11 Asenkron JavaScript](#311-asenkron-javascript-)

**TypeScript**
- [3.12 TypeScript Nedir?](#312-typescript-nedir)
- [3.13 Temel Tipler ve Tip Çıkarımı](#313-temel-tipler-ve-tip-çıkarımı)
- [3.14 type ve interface](#314-type-ve-interface)
- [3.15 Union ve Literal Tipler](#315-union-ve-literal-tipler)
- [3.16 Fonksiyon Tipleri](#316-fonksiyon-tipleri)
- [3.17 Generics (Temel)](#317-generics-temel)
- [3.18 Hepsi Bir Arada: Tipli Component](#318-hepsi-bir-arada-tipli-component)

**Genel**
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet ve Öncelik Sırası](#özet-ve-öncelik-sırası)

---

## 3.1 Değişkenler: `const` ve `let`

```js
const appName = "Notlarım"; // yeniden atanamaz
let count = 0;              // yeniden atanabilir
count = count + 1;

// var kullanılmamalı — eski ve kafa karıştırıcı kapsam kuralları vardır
```

**Kural:** Varsayılan `const`, değer değişecekse `let`.

`const` "değiştirilemez" değil, **"yeniden atanamaz"** demektir:

```js
const user = { name: "Ali" };
user.name = "Veli"; // ✅ çalışır (içerik değişti)
user = {};          // ❌ hata (yeniden atama)
```

---

## 3.2 Veri Tipleri ve Truthy/Falsy

```js
const text = "Merhaba";       // string
const age = 25;               // number (tam sayı/ondalık ayrımı yok)
const isActive = true;        // boolean
const empty = null;           // bilinçli olarak "boş"
let notSet;                   // undefined (değer atanmamış)
const list = [1, 2, 3];       // array
const user = { name: "Ali" }; // object
```

**Falsy değerler:** `false`, `0`, `""`, `null`, `undefined`, `NaN`
Bunların dışındaki her şey **truthy**'dir. (Bkz. 3.9'daki `0` tuzağı)

---

## 3.3 Template Literal

```js
const name = "Ayşe";
const msg = `Merhaba ${name}, ${2 + 3} yeni mesajın var.`;
```

**RN'de:**

```jsx
<Text>{`Toplam: ${total} ₺`}</Text>
```

---

## 3.4 Fonksiyonlar ve Arrow Function

```js
// Klasik fonksiyon
function add(a, b) {
  return a + b;
}

// Arrow function
const add2 = (a, b) => {
  return a + b;
};

// Implicit return: süslü parantez yoksa otomatik return
const add3 = (a, b) => a + b;

// Tek parametrede parantez opsiyonel
const double = n => n * 2;

// Varsayılan parametre
const greet = (name = "Misafir") => `Merhaba ${name}`;

// Obje döndürürken obje parantez içine alınır
const makeUser = name => ({ name, active: true });
```

### ⚠️ Event handler tuzağı

```jsx
onPress={handlePress}            // ✅ fonksiyonu VER (tıklanınca çalışır)
onPress={handlePress()}          // ❌ fonksiyonu ÇAĞIR (render anında çalışır!)
onPress={() => handlePress(id)}  // ✅ parametre geçmek gerektiğinde
```

---

## 3.5 Objeler ve Diziler

```js
const name = "Ali";
const age = 30;

// Shorthand: anahtar ve değişken adı aynıysa
const user = { name, age }; // { name: "Ali", age: 30 }

// Erişim
user.name;      // "Ali"
user["age"];    // 30
const key = "name";
user[key];      // "Ali" (dinamik anahtar)

const fruits = ["elma", "armut"];
fruits[0];      // "elma"
fruits.length;  // 2
```

---

## 3.6 Destructuring ⭐

```js
// Objeden
const user = { name: "Ali", age: 30, city: "Hatay" };
const { name, age } = user;

// Yeniden adlandırma + varsayılan değer
const { city: sehir, country = "TR" } = user;

// Diziden (sıraya göre)
const [first, second] = ["elma", "armut", "kiraz"];
```

### RN'de iki kritik kullanım

```jsx
// 1) useState bir dizi döndürür → dizi destructuring
const [count, setCount] = useState(0);

// 2) Props bir objedir → parametrede obje destructuring
function UserCard({ name, age }) {
  return <Text>{name} - {age}</Text>;
}

// Yukarıdakinin destructuring'siz hali:
function UserCard(props) {
  return <Text>{props.name} - {props.age}</Text>;
}
```

---

## 3.7 Spread ve Rest (`...`) ⭐

**Spread** → aç, yay:

```js
const a = [1, 2];
const b = [...a, 3]; // [1, 2, 3]

const user = { name: "Ali", age: 30 };
const updated = { ...user, age: 31 }; // { name: "Ali", age: 31 }
```

**Rest** → kalanları topla:

```js
const { name, ...others } = user; // others = { age: 30 }
const sum = (...nums) => nums.reduce((t, n) => t + n, 0);
```

### Immutability (değişmezlik)

React'te state **doğrudan değiştirilmez**, yeni bir kopya oluşturulur.

```js
// ❌ Yanlış — React değişikliği fark etmez
todos.push(newTodo);
setTodos(todos);

// ✅ Doğru — yeni dizi
setTodos([...todos, newTodo]);

// ✅ Obje güncelleme
setUser({ ...user, name: "Veli" });
```

**Neden?** React "değişti mi?" sorusunu **referans karşılaştırmasıyla** sorar. Aynı dizi değiştirilirse referans aynı kalır → ekran güncellenmez.

---

## 3.8 Dizi Metotları ⭐

Aşağıdakiler **yeni dizi/değer döndürür**, orijinali bozmaz.

```js
const products = [
  { id: 1, name: "Kalem",  price: 10, inStock: true },
  { id: 2, name: "Defter", price: 45, inStock: false },
  { id: 3, name: "Silgi",  price: 5,  inStock: true },
];
```

| Metot      | Görevi                              | Örnek                                          | Sonuç                        |
| ---------- | ----------------------------------- | ---------------------------------------------- | ---------------------------- |
| `map`      | Her elemanı dönüştür                | `products.map(p => p.name)`                    | `["Kalem","Defter","Silgi"]` |
| `filter`   | Koşulu sağlayanları al              | `products.filter(p => p.inStock)`              | Kalem, Silgi                 |
| `find`     | İlk eşleşeni bul (yoksa `undefined`)| `products.find(p => p.id === 2)`               | Defter                       |
| `some`     | En az biri sağlıyor mu?             | `products.some(p => p.price > 40)`             | `true`                       |
| `every`    | Hepsi sağlıyor mu?                  | `products.every(p => p.inStock)`               | `false`                      |
| `reduce`   | Tek değere indir                    | `products.reduce((t, p) => t + p.price, 0)`    | `60`                         |
| `includes` | Eleman var mı?                      | `["a","b"].includes("a")`                      | `true`                       |

### RN'de her gün kullanılacak kalıplar

```js
// Listeyi ekrana çizmek
products.map(p => <Text key={p.id}>{p.name}</Text>);

// Listeden silme
setTodos(todos.filter(t => t.id !== idToDelete));

// Listede bir elemanı güncelleme
setTodos(todos.map(t => (t.id === id ? { ...t, done: !t.done } : t)));
```

> ⚠️ `push`, `pop`, `splice`, `sort`, `reverse` orijinal diziyi **değiştirir**. State üzerinde doğrudan kullanılmamalı.
> Sıralama için: `[...arr].sort()` veya `arr.toSorted()`

---

## 3.9 Koşullu İfadeler ⭐

```js
// Ternary: koşul ? doğruysa : yanlışsa
const label = isLoggedIn ? "Çıkış" : "Giriş";

// && : soldaki truthy ise sağdakini döndür
isLoading && "Yükleniyor...";

// ?? (nullish coalescing): yalnızca null/undefined ise varsayılan
const username = user.name ?? "Anonim";

// ?. (optional chaining): ara değer null/undefined ise hata verme
const city = user?.address?.city;
```

### JSX içinde kullanım

JSX içinde `if` yazılamaz; bunların yerine ternary ve `&&` kullanılır:

```jsx
{isLoading ? <ActivityIndicator /> : <Text>Hazır</Text>}
{error && <Text>{error}</Text>}
```

### ⚠️ `0` tuzağı

```jsx
// ❌ length 0 ise ifade 0 döner → uygulama çöker
{messages.length && <Text>Yeni mesaj var</Text>}

// ✅ Doğrusu
{messages.length > 0 && <Text>Yeni mesaj var</Text>}
```

Hata mesajı: *"Text strings must be rendered within a `<Text>` component"*

### `||` ile `??` farkı

```js
0 || 10; // 10 (0 falsy)
0 ?? 10; // 0  (yalnızca null/undefined'da devreye girer)
```

---

## 3.10 Modüller: import / export

```js
// utils.js
export const formatPrice = p => `${p.toFixed(2)} ₺`; // named export
export const TAX = 0.2;
export default function Button() { /* ... */ }        // default export (dosya başına 1)
```

```js
// başka bir dosya
import Button from "./utils";                // default: istenen ad verilebilir
import { formatPrice, TAX } from "./utils";  // named: süslü parantez, aynı ad
import { formatPrice as fp } from "./utils"; // yeniden adlandırma
```

**RN'de:**

```js
import { View, Text, StyleSheet } from "react-native";
import { useState } from "react";
```

> Expo Router'da ekran dosyaları **default export** olmak zorundadır.

---

## 3.11 Asenkron JavaScript ⭐

Ağ istekleri, dosya okuma, veri saklama gibi işlemler zaman alır. JS beklemez, bir **Promise** döner.

```js
// async/await (önerilen)
async function getUsers() {
  try {
    const response = await fetch("https://jsonplaceholder.typicode.com/users");
    if (!response.ok) throw new Error("Sunucu hatası");
    const data = await response.json();
    return data;
  } catch (error) {
    console.log("Hata:", error.message);
  } finally {
    console.log("İstek bitti");
  }
}

// .then() zinciri ile aynısı
fetch(url)
  .then(res => res.json())
  .then(data => console.log(data))
  .catch(err => console.log(err));
```

- `await` yalnızca `async` fonksiyon içinde kullanılır.
- `async` fonksiyon her zaman Promise döndürür.
- Paralel istekler: `await Promise.all([getUsers(), getPosts()])`

---

# 🔷 TypeScript

## 3.12 TypeScript Nedir?

**TypeScript = JavaScript + tipler.** Hataları kod çalışmadan, yazarken yakalar. Sonunda düz JS'e dönüştürülür.

```ts
function greet(name: string) {
  return `Merhaba ${name}`;
}
greet(42); // ❌ Editör uyarır: number, string'e atanamaz
```

**Faydaları:**
- Component'e yanlış prop verildiğinde anında uyarı
- Güçlü otomatik tamamlama
- Expo şablonları varsayılan olarak TS kullanır

**Dosya uzantıları:** `.ts` (normal) / `.tsx` (JSX içeren)

---

## 3.13 Temel Tipler ve Tip Çıkarımı

```ts
let title: string = "Merhaba";
let count: number = 0;
let done: boolean = false;
let tags: string[] = ["a", "b"];
let maybe: string | null = null; // union: ya string ya null

// Tip çıkarımı (inference): TS tipi kendisi bulur
let city = "Hatay"; // otomatik string
city = 5;           // ❌ hata
```

**Kural:** TS'in bulabildiği yerde tip yazılmaz. Fonksiyon parametreleri ve dış veriler (API cevapları, props) için yazılır.

---

## 3.14 `type` ve `interface`

```ts
type User = {
  id: number;
  name: string;
  email?: string;           // ? = opsiyonel
  readonly createdAt: Date; // sonradan değiştirilemez
};

interface Product {
  id: number;
  title: string;
  price: number;
}

const u: User = { id: 1, name: "Ali", createdAt: new Date() };
```

İkisi çoğu durumda aynı işi görür. Önemli olan **tutarlılık**. Bu notlarda `type` kullanılacaktır.

---

## 3.15 Union ve Literal Tipler

```ts
type Status = "idle" | "loading" | "success" | "error";

let status: Status = "loading";
status = "bitti"; // ❌ yalnızca 4 değerden biri olabilir
```

Uygulama durumlarını modellemek için kullanışlıdır; yazım hatalarını önler.

---

## 3.16 Fonksiyon Tipleri

```ts
function sum(a: number, b: number): number {
  return a + b;
}

const multiply = (a: number, b: number): number => a * b;

// Fonksiyonu tip olarak tanımlama (prop olarak fonksiyon geçerken)
type OnPress = (id: number) => void; // void = bir şey döndürmez
```

---

## 3.17 Generics (Temel)

"Tipi sonradan belirlenecek kalıp". React'te sürekli kullanılır:

```ts
const [todos, setTodos] = useState<string[]>([]);
const [user, setUser] = useState<User | null>(null);
```

Boş dizi `[]` ile başlatıldığında TS içine ne gireceğini bilemez; `<string[]>` ile belirtilir.

---

## 3.18 Hepsi Bir Arada: Tipli Component

```tsx
import { View, Text, Pressable } from "react-native";

type Todo = {
  id: number;
  title: string;
  done: boolean;
};

type TodoItemProps = {
  todo: Todo;
  onToggle: (id: number) => void;
  showId?: boolean;
};

export default function TodoItem({ todo, onToggle, showId = false }: TodoItemProps) {
  return (
    <Pressable onPress={() => onToggle(todo.id)}>
      <View>
        {showId && <Text>#{todo.id}</Text>}
        <Text>
          {todo.done ? "✅" : "⬜"} {todo.title}
        </Text>
      </View>
    </Pressable>
  );
}
```

Bu örnekte kullanılanlar: `type`, opsiyonel prop, fonksiyon tipi, destructuring, varsayılan değer, arrow function, `&&`, ternary.

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Tamamen ortak olanlar

Bu konudaki **dil özelliklerinin tamamı** React (web) ile birebir aynıdır:
`const`/`let`, arrow function, destructuring, spread/rest, `map`/`filter`/`reduce`, ternary/`&&`/`??`/`?.`, `import`/`export`, `async`/`await`, `fetch` ve tüm TypeScript özellikleri.

Immutability kuralı (state'i doğrudan değiştirmeme) ve `.ts`/`.tsx` dosya yapısı da aynıdır.

### ⚖️ Farklı olanlar

| Konu                    | React (Web)                                          | React Native                                        |
| ----------------------- | ---------------------------------------------------- | --------------------------------------------------- |
| Import kaynağı          | HTML etiketleri hazır (`<div>`, `<p>`), `react-dom`  | Bileşenler `react-native`'den import edilir         |
| Event adları            | `onClick`, `onChange`                                | `onPress`, `onChangeText`                           |
| Input değeri alma       | `onChange={e => setText(e.target.value)}`            | `onChangeText={text => setText(text)}` (doğrudan metin) |
| `0` tuzağı              | Ekranda "0" yazar (görsel hata, uygulama çalışır)    | **Uygulama çöker** (metin `<Text>` dışında)          |
| Çıplak metin            | `<div>Merhaba</div>` geçerli                         | Metin **mutlaka** `<Text>` içinde olmalı             |
| Tip import'ları         | `React.MouseEvent`, `HTMLDivElement` vb.             | `GestureResponderEvent`, `ViewProps` vb.            |

### Web'deki karşılığıyla örnek

```tsx
// React (Web)
<button onClick={() => onToggle(todo.id)}>
  <div>
    {showId && <span>#{todo.id}</span>}
    <p>{todo.title}</p>
  </div>
</button>

// React Native
<Pressable onPress={() => onToggle(todo.id)}>
  <View>
    {showId && <Text>#{todo.id}</Text>}
    <Text>{todo.title}</Text>
  </View>
</Pressable>
```

---

## Özet ve Öncelik Sırası

React Native için **mutlaka oturması gerekenler**:

1. Arrow function ve `onPress={fn}` ile `onPress={fn()}` farkı
2. Destructuring (props ve `useState`)
3. Spread ile immutable güncelleme
4. `map` / `filter` ile liste işlemleri (ekleme, silme, güncelleme kalıpları)
5. Ternary ve `&&` (ve `0` tuzağı)
6. `async/await` + `try/catch`
7. TypeScript: `type`, opsiyonel alanlar, union tipler, `useState<T>()`

---

**Önceki konu:** [02 - Geliştirme Ortamı](./02-gelistirme-ortami.md) | **Sonraki konu:** [04 - React Temelleri: Component, JSX, Props](./04-react-temelleri.md)
