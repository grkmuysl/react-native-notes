# 09 - Kullanıcı Etkileşimi ve Formlar

> Kısa formül: **"Formun beyni (state, doğrulama, React Hook Form, Zod) web ile aynı; formun gövdesi (input bağlama, klavye, alan geçişi, giriş bileşenleri) mobile özgü."**

## İçindekiler

- [9.1 Dokunma Geri Bildirimi](#91-dokunma-geri-bildirimi)
- [9.2 Alert: Onay ve Bilgi Pencereleri](#92-alert-onay-ve-bilgi-pencereleri)
- [9.3 TextInput: İleri Seviye Özellikler](#93-textinput-ileri-seviye-özellikler)
- [9.4 Klavye Yönetimi](#94-klavye-yönetimi-)
- [9.5 Formu Elle Yazmak](#95-formu-elle-yazmak-kontrollü-form-ve-doğrulama)
- [9.6 React Hook Form](#96-react-hook-form-)
- [9.7 Zod ile Şema Tabanlı Doğrulama](#97-zod-ile-şema-tabanlı-doğrulama-)
- [9.8 Tekrar Kullanılabilir Form Alanı](#98-tekrar-kullanılabilir-form-alanı)
- [9.9 Diğer Giriş Türleri](#99-diğer-giriş-türleri)
- [9.10 Hareketler (Gestures)](#910-hareketler-gestures)
- [9.11 Örnek: Kayıt Formu](#911-örnek-kayıt-formu)
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

## 9.1 Dokunma Geri Bildirimi

```tsx
<Pressable
  onPress={handlePress}
  onPressIn={() => console.log("parmak değdi")}
  onPressOut={() => console.log("parmak kalktı")}
  onLongPress={handleLongPress}
  delayLongPress={400}                            // uzun basış süresi (ms)
  android_ripple={{ color: "rgba(0,0,0,0.1)" }}   // Android dalga efekti
  style={({ pressed }) => [styles.btn, pressed && { opacity: 0.7 }]}
>
  <Text>Kaydet</Text>
</Pressable>
```

### Titreşim (Haptics)

```bash
npx expo install expo-haptics
```

```tsx
import * as Haptics from "expo-haptics";

Haptics.impactAsync(Haptics.ImpactFeedbackStyle.Light);             // hafif dokunuş
Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success); // başarı
Haptics.notificationAsync(Haptics.NotificationFeedbackType.Error);   // hata
Haptics.selectionAsync();                                            // seçim değişti
```

> Abartılmamalı; yalnızca anlamlı anlarda (silme, başarı, toggle) kullanılmalı.

> 🌐 **React'te:** `:active` CSS durumu, `onMouseDown/onMouseUp`. Ripple CSS/kütüphaneyle yapılır. `navigator.vibrate()` yalnızca bazı Android tarayıcılarda çalışır, iOS'ta yoktur.

---

## 9.2 Alert: Onay ve Bilgi Pencereleri

Platformun **yerel** uyarı penceresini gösterir.

```tsx
import { Alert } from "react-native";

// Basit bilgi
Alert.alert("Kaydedildi", "Değişikliklerin başarıyla kaydedildi.");

// Onay isteme
const confirmDelete = (id: string) => {
  Alert.alert(
    "Görevi sil",
    "Bu işlem geri alınamaz. Emin misin?",
    [
      { text: "Vazgeç", style: "cancel" },
      { text: "Sil", style: "destructive", onPress: () => deleteTodo(id) },
    ]
  );
};
```

| Özellik                 | Açıklama                                |
| ----------------------- | --------------------------------------- |
| `style: "destructive"`  | iOS'ta kırmızı buton                    |
| `style: "cancel"`       | iOS'ta kalın, iptal konumunda           |
| Buton sınırı            | Android'de en fazla **3 buton**         |
| Dönüş değeri            | **Beklemez**; sonuç `onPress` callback'leriyle alınır |

> Özel görünüm için `Modal` (Konu 5) veya hazır kütüphaneler kullanılır.

> 🌐 **React'te:** `window.alert()` / `window.confirm()`. `confirm()` senkron `true/false` döndürür; RN'de sonuç callback ile gelir. Web'de buton metinleri özelleştirilemez, RN'de özelleştirilebilir.

---

## 9.3 TextInput: İleri Seviye Özellikler

### Otomatik doldurma (autofill) ve şifre yöneticileri

```tsx
// E-posta
<TextInput
  autoComplete="email"
  textContentType="emailAddress"   // iOS
  keyboardType="email-address"
  autoCapitalize="none"
/>

// Giriş şifresi
<TextInput autoComplete="current-password" textContentType="password" secureTextEntry />

// Yeni şifre (iOS güçlü şifre önerir)
<TextInput autoComplete="new-password" textContentType="newPassword" secureTextEntry />

// SMS doğrulama kodu (gelen koddaki öneriyi klavye üstünde gösterir)
<TextInput autoComplete="one-time-code" textContentType="oneTimeCode" keyboardType="number-pad" />
```

> iCloud Keychain / Google Password Manager / 1Password ile tek dokunuşla giriş sağlar. Küçük ayar, **büyük** kullanıcı deneyimi etkisi.

### Alandan alana geçiş (focus chain)

```tsx
const emailRef = useRef<TextInput>(null);
const passwordRef = useRef<TextInput>(null);

<TextInput
  placeholder="Ad"
  returnKeyType="next"
  submitBehavior="submit"                          // Enter'da klavye kapanmasın
  onSubmitEditing={() => emailRef.current?.focus()}
/>
<TextInput
  ref={emailRef}
  placeholder="E-posta"
  returnKeyType="next"
  submitBehavior="submit"
  onSubmitEditing={() => passwordRef.current?.focus()}
/>
<TextInput
  ref={passwordRef}
  placeholder="Şifre"
  secureTextEntry
  returnKeyType="done"
  onSubmitEditing={handleSubmit}                   // son alanda formu gönder
/>
```

| Prop                        | Görevi                                                                 |
| --------------------------- | ---------------------------------------------------------------------- |
| `returnKeyType`             | Enter tuşunun etiketi ("İleri", "Bitti", "Git", "Gönder")              |
| `submitBehavior="submit"`   | `onSubmitEditing` çalışır ama **klavye kapanmaz** (eski kodlarda: `blurOnSubmit={false}`) |
| `onSubmitEditing`           | Enter'a basılınca çalışır                                              |

### Şifreyi göster / gizle

```tsx
const [visible, setVisible] = useState(false);

<View style={styles.passwordRow}>
  <TextInput style={{ flex: 1 }} secureTextEntry={!visible} />
  <Pressable
    onPress={() => setVisible(v => !v)}
    hitSlop={10}
    accessibilityLabel={visible ? "Şifreyi gizle" : "Şifreyi göster"}
  >
    <Text>{visible ? "🙈" : "👁️"}</Text>
  </Pressable>
</View>
```

### Diğer faydalı özellikler

| Özellik             | Görevi                                                                    |
| ------------------- | ------------------------------------------------------------------------- |
| `inputMode`         | Web standardına benzer klavye tipi: `text`, `numeric`, `decimal`, `email`, `tel`, `search`, `url` |
| `onFocus` / `onBlur`| Odaklanma / odak kaybı                                                    |
| `selectTextOnFocus` | Odaklanınca tüm metni seç                                                 |
| `clearButtonMode`   | iOS'ta sağda "x" temizleme butonu                                         |
| `maxLength`         | Karakter sınırı                                                           |

> 🌐 **React'te:** Karşılıklar: `autocomplete="email"`, `autocomplete="one-time-code"`, `inputmode`, `enterkeyhint`. Alan geçişi web'de **Tab tuşuyla kendiliğinden** olur; mobilde Tab yoktur, zincir `ref` + `onSubmitEditing` ile **elle** kurulur.

---

## 9.4 Klavye Yönetimi ⭐

### Problem 1: Klavyeyi kapatmak

```tsx
import { Keyboard, Pressable } from "react-native";

Keyboard.dismiss(); // programatik olarak kapat

// Boş alana dokununca kapat
<Pressable style={{ flex: 1 }} onPress={Keyboard.dismiss} accessible={false}>
  {/* form */}
</Pressable>
```

ScrollView / FlatList ile:

| Prop                                     | Etkisi                                              |
| ---------------------------------------- | --------------------------------------------------- |
| `keyboardDismissMode="on-drag"`          | Kaydırınca klavye kapanır                           |
| `keyboardShouldPersistTaps="handled"`    | Klavye açıkken butonlar **ilk dokunuşta** çalışır   |

### Problem 2: Klavye input'un üstünü kapatıyor

```tsx
import { KeyboardAvoidingView, Platform, ScrollView } from "react-native";
import { useHeaderHeight } from "@react-navigation/elements"; // üst başlık varsa

const headerHeight = useHeaderHeight();

<KeyboardAvoidingView
  style={{ flex: 1 }}
  behavior={Platform.OS === "ios" ? "padding" : undefined}
  keyboardVerticalOffset={headerHeight}
>
  <ScrollView contentContainerStyle={{ padding: 16 }} keyboardShouldPersistTaps="handled">
    {/* form alanları */}
  </ScrollView>
</KeyboardAvoidingView>
```

- En yaygın kalıp: `KeyboardAvoidingView` + içinde `ScrollView`.
- iOS'ta `"padding"` iyi çalışır; Android'de sistem çoğu zaman kendisi ayarlar → **cihazda test edilmeli**.
- `keyboardVerticalOffset` → üstte navigasyon başlığı varsa onun yüksekliği.

### Problem 3: Platform tutarsızlığı → `react-native-keyboard-controller`

```bash
npx expo install react-native-keyboard-controller
```

```tsx
// app/_layout.tsx — en dışa bir kez
import { KeyboardProvider } from "react-native-keyboard-controller";

export default function RootLayout() {
  return (
    <KeyboardProvider>
      <Stack />
    </KeyboardProvider>
  );
}
```

```tsx
// Form ekranı
import { KeyboardAwareScrollView } from "react-native-keyboard-controller";

<KeyboardAwareScrollView bottomOffset={24} contentContainerStyle={{ padding: 16, gap: 12 }}>
  {/* odaklanılan input otomatik görünür alana kaydırılır */}
</KeyboardAwareScrollView>
```

- Klavye üstüne "Önceki / Sonraki / Bitti" çubuğu için `KeyboardToolbar` sunar.
- Native kod içerir → Expo Go'da çalışmıyorsa **development build** gerekir (Konu 17).
- Öğrenme aşamasında `KeyboardAvoidingView` yeterlidir.

> 🌐 **React'te:** Bu üç problemin **hiçbiri yoktur**; mobil tarayıcı klavyeyi kendisi yönetir. RN'de web'e göre **en çok ek emek isteyen** alanlardan biridir.

---

## 9.5 Formu Elle Yazmak: Kontrollü Form ve Doğrulama

```tsx
type FormValues = { name: string; email: string; password: string };
type FormErrors = Partial<Record<keyof FormValues, string>>;

function validate(values: FormValues): FormErrors {
  const errors: FormErrors = {};
  if (!values.name.trim()) errors.name = "Ad zorunlu";
  if (!/^\S+@\S+\.\S+$/.test(values.email)) errors.email = "Geçerli bir e-posta gir";
  if (values.password.length < 8) errors.password = "Şifre en az 8 karakter olmalı";
  return errors;
}

export default function SignUp() {
  const [values, setValues] = useState<FormValues>({ name: "", email: "", password: "" });
  const [touched, setTouched] = useState<Partial<Record<keyof FormValues, boolean>>>({});
  const [submitting, setSubmitting] = useState(false);

  const errors = validate(values); // türetilmiş değer!
  const isValid = Object.keys(errors).length === 0;

  // Tek bir genel değişiklik fonksiyonu
  const setField = (field: keyof FormValues) => (text: string) =>
    setValues(prev => ({ ...prev, [field]: text }));

  const handleSubmit = async () => {
    setTouched({ name: true, email: true, password: true }); // tüm hataları göster
    if (!isValid) return;
    setSubmitting(true);
    try {
      await api.signUp(values);
    } finally {
      setSubmitting(false);
    }
  };

  return (
    <View style={{ gap: 12, padding: 16 }}>
      <TextInput
        value={values.name}
        onChangeText={setField("name")}
        onBlur={() => setTouched(t => ({ ...t, name: true }))}
        placeholder="Ad"
      />
      {touched.name && errors.name && <Text style={{ color: "red" }}>{errors.name}</Text>}
      {/* ... diğer alanlar aynı kalıpla ... */}
      <Pressable onPress={handleSubmit} disabled={submitting}>
        <Text>{submitting ? "Gönderiliyor..." : "Kayıt Ol"}</Text>
      </Pressable>
    </View>
  );
}
```

| Kavram         | Anlamı                                                                 |
| -------------- | ---------------------------------------------------------------------- |
| **values**     | Alan değerleri                                                         |
| **errors**     | Doğrulama sonucu; değerlerden **hesaplanır** (state değil)             |
| **touched**    | Kullanıcı alana dokunup çıktı mı? (Hataları erken göstermemek için)    |
| **submitting** | Çift gönderimi engellemek, buton durumunu göstermek                    |

> Alan sayısı arttıkça kod hızla büyür → **form kütüphaneleri** bu yüzden vardır.

> 🌐 **React'te:** Mantık birebir aynı. `onChange={e => ...(e.target.value)}` yerine `onChangeText`. Web'de `<form onSubmit>` ve HTML5 doğrulaması vardır; **RN'de `<form>` ve yerleşik doğrulama yoktur.**

---

## 9.6 React Hook Form ⭐

**Avantajları:** daha az kod, her tuşta tüm formun render olmaması, doğrulama / touched / submitting durumlarının hazır yönetimi.

```bash
npx expo install react-hook-form
```

RN'de DOM input'u olmadığından web'deki `register` yerine **`Controller`** kullanılır:

```tsx
import { useForm, Controller } from "react-hook-form";

type FormValues = { email: string; password: string };

export default function Login() {
  const {
    control,
    handleSubmit,
    formState: { errors, isSubmitting },
  } = useForm<FormValues>({
    defaultValues: { email: "", password: "" },
    mode: "onTouched",
  });

  const onSubmit = async (data: FormValues) => {
    await api.login(data); // async ise isSubmitting otomatik yönetilir
  };

  return (
    <View style={{ gap: 12, padding: 16 }}>
      <Controller
        control={control}
        name="email"
        rules={{
          required: "E-posta zorunlu",
          pattern: { value: /^\S+@\S+\.\S+$/, message: "Geçerli bir e-posta gir" },
        }}
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput
            value={value}
            onChangeText={onChange} // RHF onChange → RN onChangeText
            onBlur={onBlur}
            placeholder="E-posta"
            keyboardType="email-address"
            autoCapitalize="none"
          />
        )}
      />
      {errors.email && <Text style={{ color: "red" }}>{errors.email.message}</Text>}

      <Controller
        control={control}
        name="password"
        rules={{ required: "Şifre zorunlu", minLength: { value: 8, message: "En az 8 karakter" } }}
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput value={value} onChangeText={onChange} onBlur={onBlur} placeholder="Şifre" secureTextEntry />
        )}
      />
      {errors.password && <Text style={{ color: "red" }}>{errors.password.message}</Text>}

      <Pressable onPress={handleSubmit(onSubmit)} disabled={isSubmitting}>
        <Text>{isSubmitting ? "Giriş yapılıyor..." : "Giriş Yap"}</Text>
      </Pressable>
    </View>
  );
}
```

### Önemli noktalar

- **`handleSubmit(onSubmit)`** → tüm alanları doğrular; geçerliyse `onSubmit`'i temiz verilerle çağırır. `onPress`'e verilir.
- **`handleSubmit(onSubmit, onInvalid)`** → geçersiz gönderimde ikinci fonksiyon çalışır.

### `mode` seçenekleri

| Mod           | Doğrulama ne zaman                                       |
| ------------- | -------------------------------------------------------- |
| `onSubmit`    | Gönderimde (varsayılan)                                  |
| `onBlur`      | Odak kaybında                                            |
| `onChange`    | Her değişiklikte                                         |
| `onTouched`   | İlk odak kaybından sonra her değişiklikte (**mobilde önerilen**) |
| `all`         | Blur + change                                            |

### Faydalı araçlar

| Araç                                        | Görevi                               |
| ------------------------------------------- | ------------------------------------ |
| `reset()`                                   | Formu sıfırla                        |
| `setValue("email", "...")`                  | Alana değer ata                      |
| `watch("email")`                            | Alanı canlı izle                     |
| `setFocus("email")`                         | Alana odaklan                        |
| `setError("email", { message: "..." })`     | Sunucu hatasını alana bağla          |

> 🌐 **React'te:** Web'de `<input {...register("email", { required: true })} />` ile daha kısadır. `useForm`, `handleSubmit`, `formState`, `rules`, `mode`, `reset`, `watch`, `setError` **birebir aynıdır**; yalnızca bağlantı `Controller` ile yapılır.

---

## 9.7 Zod ile Şema Tabanlı Doğrulama ⭐

```bash
npx expo install zod @hookform/resolvers
```

```tsx
import { z } from "zod";
import { zodResolver } from "@hookform/resolvers/zod";

const signUpSchema = z
  .object({
    name: z.string().trim().min(2, "Ad en az 2 karakter olmalı"),
    email: z.email("Geçerli bir e-posta gir"),
    phone: z.string().regex(/^5\d{9}$/, "5XX XXX XX XX formatında gir").optional().or(z.literal("")),
    password: z
      .string()
      .min(8, "En az 8 karakter")
      .regex(/[A-Z]/, "En az bir büyük harf içermeli")
      .regex(/\d/, "En az bir rakam içermeli"),
    confirmPassword: z.string(),
    acceptTerms: z.boolean().refine(v => v, "Kullanım koşullarını kabul etmelisin"),
  })
  .refine(data => data.password === data.confirmPassword, {
    message: "Şifreler eşleşmiyor",
    path: ["confirmPassword"], // hata hangi alanda gösterilsin
  });

// Şemadan TypeScript tipi otomatik üretilir
type SignUpValues = z.infer<typeof signUpSchema>;

const { control, handleSubmit, formState } = useForm<SignUpValues>({
  resolver: zodResolver(signUpSchema),
  defaultValues: { name: "", email: "", phone: "", password: "", confirmPassword: "", acceptTerms: false },
  mode: "onTouched",
});
```

### Neden Zod?

- **Tek kaynak:** Kurallar ve TypeScript tipi aynı yerden (`z.infer`).
- **Okunaklı:** Formun tüm kuralları tek bakışta.
- **Tekrar kullanılabilir:** Aynı şema API cevaplarını doğrulamak için de kullanılır (Konu 11).
- **Alanlar arası kurallar:** `refine` + `path`.

> 📌 Zod 4 ile format kontrolleri üst seviye fonksiyon oldu: `z.email()`. Eski kodlardaki `z.string().email()` yazımı da hâlâ çalışır.

> 🌐 **React'te:** Zod + `zodResolver` **birebir aynı**. Şema dosyası web ve mobil projeler arasında paylaşılabilir.

---

## 9.8 Tekrar Kullanılabilir Form Alanı

```tsx
// components/FormInput.tsx
import { useState } from "react";
import { Controller, type Control, type FieldValues, type Path } from "react-hook-form";
import { View, Text, TextInput, StyleSheet, type TextInputProps } from "react-native";

type FormInputProps<T extends FieldValues> = {
  control: Control<T>;
  name: Path<T>;
  label: string;
} & Omit<TextInputProps, "value" | "onChangeText" | "onBlur">;

export function FormInput<T extends FieldValues>({ control, name, label, ...inputProps }: FormInputProps<T>) {
  const [focused, setFocused] = useState(false);

  return (
    <Controller
      control={control}
      name={name}
      render={({ field: { onChange, onBlur, value, ref }, fieldState: { error } }) => (
        <View style={styles.wrapper}>
          <Text style={styles.label}>{label}</Text>
          <TextInput
            ref={ref}
            value={value}
            onChangeText={onChange}
            onFocus={() => setFocused(true)}
            onBlur={() => {
              setFocused(false);
              onBlur();
            }}
            style={[styles.input, focused && styles.inputFocused, error && styles.inputError]}
            placeholderTextColor="#9ca3af"
            {...inputProps}
          />
          {error && <Text style={styles.error}>{error.message}</Text>}
        </View>
      )}
    />
  );
}

const styles = StyleSheet.create({
  wrapper: { gap: 6 },
  label: { fontSize: 14, fontWeight: "600", color: "#374151" },
  input: { borderWidth: 1, borderColor: "#d1d5db", borderRadius: 10, padding: 12, fontSize: 16, backgroundColor: "white" },
  inputFocused: { borderColor: "#2563eb" },
  inputError: { borderColor: "#ef4444" },
  error: { color: "#ef4444", fontSize: 13 },
});
```

```tsx
// Kullanım — her alan tek satır
<FormInput control={control} name="email" label="E-posta" keyboardType="email-address" autoCapitalize="none" />
<FormInput control={control} name="password" label="Şifre" secureTextEntry />
```

- `fieldState.error` → hata component içinde gösterilir.
- `field.ref` bağlı olduğu için `setFocus()` ve **ilk hatalı alana otomatik odaklanma** çalışır.
- Generic tipler (`<T extends FieldValues>`, `Path<T>`) → `name="emial"` gibi yazım hataları **derleme anında** yakalanır.

> 🌐 **React'te:** Aynı kalıp kurulur; web'de `register` ile daha da kısalabilir.

---

## 9.9 Diğer Giriş Türleri

RN çekirdeğinde yalnızca `TextInput` ve `Switch` vardır.

| İhtiyaç                                              | Çözüm                                                       |
| ---------------------------------------------------- | ----------------------------------------------------------- |
| Checkbox                                             | `Pressable` ile kendin yaz veya `expo-checkbox`             |
| Radio / segmentli seçim                              | `Pressable` grubuyla kendin yaz                             |
| Açılır liste (select)                                | `@react-native-picker/picker` veya bottom sheet içinde liste|
| Tarih / saat seçici                                  | `@react-native-community/datetimepicker`                    |
| Kaydırıcı (slider)                                   | `@react-native-community/slider`                            |
| Yerel bileşenler (SwiftUI / Jetpack Compose)         | `@expo/ui`                                                  |

### Basit checkbox

```tsx
function Checkbox({ checked, onChange, label }: { checked: boolean; onChange: (v: boolean) => void; label: string }) {
  return (
    <Pressable
      onPress={() => onChange(!checked)}
      style={{ flexDirection: "row", alignItems: "center", gap: 10 }}
      accessibilityRole="checkbox"
      accessibilityState={{ checked }}
      hitSlop={8}
    >
      <View style={[styles.box, checked && styles.boxChecked]}>
        {checked && <Text style={{ color: "white", fontWeight: "700" }}>✓</Text>}
      </View>
      <Text>{label}</Text>
    </Pressable>
  );
}
```

> `accessibilityRole="checkbox"` + `accessibilityState={{ checked }}` → ekran okuyucu "onay kutusu, işaretli" diye okur.

### React Hook Form ile bağlama (TextInput dışındaki her şey için aynı kalıp)

```tsx
<Controller
  control={control}
  name="acceptTerms"
  render={({ field: { value, onChange } }) => (
    <Checkbox checked={value} onChange={onChange} label="Kullanım koşullarını kabul ediyorum" />
  )}
/>
```

> 🌐 **React'te:** `<input type="checkbox">`, `type="radio"`, `<select>`, `type="date"`, `type="range"` **hazır** gelir. RN'de kütüphane veya kendin yazarsın.

---

## 9.10 Hareketler (Gestures)

- Kaydırarak silme, sürükle-bırak, iki parmakla yakınlaştırma gibi hareketler `Pressable`'ın ötesindedir.
- Standart kütüphane: **`react-native-gesture-handler`** (Expo şablonlarında genelde kurulu).
- Detaylar **Konu 15 (Animasyonlar)**'da Reanimated ile birlikte işlenecek.

---

## 9.11 Örnek: Kayıt Formu

> Gereken paketler: `npx expo install react-hook-form zod @hookform/resolvers expo-haptics`
> `components/FormInput.tsx` (9.8) kullanılır.

```tsx
import {
  View, Text, Pressable, ScrollView, KeyboardAvoidingView, Platform,
  ActivityIndicator, Alert, StyleSheet, Keyboard,
} from "react-native";
import { SafeAreaView } from "react-native-safe-area-context";
import { useForm, Controller } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";
import * as Haptics from "expo-haptics";
import { FormInput } from "@/components/FormInput";

// --- Şema ---
const schema = z
  .object({
    name: z.string().trim().min(2, "Ad en az 2 karakter olmalı"),
    email: z.email("Geçerli bir e-posta gir"),
    password: z
      .string()
      .min(8, "En az 8 karakter")
      .regex(/[A-Z]/, "En az bir büyük harf içermeli")
      .regex(/\d/, "En az bir rakam içermeli"),
    confirmPassword: z.string(),
    acceptTerms: z.boolean().refine(v => v, "Devam etmek için kabul etmelisin"),
  })
  .refine(d => d.password === d.confirmPassword, {
    message: "Şifreler eşleşmiyor",
    path: ["confirmPassword"],
  });

type FormValues = z.infer<typeof schema>;

// --- Sahte API ---
async function fakeSignUp(data: FormValues) {
  await new Promise(r => setTimeout(r, 1500));
  if (data.email === "test@test.com") throw new Error("EMAIL_TAKEN");
}

// --- Checkbox ---
function Checkbox({ checked, onChange, label }: { checked: boolean; onChange: (v: boolean) => void; label: string }) {
  return (
    <Pressable
      onPress={() => {
        Haptics.selectionAsync();
        onChange(!checked);
      }}
      style={styles.checkRow}
      accessibilityRole="checkbox"
      accessibilityState={{ checked }}
      hitSlop={8}
    >
      <View style={[styles.box, checked && styles.boxChecked]}>
        {checked && <Text style={styles.check}>✓</Text>}
      </View>
      <Text style={{ flex: 1 }}>{label}</Text>
    </Pressable>
  );
}

export default function SignUpScreen() {
  const {
    control,
    handleSubmit,
    setError,
    setFocus,
    reset,
    formState: { errors, isSubmitting },
  } = useForm<FormValues>({
    resolver: zodResolver(schema),
    mode: "onTouched",
    defaultValues: { name: "", email: "", password: "", confirmPassword: "", acceptTerms: false },
  });

  const onSubmit = async (data: FormValues) => {
    Keyboard.dismiss();
    try {
      await fakeSignUp(data);
      Haptics.notificationAsync(Haptics.NotificationFeedbackType.Success);
      Alert.alert("Hoş geldin 🎉", `${data.name}, hesabın oluşturuldu.`, [
        { text: "Tamam", onPress: () => reset() },
      ]);
    } catch (e) {
      Haptics.notificationAsync(Haptics.NotificationFeedbackType.Error);
      if ((e as Error).message === "EMAIL_TAKEN") {
        setError("email", { message: "Bu e-posta zaten kayıtlı" }); // sunucu hatasını alana bağla
        setFocus("email");
      } else {
        Alert.alert("Hata", "Bir şeyler ters gitti, tekrar dene.");
      }
    }
  };

  const onInvalid = () => Haptics.notificationAsync(Haptics.NotificationFeedbackType.Warning);

  return (
    <SafeAreaView style={styles.screen}>
      <KeyboardAvoidingView style={{ flex: 1 }} behavior={Platform.OS === "ios" ? "padding" : undefined}>
        <ScrollView
          contentContainerStyle={styles.container}
          keyboardShouldPersistTaps="handled"
          keyboardDismissMode="on-drag"
        >
          <Text style={styles.title}>Hesap oluştur</Text>
          <Text style={styles.subtitle}>Birkaç bilgiyle hemen başla.</Text>

          <FormInput
            control={control}
            name="name"
            label="Ad Soyad"
            placeholder="Ayşe Yılmaz"
            autoComplete="name"
            textContentType="name"
            returnKeyType="next"
            submitBehavior="submit"
            onSubmitEditing={() => setFocus("email")}
          />
          <FormInput
            control={control}
            name="email"
            label="E-posta"
            placeholder="ornek@mail.com"
            keyboardType="email-address"
            autoCapitalize="none"
            autoComplete="email"
            textContentType="emailAddress"
            returnKeyType="next"
            submitBehavior="submit"
            onSubmitEditing={() => setFocus("password")}
          />
          <FormInput
            control={control}
            name="password"
            label="Şifre"
            placeholder="En az 8 karakter"
            secureTextEntry
            autoComplete="new-password"
            textContentType="newPassword"
            returnKeyType="next"
            submitBehavior="submit"
            onSubmitEditing={() => setFocus("confirmPassword")}
          />
          <FormInput
            control={control}
            name="confirmPassword"
            label="Şifre (tekrar)"
            secureTextEntry
            autoComplete="new-password"
            textContentType="newPassword"
            returnKeyType="done"
            onSubmitEditing={handleSubmit(onSubmit, onInvalid)}
          />

          <Controller
            control={control}
            name="acceptTerms"
            render={({ field: { value, onChange } }) => (
              <Checkbox checked={value} onChange={onChange} label="Kullanım koşullarını okudum ve kabul ediyorum" />
            )}
          />
          {errors.acceptTerms && <Text style={styles.error}>{errors.acceptTerms.message}</Text>}

          <Pressable
            onPress={handleSubmit(onSubmit, onInvalid)}
            disabled={isSubmitting}
            android_ripple={{ color: "rgba(255,255,255,0.2)" }}
            style={({ pressed }) => [styles.button, (pressed || isSubmitting) && { opacity: 0.8 }]}
            accessibilityRole="button"
          >
            {isSubmitting ? <ActivityIndicator color="white" /> : <Text style={styles.buttonText}>Kayıt Ol</Text>}
          </Pressable>

          <Text style={styles.hint}>İpucu: "test@test.com" ile sunucu hatasını deneyebilirsin.</Text>
        </ScrollView>
      </KeyboardAvoidingView>
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, backgroundColor: "#f9fafb" },
  container: { padding: 20, gap: 16 },
  title: { fontSize: 28, fontWeight: "700" },
  subtitle: { color: "#6b7280", marginTop: -8 },
  checkRow: { flexDirection: "row", alignItems: "center", gap: 10 },
  box: {
    width: 22, height: 22, borderRadius: 6, borderWidth: 2, borderColor: "#9ca3af",
    alignItems: "center", justifyContent: "center",
  },
  boxChecked: { backgroundColor: "#2563eb", borderColor: "#2563eb" },
  check: { color: "white", fontWeight: "700", fontSize: 14 },
  error: { color: "#ef4444", fontSize: 13, marginTop: -8 },
  button: {
    backgroundColor: "#2563eb", padding: 16, borderRadius: 12, alignItems: "center",
    overflow: "hidden", marginTop: 8,
  },
  buttonText: { color: "white", fontSize: 16, fontWeight: "600" },
  hint: { color: "#9ca3af", fontSize: 12, textAlign: "center" },
});
```

### Örnekte kullanılan teknikler

| Teknik                                  | Nerede                                         |
| --------------------------------------- | ---------------------------------------------- |
| Zod şeması + `z.infer`                  | `schema`, `FormValues`                         |
| Alanlar arası kural                     | `refine` + `path: ["confirmPassword"]`         |
| Tekrar kullanılabilir alan              | `FormInput`                                    |
| Alan zinciri                            | `returnKeyType` + `submitBehavior` + `setFocus`|
| Autofill                                | `autoComplete` + `textContentType`             |
| Sunucu hatasını alana bağlama           | `setError("email", ...)`                       |
| Geçersiz gönderim geri bildirimi        | `handleSubmit(onSubmit, onInvalid)` + haptics  |
| Klavye yönetimi                         | `KeyboardAvoidingView`, `Keyboard.dismiss`, `keyboardDismissMode` |
| Özel giriş bileşeni + RHF               | `Checkbox` + `Controller`                      |
| Onay penceresi                          | `Alert.alert`                                  |

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Ortak olanlar

- Kontrollü form mantığı: values / errors / touched / submitting
- Hataları türetilmiş değer olarak hesaplamak
- **React Hook Form:** `useForm`, `handleSubmit`, `formState`, `rules`, `mode`, `reset`, `watch`, `setError`, `setFocus`
- **Zod:** şema, `z.infer`, `refine`, `zodResolver` (şema iki platform arasında paylaşılabilir)
- Tekrar kullanılabilir form alanı component'i
- Erişilebilirlik: rol ve durum bilgisi vermek

### ⚖️ Farklı olanlar

| Konu                                      | React (Web)                              | React Native                                                     |
| ----------------------------------------- | ---------------------------------------- | ---------------------------------------------------------------- |
| **Form elementi**                         | `<form onSubmit>`                        | Yok; `onPress={handleSubmit(onSubmit)}`                          |
| **Yerleşik doğrulama**                    | HTML5 (`required`, `type="email"`)       | Yok                                                              |
| **RHF bağlantısı**                        | `{...register("email")}`                 | `<Controller render={...}>`                                      |
| **Input değişikliği**                     | `onChange` + `e.target.value`            | `onChangeText`                                                   |
| **Alandan alana geçiş**                   | **Tab** tuşu, kendiliğinden              | `ref` + `returnKeyType` + `onSubmitEditing`                      |
| **Autofill**                              | `autocomplete="..."`                     | `autoComplete` + iOS `textContentType`                           |
| **Klavye**                                | Tarayıcı halleder                        | `Keyboard.dismiss`, `KeyboardAvoidingView`, keyboard-controller  |
| **Checkbox, radio, select, tarih, slider**| HTML'de hazır                            | Kendin yaz / kütüphane                                           |
| **Onay penceresi**                        | `confirm()` → senkron `true/false`       | `Alert.alert` → buton callback'leri                              |
| **Dokunma geri bildirimi**                | `:active`, CSS                           | `pressed`, `android_ripple`, `expo-haptics`                      |

### Aynı alanın iki hali

```tsx
// React (Web)
<form onSubmit={handleSubmit(onSubmit)}>
  <input {...register("email")} type="email" autoComplete="email" />
  {errors.email && <span>{errors.email.message}</span>}
  <button type="submit">Gönder</button>
</form>

// React Native
<View>
  <Controller
    control={control}
    name="email"
    render={({ field: { onChange, onBlur, value } }) => (
      <TextInput
        value={value}
        onChangeText={onChange}
        onBlur={onBlur}
        keyboardType="email-address"
        autoComplete="email"
        autoCapitalize="none"
      />
    )}
  />
  {errors.email && <Text>{errors.email.message}</Text>}
  <Pressable onPress={handleSubmit(onSubmit)}>
    <Text>Gönder</Text>
  </Pressable>
</View>
```

---

## Özet

- **Dokunma geri bildirimi:** `pressed`, `android_ripple`, `expo-haptics` (anlamlı anlarda).
- **Alert.alert:** yerel onay/bilgi penceresi; sonuç callback ile gelir.
- **TextInput:** `autoComplete` + `textContentType` ile autofill; `ref` + `returnKeyType` + `submitBehavior` + `onSubmitEditing` ile alan zinciri.
- **Klavye:** `Keyboard.dismiss`, `keyboardShouldPersistTaps`, `keyboardDismissMode`, `KeyboardAvoidingView` + `ScrollView`; tutarlılık için `react-native-keyboard-controller`.
- **Elle form:** values / errors (türetilmiş) / touched / submitting.
- **React Hook Form:** RN'de `register` yerine **`Controller`**; `handleSubmit` `onPress`'e verilir; mobilde `mode: "onTouched"`.
- **Zod:** şema + `z.infer` ile tek kaynaktan tip; `refine` + `path` ile alanlar arası kural; `zodResolver`.
- **FormInput:** generic, `fieldState.error` ve `field.ref` kullanan tekrar kullanılabilir alan.
- Checkbox, select, tarih vb. **hazır değildir** → kendin yaz veya kütüphane.
- Hareketler → `react-native-gesture-handler` (Konu 15).

---

**Önceki konu:** [08 - Listeler](./08-listeler.md) | **Sonraki konu:** [10 - Navigasyon (Expo Router)](./10-navigasyon.md)
