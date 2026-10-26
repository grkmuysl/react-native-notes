# 05 - Core Components (Temel Bileşenler)

> Core Components, React Native ile **hazır gelen** ve arka planda platformun gerçek native bileşenine dönüşen bileşenlerdir.
> Bazı örneklerde `useState` kullanılmıştır (detayı Konu 7'de): `const [value, setValue] = useState(başlangıç)`.

## İçindekiler

- [5.1 Genel Harita](#51-genel-harita)
- [5.2 View](#52-view)
- [5.3 Text](#53-text)
- [5.4 Image](#54-image)
- [5.5 Pressable](#55-pressable)
- [5.6 TextInput](#56-textinput)
- [5.7 ScrollView](#57-scrollview)
- [5.8 ActivityIndicator](#58-activityindicator)
- [5.9 Switch](#59-switch)
- [5.10 Modal](#510-modal)
- [5.11 Safe Area (Güvenli Alan)](#511-safe-area-güvenli-alan)
- [5.12 StatusBar](#512-statusbar)
- [5.13 KeyboardAvoidingView](#513-keyboardavoidingview)
- [5.14 Platforma Özel Kod](#514-platforma-özel-kod)
- [5.15 Erişilebilirlik](#515-erişilebilirlik)
- [5.16 Örnek: Ayarlar Ekranı](#516-örnek-ayarlar-ekranı)
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

## 5.1 Genel Harita

| React Native     | Android     | iOS           | Web karşılığı          |
| ---------------- | ----------- | ------------- | ---------------------- |
| `<View>`         | `ViewGroup` | `UIView`      | `<div>`                |
| `<Text>`         | `TextView`  | `UITextView`  | `<p>`, `<span>`        |
| `<Image>`        | `ImageView` | `UIImageView` | `<img>`                |
| `<TextInput>`    | `EditText`  | `UITextField` | `<input>`              |
| `<ScrollView>`   | `ScrollView`| `UIScrollView`| kaydırılabilir `<div>` |
| `<Pressable>`    | —           | —             | `<button>`             |

```tsx
import { View, Text, Image, TextInput, ScrollView, Pressable } from "react-native";
```

---

## 5.2 View

Arayüzün **temel yapı taşı**; diğer bileşenleri gruplayan ve düzenleyen kutu.

```tsx
<View style={{ padding: 16, backgroundColor: "white", borderRadius: 8 }}>
  <Text>İçerik</Text>
</View>
```

- Flexbox ile yerleşim yapar; varsayılan yön **dikey** (`column`).
- **Kaydırma yapmaz** → gerekirse `ScrollView`.
- Dokunma olaylarını yakalamaz → `Pressable` ile sarmalanır.

> 🌐 **React'te:** `<div>`. Web'de `div` varsayılan olarak `display: block`'tur; RN'de **her View bir flex container**'dır ve yönü `column`'dur.

---

## 5.3 Text

Ekrana metin basmanın **tek yolu**.

```tsx
<Text style={{ fontSize: 18 }}>
  Merhaba <Text style={{ fontWeight: "bold" }}>dünya</Text>!
</Text>
```

### Önemli özellikler

```tsx
<Text numberOfLines={2}>2 satırdan sonra "..." ile kesilir</Text>
<Text selectable>Seçilip kopyalanabilir metin</Text>
<Text onPress={() => console.log("tık")}>Tıklanabilir metin</Text>
```

### Stil kalıtımı

- İç içe `Text`'lerde iç Text dıştakinin stilini **miras alır**.
- `View`'den `Text`'e stil **geçmez**.

```tsx
// ❌ color View'e verildi, Text bunu almaz
<View style={{ color: "red" }}>
  <Text>Kırmızı değil</Text>
</View>
```

> 🌐 **React'te:** Web'de CSS kalıtımı tüm ağaçta çalışır (`body`'ye verilen font her yere geçer). RN'de kalıtım **yalnızca Text → Text** arasındadır. Bu nedenle RN'de genelde özel bir `<AppText>` component'i yazılır.

---

## 5.4 Image

```tsx
// 1) Yerel resim: require ile
<Image source={require("@/assets/images/logo.png")} style={{ width: 100, height: 100 }} />

// 2) Uzak resim: uri ile — boyut MUTLAKA verilmeli
<Image
  source={{ uri: "https://picsum.photos/300" }}
  style={{ width: 300, height: 200, borderRadius: 12 }}
  resizeMode="cover"
/>
```

> ⚠️ **En sık hata:** Uzak resme `width`/`height` verilmezse resim **görünmez** (0x0 olur).

### `resizeMode` değerleri

| Değer     | Davranış                                          |
| --------- | ------------------------------------------------- |
| `cover`   | Alanı doldurur, taşan kısım kırpılır (varsayılan) |
| `contain` | Resmin tamamı görünür, boşluk kalabilir           |
| `stretch` | Oranı bozarak tam sığdırır                        |
| `center`  | Ortalar, büyütmez                                 |

### Öneri: `expo-image`

```bash
npx expo install expo-image
```

```tsx
import { Image } from "expo-image";

<Image
  source="https://picsum.photos/300"
  style={{ width: 300, height: 200 }}
  contentFit="cover"
  placeholder={{ blurhash: "LKO2?U%2Tw=w]~RBVZRi};RPxuwH" }}
  transition={300}
/>
```

Avantajları: daha iyi önbellekleme, bulanık önizleme (blurhash), geçiş animasyonu, geniş format desteği.

### Arka plan resmi

`ImageBackground`, Expo SDK 58 ile **deprecated** oldu. Yerine:

```tsx
<View style={{ height: 200 }}>
  <Image source={...} style={StyleSheet.absoluteFill} />
  <Text style={{ color: "white" }}>Resmin üstündeki yazı</Text>
</View>
```

> 🌐 **React'te:** `<img src="..." alt="..." />`
> - Web'de `src` string; RN'de `source` obje veya `require`
> - Web'de uzak resim boyutsuz görünür; RN'de görünmez
> - Web'deki `object-fit` → RN'de `resizeMode` / `contentFit`
> - Arka plan resmi web'de CSS `background-image` ile yapılır

---

## 5.5 Pressable

Dokunulabilir her şey için **modern ve önerilen** bileşen.

```tsx
<Pressable
  onPress={() => console.log("Kısa basış")}
  onLongPress={() => console.log("Uzun basış")}
  hitSlop={10}        // dokunma alanını görünmez şekilde büyütür
  disabled={false}
  style={({ pressed }) => [
    styles.button,
    pressed && { opacity: 0.6 }, // basılıyken görünüm
  ]}
>
  <Text style={styles.buttonText}>Kaydet</Text>
</Pressable>
```

- `style` bir **fonksiyon** olabilir → `pressed` bilgisini alır.
- `style`'a **dizi** verilebilir → `false`/`null` elemanlar yok sayılır, sonrakiler öncekileri ezer.

### Diğer seçenekler

| Bileşen                                   | Durum                                                         |
| ----------------------------------------- | ------------------------------------------------------------- |
| `<Button title onPress />`                | Hızlı test için; **stillenemez**                              |
| `TouchableOpacity`, `TouchableHighlight`  | **Eski API**; eski kodlarda görülür, yeni kodda `Pressable`   |

> 🌐 **React'te:** `<button onClick>`. Web'de `:hover`, `:active` CSS durumları vardır; RN'de **hover yoktur**, basılı durum `pressed` ile yönetilir. Web'de `onLongPress` yoktur.

---

## 5.6 TextInput

Kullanıcıdan metin almak için. Neredeyse her zaman **kontrollü (controlled)** kullanılır.

```tsx
const [email, setEmail] = useState("");

<TextInput
  value={email}
  onChangeText={setEmail}         // doğrudan metni verir
  placeholder="E-posta adresin"
  keyboardType="email-address"
  autoCapitalize="none"
  autoCorrect={false}
  style={styles.input}
/>
```

### Sık kullanılan özellikler

| Özellik           | Görevi                                                                 |
| ----------------- | ---------------------------------------------------------------------- |
| `keyboardType`    | `default`, `numeric`, `email-address`, `phone-pad`, `decimal-pad`      |
| `secureTextEntry` | Şifre alanı                                                            |
| `multiline`       | Çok satırlı metin                                                      |
| `maxLength`       | Karakter sınırı                                                        |
| `autoCapitalize`  | `none`, `sentences`, `words`, `characters`                             |
| `returnKeyType`   | Enter tuşu etiketi: `done`, `next`, `search`, `send`                   |
| `onSubmitEditing` | Klavyedeki Enter/Gönder'e basılınca                                    |
| `autoFocus`       | Ekran açılınca otomatik odaklan                                        |
| `editable`        | `false` ise düzenlenemez                                               |

> ⚠️ TextInput'un **varsayılan kenarlığı yoktur**; stil verilmezse görünmez gibi durur:
> ```tsx
> input: { borderWidth: 1, borderColor: "#ccc", borderRadius: 8, padding: 12 }
> ```

> 🌐 **React'te:** `<input value={email} onChange={e => setEmail(e.target.value)} />`
> - RN'de `onChangeText` **doğrudan metni** verir (`e.target.value` yok)
> - `type="email"` → `keyboardType`, `type="password"` → `secureTextEntry`
> - `<textarea>` → `<TextInput multiline>`

---

## 5.7 ScrollView

İçeriği kaydırılabilir yapar.

```tsx
<ScrollView
  contentContainerStyle={{ padding: 16, gap: 12 }}
  showsVerticalScrollIndicator={false}
  keyboardShouldPersistTaps="handled"
>
  {/* uzun içerik */}
</ScrollView>

// Yatay kaydırma
<ScrollView horizontal showsHorizontalScrollIndicator={false}>
  {categories.map(c => <Chip key={c.id} label={c.name} />)}
</ScrollView>
```

### `style` vs `contentContainerStyle`

| Prop                    | Neyi etkiler                                         |
| ----------------------- | ---------------------------------------------------- |
| `style`                 | ScrollView'in **dış çerçevesi**                      |
| `contentContainerStyle` | **İçerideki kaydırılan alan** (padding, gap, hizalama) |

### `keyboardShouldPersistTaps="handled"`

Klavye açıkken bir butona basıldığında butonun da çalışmasını sağlar (aksi halde ilk dokunuş yalnızca klavyeyi kapatır). Formlu ekranlarda neredeyse her zaman kullanılır.

### ScrollView mi, FlatList mi?

| | ScrollView | FlatList |
| --- | --- | --- |
| Render | **Her şeyi** bir anda | Yalnızca **görüneni** |
| Kullanım | Kısa, sabit içerik (ayarlar, profil, form) | Uzun / dinamik listeler (Konu 8) |

> 🌐 **React'te:** Web'de sayfa kendiliğinden kaydırılır; div için `overflow: auto` yeterlidir. **RN'de hiçbir şey kendiliğinden kaydırılmaz**; açıkça `ScrollView` / `FlatList` kullanılmalıdır.

---

## 5.8 ActivityIndicator

```tsx
<ActivityIndicator size="large" color="#2563eb" />

{isLoading ? <ActivityIndicator /> : <Text>Veri geldi</Text>}
```

Platformun kendi yükleniyor animasyonunu gösterir.

> 🌐 **React'te:** Hazır karşılığı yok; CSS animasyonu veya kütüphane kullanılır.

---

## 5.9 Switch

```tsx
const [isDark, setIsDark] = useState(false);

<Switch value={isDark} onValueChange={setIsDark} />
```

> 🌐 **React'te:** `<input type="checkbox">` + CSS ile toggle görünümü.

---

## 5.10 Modal

Ekranın üstünde açılan katman.

```tsx
const [visible, setVisible] = useState(false);

<Modal
  visible={visible}
  animationType="slide"                    // none | slide | fade
  transparent                              // arka plan görünsün
  onRequestClose={() => setVisible(false)} // Android geri tuşu
>
  <View style={styles.modalBackdrop}>
    <View style={styles.modalBox}>
      <Text>Emin misin?</Text>
      <Pressable onPress={() => setVisible(false)}>
        <Text>Kapat</Text>
      </Pressable>
    </View>
  </View>
</Modal>
```

- `onRequestClose` → Android'de geri tuşuna basılınca ne olacağını belirler; her zaman verilmelidir.
- Expo Router ile ekranlar da modal olarak açılabilir (Konu 10).

> 🌐 **React'te:** Hazır component yok; `<dialog>`, portal veya kütüphane kullanılır. Android geri tuşu kavramı web'de yoktur.

---

## 5.11 Safe Area (Güvenli Alan)

Çentik (notch), Dynamic Island ve alt ana ekran çubuğu gibi alanların altında içerik kalmaması için.

```bash
npx expo install react-native-safe-area-context
```

```tsx
import { SafeAreaView } from "react-native-safe-area-context";

export default function Screen() {
  return (
    <SafeAreaView style={{ flex: 1 }}>
      <Text>Çentiğin altında kalmaz</Text>
    </SafeAreaView>
  );
}
```

Hassas kontrol için hook:

```tsx
import { useSafeAreaInsets } from "react-native-safe-area-context";

const insets = useSafeAreaInsets();
<View style={{ paddingTop: insets.top, paddingBottom: insets.bottom }} />
```

> ⚠️ `react-native` içindeki `SafeAreaView` **kullanımdan kaldırılmıştır** (yalnızca iOS'ta çalışıyordu). Her zaman `react-native-safe-area-context` kullanılmalıdır.

> 📌 Expo Router'ın stack/tab yapıları, header gösterildiğinde güvenli alanı çoğunlukla kendisi yönetir.

> 🌐 **React'te:** CSS `env(safe-area-inset-top)` benzer iş görür; web'de nadiren gerekir.

---

## 5.12 StatusBar

Saat, pil, sinyal ikonlarının bulunduğu üst çubuk.

```tsx
import { StatusBar } from "expo-status-bar";

<StatusBar style="light" /> // auto | light | dark
```

Koyu arka planlı ekranlarda ikonları beyaz yapmak için `light` kullanılır.

> 🌐 **React'te:** Karşılığı yok (mobil tarayıcılarda `theme-color` meta etiketi kısmen benzer).

---

## 5.13 KeyboardAvoidingView

Klavye açılınca input'un klavyenin altında kalmasını engeller.

```tsx
<KeyboardAvoidingView
  style={{ flex: 1 }}
  behavior={Platform.OS === "ios" ? "padding" : "height"}
>
  {/* form */}
</KeyboardAvoidingView>
```

Detaylar Konu 9'da (Formlar).

> 🌐 **React'te:** Karşılığı yok; mobil tarayıcı bunu kendisi halleder.

---

## 5.14 Platforma Özel Kod

```tsx
import { Platform } from "react-native";

// 1) Koşul
if (Platform.OS === "ios") { /* ... */ } // "ios" | "android" | "web"

// 2) Platform.select
const styles = StyleSheet.create({
  card: {
    ...Platform.select({
      ios: { shadowColor: "#000", shadowOpacity: 0.1, shadowRadius: 8 },
      android: { elevation: 4 },
    }),
  },
});
```

**3) Dosya uzantısı:** `Button.ios.tsx` ve `Button.android.tsx` oluşturulur, `import Button from "./Button"` ile Metro doğru dosyayı otomatik seçer.

> 🌐 **React'te:** Tarayıcı/cihaz tespiti veya CSS media query. Dosya uzantısı yöntemi web'de yoktur.

---

## 5.15 Erişilebilirlik

Ekran okuyucular (iOS VoiceOver, Android TalkBack) için:

```tsx
<Pressable
  accessibilityRole="button"
  accessibilityLabel="Sepete ekle"
  onPress={addToCart}
>
  <Text>🛒</Text>
</Pressable>
```

- Yalnızca ikon içeren butonlarda `accessibilityLabel` **mutlaka** verilmelidir.
- RN, web'e benzer `role` ve `aria-label` yazımlarını da destekler.

> 🌐 **React'te:** `<button aria-label="Sepete ekle">`. Web'de `<button>` zaten buton rolündedir; RN'de `Pressable`'a rol açıkça verilmelidir.

---

## 5.16 Örnek: Ayarlar Ekranı

> Çalıştırmadan önce: `npx expo install expo-image`

```tsx
import { useState } from "react";
import {
  View, Text, TextInput, Switch, Pressable, ScrollView,
  ActivityIndicator, Modal, StyleSheet,
} from "react-native";
import { Image } from "expo-image";
import { SafeAreaView } from "react-native-safe-area-context";

export default function Settings() {
  const [name, setName] = useState("Ayşe");
  const [notifications, setNotifications] = useState(true);
  const [saving, setSaving] = useState(false);
  const [modalVisible, setModalVisible] = useState(false);

  const handleSave = () => {
    setSaving(true);
    setTimeout(() => { // sahte kaydetme gecikmesi
      setSaving(false);
      setModalVisible(true);
    }, 1500);
  };

  return (
    <SafeAreaView style={{ flex: 1, backgroundColor: "#f2f2f2" }}>
      <ScrollView contentContainerStyle={styles.container} keyboardShouldPersistTaps="handled">
        <Image
          source="https://i.pravatar.cc/200"
          style={styles.avatar}
          contentFit="cover"
          accessibilityLabel="Profil fotoğrafı"
        />

        <Text style={styles.label}>Ad</Text>
        <TextInput value={name} onChangeText={setName} style={styles.input} placeholder="Adın" />

        <View style={styles.row}>
          <Text style={styles.label}>Bildirimler</Text>
          <Switch value={notifications} onValueChange={setNotifications} />
        </View>

        <Pressable
          onPress={handleSave}
          disabled={saving}
          accessibilityRole="button"
          style={({ pressed }) => [styles.button, (pressed || saving) && { opacity: 0.7 }]}
        >
          {saving ? <ActivityIndicator color="white" /> : <Text style={styles.buttonText}>Kaydet</Text>}
        </Pressable>
      </ScrollView>

      <Modal visible={modalVisible} transparent animationType="fade" onRequestClose={() => setModalVisible(false)}>
        <View style={styles.backdrop}>
          <View style={styles.modalBox}>
            <Text style={{ fontSize: 18 }}>✅ Kaydedildi, {name}!</Text>
            <Pressable onPress={() => setModalVisible(false)} style={styles.button}>
              <Text style={styles.buttonText}>Tamam</Text>
            </Pressable>
          </View>
        </View>
      </Modal>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  container: { padding: 16, gap: 12 },
  avatar: { width: 100, height: 100, borderRadius: 50, alignSelf: "center" },
  label: { fontSize: 16, fontWeight: "600" },
  input: { borderWidth: 1, borderColor: "#ccc", borderRadius: 8, padding: 12, backgroundColor: "white" },
  row: { flexDirection: "row", justifyContent: "space-between", alignItems: "center" },
  button: { backgroundColor: "#2563eb", padding: 14, borderRadius: 8, alignItems: "center" },
  buttonText: { color: "white", fontWeight: "600" },
  backdrop: { flex: 1, backgroundColor: "rgba(0,0,0,0.4)", justifyContent: "center", padding: 32 },
  modalBox: { backgroundColor: "white", borderRadius: 12, padding: 20, gap: 16, alignItems: "center" },
});
```

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Ortak olanlar

- Bileşenleri kullanma şekli (props, children, event'ler)
- Kontrollü input mantığı (değer state'te tutulur, değişince güncellenir)
- Koşullu render ile loading / içerik gösterimi
- Erişilebilirlik etiketleri fikri

### ⚖️ Farklı olanlar

| Konu                         | React (Web)                                   | React Native                                                        |
| ---------------------------- | --------------------------------------------- | ------------------------------------------------------------------- |
| **Kutu**                     | `<div>` (block)                               | `<View>` (her zaman flex, `column`)                                 |
| **Metin**                    | Her yerde yazılabilir                         | Yalnızca `<Text>` içinde                                            |
| **Stil kalıtımı**            | Tüm ağaçta (CSS)                              | Yalnızca Text → Text                                                |
| **Resim**                    | `<img src>`, boyutsuz çalışır                 | `<Image source={{uri}}>`, uzak resimde boyut şart                   |
| **Buton**                    | `<button onClick>`, `:hover` / `:active`      | `<Pressable onPress>`, `pressed`, hover yok, `onLongPress` var      |
| **Input**                    | `onChange` + `e.target.value`, `type="..."`   | `onChangeText` (direkt metin), `keyboardType`, `secureTextEntry`    |
| **Çok satırlı input**        | `<textarea>`                                  | `<TextInput multiline>`                                             |
| **Kaydırma**                 | Kendiliğinden / `overflow: auto`              | Açıkça `ScrollView` / `FlatList`                                    |
| **Spinner, Switch, Modal**   | Kendin yaparsın / kütüphane                   | Hazır core component                                                |
| **Çentik, status bar, klavye** | Tarayıcı halleder                           | `SafeAreaView`, `StatusBar`, `KeyboardAvoidingView`                 |
| **Platform farkı**           | Media query / user agent                      | `Platform.OS`, `Platform.select`, `.ios.tsx` / `.android.tsx`       |

### Aynı formun iki hali

```tsx
// React (Web)
<div className="form">
  <img src={avatarUrl} alt="Profil" />
  <input value={name} onChange={e => setName(e.target.value)} />
  <input type="checkbox" checked={notifications} onChange={e => setNotifications(e.target.checked)} />
  <button onClick={handleSave}>Kaydet</button>
</div>

// React Native
<ScrollView contentContainerStyle={styles.form}>
  <Image source={{ uri: avatarUrl }} style={{ width: 100, height: 100 }} accessibilityLabel="Profil" />
  <TextInput value={name} onChangeText={setName} />
  <Switch value={notifications} onValueChange={setNotifications} />
  <Pressable onPress={handleSave}>
    <Text>Kaydet</Text>
  </Pressable>
</ScrollView>
```

> **En önemli zihinsel değişim:** Web'de tarayıcının kendiliğinden yaptığı birçok şeyi (kaydırma, klavye yönetimi, güvenli alan) mobilde **açıkça sen yönetirsin.**

---

## Özet

- **View** → kutu (flex, `column`), kaydırmaz, dokunma yakalamaz.
- **Text** → metnin tek yolu; stil kalıtımı yalnızca Text → Text.
- **Image** → uzak resimlerde boyut şart; Expo'da `expo-image` önerilir; `ImageBackground` deprecated.
- **Pressable** → modern dokunma bileşeni; `pressed` ile basılı stil. `Touchable*` eski API.
- **TextInput** → kontrollü kullanım, `onChangeText`, varsayılan kenarlık yok.
- **ScrollView** → kısa içerik için; padding `contentContainerStyle`'a; uzun listede `FlatList`.
- **ActivityIndicator, Switch, Modal** → hazır gelen yardımcı bileşenler.
- **SafeAreaView** → `react-native-safe-area-context`'ten alınmalı.
- **StatusBar** (`expo-status-bar`), **KeyboardAvoidingView** → mobile özgü ihtiyaçlar.
- **Platform** → `Platform.OS`, `Platform.select`, `.ios.tsx` / `.android.tsx`.
- İkon butonlarda `accessibilityLabel` unutulmamalı.

---

**Önceki konu:** [04 - React Temelleri](./04-react-temelleri.md) | **Sonraki konu:** [06 - Stil Verme: StyleSheet ve Flexbox](./06-stil-flexbox.md)
