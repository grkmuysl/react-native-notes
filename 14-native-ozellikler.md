# 14 - Native Özellikler

> Kısa formül: **"Web'de tarayıcının izin verdiği kadarına erişirsin; mobilde cihazın neredeyse tamamına erişirsin — karşılığında her erişimi kullanıcıya açıklamak ve izinleri dikkatle yönetmek zorundasın."**
>
> Tüm `expo-*` paketlerinin ortak kalıbı: **izin iste → kullan → sonucu işle.**
>
> 📌 **Expo Go notu:** Uzak (push) bildirimler ve iOS'ta Face ID Expo Go'da çalışmaz; development build gerekir (Konu 17).

## İçindekiler

- [14.1 İzin Sistemi](#141-i̇zin-permission-sistemi-)
- [14.2 Fotoğraf Seçme ve Çekme: expo-image-picker](#142-galeriden-fotoğraf-seçme-ve-fotoğraf-çekme-expo-image-picker)
- [14.3 Uygulama İçi Kamera ve QR: expo-camera](#143-uygulama-içi-kamera-ve-qr-okuma-expo-camera)
- [14.4 Konum: expo-location](#144-konum-expo-location)
- [14.5 Bildirimler: expo-notifications](#145-bildirimler-expo-notifications-)
- [14.6 Biyometrik Doğrulama](#146-biyometrik-doğrulama-expo-local-authentication)
- [14.7 Paylaşma, Pano, Bağlantılar](#147-paylaşma-pano-bağlantılar)
- [14.8 Cihaz ve Uygulama Bilgisi](#148-cihaz-ve-uygulama-bilgisi)
- [14.9 Örnek: Anı Defteri](#149-örnek-anı-defteri)
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

## 14.1 İzin (Permission) Sistemi ⭐

```tsx
// Hook ile (component içinde)
const [permission, requestPermission] = useCameraPermissions();

// Fonksiyon ile (herhangi bir yerde)
const { status, granted, canAskAgain } = await Location.requestForegroundPermissionsAsync();
const current = await Location.getForegroundPermissionsAsync(); // yalnızca durumu oku
```

| Alan          | Anlamı                                                         |
| ------------- | -------------------------------------------------------------- |
| `status`      | `"granted"`, `"denied"`, `"undetermined"` (henüz sorulmadı)    |
| `granted`     | İzin verildi mi?                                               |
| `canAskAgain` | Sistem izin penceresi tekrar gösterilebilir mi?                |

### ⚠️ Kritik kural

Sistem izin penceresini genelde **bir kez** gösterir. Reddedilirse `canAskAgain: false` olur → tek yol **Ayarlar**:

```tsx
import { Linking, Alert } from "react-native";

async function ensureLocationPermission(): Promise<boolean> {
  const { granted, canAskAgain } = await Location.requestForegroundPermissionsAsync();
  if (granted) return true;

  if (!canAskAgain) {
    Alert.alert(
      "Konum izni gerekli",
      "Yakındaki mağazaları göstermek için konum iznini Ayarlar'dan açabilirsin.",
      [
        { text: "Vazgeç", style: "cancel" },
        { text: "Ayarları Aç", onPress: () => Linking.openSettings() },
      ]
    );
  }
  return false;
}
```

### İyi uygulamalar

- **Bağlam içinde iste:** Açılışta beş izin birden isteme; kullanıcı ilgili butona bastığında iste.
- **Önce açıkla:** Sistem penceresinden önce kendi ekranında kısa bir neden göster → izin oranı artar.
- **Reddi zarifçe karşıla:** İzin olmadan da uygulamanın geri kalanı çalışmalı.

### İzin açıklama metinleri (iOS) — `app.json`

```json
{
  "expo": {
    "plugins": [
      ["expo-camera", { "cameraPermission": "Anılarına fotoğraf eklemek için kameraya erişiyoruz." }],
      ["expo-image-picker", { "photosPermission": "Anılarına galeriden fotoğraf eklemek için." }],
      ["expo-location", { "locationWhenInUsePermission": "Anının nerede yazıldığını kaydetmek için." }]
    ]
  }
}
```

- Belirsiz metinler App Store incelemesinde **reddedilme** sebebidir.
- Build sırasında native projeye yazılır; Expo Go'da Expo Go'nun kendi metinleri görünür.

> 🌐 **React'te:** Web'de de izin vardır (`navigator.permissions`, tarayıcı penceresi); ancak açıklama metni verilemez ve izin site bazında tarayıcı tarafından yönetilir. Mobilde açıklama **zorunludur**, reddedilen izin yalnızca Ayarlar'dan açılır.

---

## 14.2 Galeriden Fotoğraf Seçme ve Fotoğraf Çekme: expo-image-picker

```bash
npx expo install expo-image-picker
```

```tsx
import * as ImagePicker from "expo-image-picker";

// Galeriden seç
async function pickImage() {
  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ["images"], // ["images", "videos"] da olabilir
    allowsEditing: true,    // kırpma ekranı
    aspect: [1, 1],         // kırpma oranı (Android)
    quality: 0.8,           // 0–1 sıkıştırma
  });

  if (!result.canceled) {
    const asset = result.assets[0];
    console.log(asset.uri, asset.width, asset.height, asset.fileSize);
  }
}

// Sistem kamerasıyla çek
async function takePhoto() {
  const { granted } = await ImagePicker.requestCameraPermissionsAsync();
  if (!granted) return;

  const result = await ImagePicker.launchCameraAsync({ allowsEditing: true, quality: 0.8 });
  if (!result.canceled) setImage(result.assets[0].uri);
}
```

### Önemli noktalar

- Galeri için çoğu durumda **izin gerekmez** (sistem seçicisi açılır, yalnızca seçilen paylaşılır).
- Sonuç: `canceled` + `assets` dizisi; `allowsMultipleSelection: true` ile çoklu seçim.
- `quality` ile küçült; telefon fotoğrafları 5–10 MB olabilir.
- Dönen `uri` genelde **geçici (cache)**; kalıcı için `Paths.document`'e kopyala (Konu 13.8).

### Sunucuya yükleme

```tsx
const form = new FormData();
form.append("photo", {
  uri: asset.uri,
  name: asset.fileName ?? "photo.jpg",
  type: asset.mimeType ?? "image/jpeg",
} as any); // RN'de dosya için { uri, name, type } objesi

await fetch(`${API_URL}/upload`, { method: "POST", body: form });
// Content-Type başlığını ELLE verme; boundary'yi fetch ekler
```

> 🌐 **React'te:** `<input type="file" accept="image/*" capture="environment">`. Web'de `FormData`'ya `File`/`Blob`, RN'de `{ uri, name, type }` eklenir.

---

## 14.3 Uygulama İçi Kamera ve QR Okuma: expo-camera

```bash
npx expo install expo-camera
```

```tsx
import { CameraView, useCameraPermissions, type BarcodeScanningResult } from "expo-camera";
import { useRef, useState } from "react";
import { View, Text, Pressable, StyleSheet } from "react-native";

export default function Scanner() {
  const [permission, requestPermission] = useCameraPermissions();
  const [scanned, setScanned] = useState<string | null>(null);
  const cameraRef = useRef<CameraView>(null);

  if (!permission) return <View />; // izin durumu yükleniyor

  if (!permission.granted) {
    return (
      <View style={styles.center}>
        <Text>QR okumak için kamera izni gerekiyor.</Text>
        <Pressable onPress={requestPermission} style={styles.btn}>
          <Text style={{ color: "white" }}>İzin ver</Text>
        </Pressable>
      </View>
    );
  }

  const handleScan = ({ data }: BarcodeScanningResult) => {
    if (scanned) return;
    setScanned(data);
  };

  const takePicture = async () => {
    const photo = await cameraRef.current?.takePictureAsync({ quality: 0.7 });
    console.log(photo?.uri);
  };

  return (
    <View style={{ flex: 1 }}>
      <CameraView
        ref={cameraRef}
        style={{ flex: 1 }}
        facing="back"
        barcodeScannerSettings={{ barcodeTypes: ["qr", "ean13"] }}
        onBarcodeScanned={scanned ? undefined : handleScan}
      />
      {scanned && (
        <Pressable style={styles.result} onPress={() => setScanned(null)}>
          <Text>Okunan: {scanned} (tekrar taramak için dokun)</Text>
        </Pressable>
      )}
    </View>
  );
}

const styles = StyleSheet.create({
  center: { flex: 1, alignItems: "center", justifyContent: "center", gap: 12, padding: 24 },
  btn: { backgroundColor: "#2563eb", paddingHorizontal: 20, paddingVertical: 10, borderRadius: 8 },
  result: { position: "absolute", bottom: 40, left: 16, right: 16, backgroundColor: "white", padding: 16, borderRadius: 12 },
});
```

### Dikkat edilecekler

- Aynı anda yalnızca **bir** kamera önizlemesi aktif olabilir → ekrandan çıkınca kapat: `isFocused && <CameraView />` (`useIsFocused`, Konu 10.12).
- Okuduktan sonra `onBarcodeScanned`'i `undefined` yap → aynı kod onlarca kez tetiklenmez.
- Simülatörde gerçek kamera yok → **gerçek cihazda** test edilir.

### image-picker mi, camera mı?

|                  | image-picker `launchCameraAsync`  | expo-camera `CameraView`           |
| ---------------- | --------------------------------- | ---------------------------------- |
| **Arayüz**       | Sistemin kamera ekranı            | Senin tasarladığın ekran           |
| **Emek**         | Çok az                            | Daha fazla                         |
| **QR / barkod**  | ❌                                | ✅                                 |
| **Ne zaman**     | "Bir fotoğraf çek ve getir"       | Özel çekim, tarayıcı, filtre       |

> 🌐 **React'te:** `navigator.mediaDevices.getUserMedia({ video: true })` + `<video>`; QR için `BarcodeDetector` (sınırlı destek) veya kütüphane.

---

## 14.4 Konum: expo-location

```bash
npx expo install expo-location
```

```tsx
import * as Location from "expo-location";

// 1) İzin
const { granted } = await Location.requestForegroundPermissionsAsync();
if (!granted) return;

// 2) Hızlı ama belki eski konum
const last = await Location.getLastKnownPositionAsync();

// 3) Güncel konum
const position = await Location.getCurrentPositionAsync({
  accuracy: Location.Accuracy.Balanced, // Lowest | Low | Balanced | High | Highest | BestForNavigation
});
const { latitude, longitude } = position.coords;

// 4) Koordinattan adres (reverse geocoding)
const [place] = await Location.reverseGeocodeAsync({ latitude, longitude });
console.log(place.city, place.district, place.street);

// 5) Adresten koordinat
const results = await Location.geocodeAsync("Galata Kulesi, İstanbul");
```

### Canlı takip

```tsx
useEffect(() => {
  let sub: Location.LocationSubscription | null = null;

  (async () => {
    const { granted } = await Location.requestForegroundPermissionsAsync();
    if (!granted) return;
    sub = await Location.watchPositionAsync(
      { accuracy: Location.Accuracy.High, distanceInterval: 10 }, // 10 m'de bir
      pos => setCoords(pos.coords)
    );
  })();

  return () => sub?.remove(); // ⚠️ cleanup şart — yoksa pil biter
}, []);
```

### Önemli noktalar

- **Doğruluk = pil.** Şehir göstermek için `Balanced` / `Low` yeterli.
- **Arka plan konumu** (`requestBackgroundPermissionsAsync` + `expo-task-manager`) ayrı izin + development build gerektirir; mağazalarda sıkı denetlenir.
- **Harita:** `react-native-maps` (Expo Go'da çalışır) veya `expo-maps` (development build).

> 🌐 **React'te:** `navigator.geolocation.getCurrentPosition()` / `watchPosition()`. Reverse geocoding web'de yerleşik değildir (harici API); mobilde işletim sistemi servisi kullanılır.

---

## 14.5 Bildirimler: expo-notifications ⭐

|                    | Yerel (local) bildirim                        | Uzak (push) bildirim                              |
| ------------------ | --------------------------------------------- | ------------------------------------------------- |
| **Kim gönderir?**  | Uygulamanın kendisi, cihazda zamanlar         | **Sunucun** (Expo Push / FCM / APNs)              |
| **Örnek**          | "Her gün 21:00'de günlüğünü yaz"              | "Siparişin kargoya verildi", yeni mesaj           |
| **İnternet**       | Gerekmez                                      | Gerekir                                           |
| **Expo Go**        | ✅                                            | ❌ (SDK 53+ Android'de; development build gerekir) |

```bash
npx expo install expo-notifications expo-device
```

### Kurulum

```tsx
// lib/notifications.ts
import * as Notifications from "expo-notifications";
import { Platform } from "react-native";

// Uygulama AÇIKKEN bildirim gelirse
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowBanner: true, // üstte banner
    shouldShowList: true,   // bildirim merkezinde listele
    shouldPlaySound: false,
    shouldSetBadge: false,
  }),
});

export async function setupNotifications(): Promise<boolean> {
  // Android 8+: bildirimler bir "kanal"a ait olmalı
  if (Platform.OS === "android") {
    await Notifications.setNotificationChannelAsync("reminders", {
      name: "Hatırlatıcılar",
      importance: Notifications.AndroidImportance.HIGH,
    });
  }

  const { granted } = await Notifications.requestPermissionsAsync();
  return granted;
}
```

### Yerel bildirim zamanlamak

```tsx
// 5 saniye sonra
await Notifications.scheduleNotificationAsync({
  content: {
    title: "Hatırlatma ⏰",
    body: "Bugünkü anını yazmayı unutma!",
    data: { url: "/memories/new" }, // dokununca açılacak ekran
  },
  trigger: { type: Notifications.SchedulableTriggerInputTypes.TIME_INTERVAL, seconds: 5 },
});

// Her gün 21:00
await Notifications.scheduleNotificationAsync({
  content: { title: "Günlük zamanı ✍️", body: "Bugün neler oldu?" },
  trigger: { type: Notifications.SchedulableTriggerInputTypes.DAILY, hour: 21, minute: 0 },
});

// Hemen göster
await Notifications.scheduleNotificationAsync({ content: { title: "Kaydedildi" }, trigger: null });

// Yönetim
const all = await Notifications.getAllScheduledNotificationsAsync();
await Notifications.cancelScheduledNotificationAsync(id); // schedule... id döndürür
await Notifications.cancelAllScheduledNotificationsAsync();
```

### Bildirime dokununca ekran açmak (Expo Router)

```tsx
// hooks/useNotificationObserver.ts
import { useEffect } from "react";
import * as Notifications from "expo-notifications";
import { useRouter } from "expo-router";

export function useNotificationObserver() {
  const router = useRouter();

  useEffect(() => {
    function redirect(notification: Notifications.Notification) {
      const url = notification.request.content.data?.url;
      if (typeof url === "string") {
        router.push(url);
        Notifications.clearLastNotificationResponse();
      }
    }

    // Uygulama kapalıyken bildirime dokunularak açıldıysa
    Notifications.getLastNotificationResponseAsync().then(response => {
      if (response?.notification) redirect(response.notification);
    });

    // Uygulama açıkken / arka plandayken dokunulursa
    const sub = Notifications.addNotificationResponseReceivedListener(response => {
      redirect(response.notification);
    });

    return () => sub.remove();
  }, [router]);
}
```

```tsx
// app/_layout.tsx
export default function RootLayout() {
  useNotificationObserver();
  return <Stack />;
}
```

- Uygulama açıkken gelen bildirimi dinlemek: `Notifications.addNotificationReceivedListener(...)`.

### Push bildirim akışı (kısa)

```
1. İzin → Expo push token:
     const token = (await Notifications.getExpoPushTokenAsync({ projectId })).data;
     // "ExponentPushToken[xxxxxxxx]"
2. Token kendi sunucuna kaydedilir (kullanıcıyla eşleştirilerek)
3. Sunucu Expo Push API'sine (veya FCM / APNs'e) istek atar
4. Bildirim cihaza ulaşır
```

- Gereksinimler: gerçek cihaz, EAS `projectId`, Android için Firebase, iOS için Apple Developer hesabı (Konu 17).

> 🌐 **React'te:** `Notification` API (yerel) ve Service Worker + Push API (uzak); iOS Safari'de web push yalnızca ana ekrana eklenmiş PWA'larda. Mobilde zamanlama, kanallar, rozet, bildirimden ekran açma çok daha güçlüdür.

---

## 14.6 Biyometrik Doğrulama: expo-local-authentication

```bash
npx expo install expo-local-authentication
```

```tsx
import * as LocalAuthentication from "expo-local-authentication";

async function unlockWithBiometrics(): Promise<boolean> {
  const hasHardware = await LocalAuthentication.hasHardwareAsync(); // sensör var mı?
  const isEnrolled = await LocalAuthentication.isEnrolledAsync();   // kayıtlı biyometri var mı?
  if (!hasHardware || !isEnrolled) return true;                     // yoksa başka yöntem (PIN)

  const result = await LocalAuthentication.authenticateAsync({
    promptMessage: "Anılarını açmak için doğrula",
    cancelLabel: "Vazgeç",
    fallbackLabel: "Şifre kullan", // iOS: başarısızsa cihaz şifresi
  });

  return result.success;
}
```

- iOS Face ID için `app.json`: `["expo-local-authentication", { "faceIDPermission": "..." }]`.
- iOS'ta **Face ID Expo Go'da çalışmaz** → development build (Touch ID ve Android parmak izi Expo Go'da test edilebilir).
- Biyometri **yerel bir kilit**tir; sunucu oturumunun yerine geçmez.
- Yaygın kalıp: token SecureStore'da (13.5) + açılışta / arka plandan dönüşte (`AppState`, 7.7) biyometri. SecureStore `requireAuthentication` ikisini birleştirir.

> 🌐 **React'te:** Karşılığı **WebAuthn / Passkeys** (sunucuyla çalışan kimlik doğrulama protokolü). "Yalnızca cihazda doğrula ve kilidi aç" kullanımının basit web karşılığı yoktur.

---

## 14.7 Paylaşma, Pano, Bağlantılar

### Paylaşma

```tsx
import { Share } from "react-native";
import * as Sharing from "expo-sharing";

// Metin / link (sistem paylaşım menüsü)
await Share.share({
  message: "Bu ürüne bak: https://magazam.com/product/42",
  url: "https://magazam.com/product/42", // iOS'ta ayrı alan
});

// Dosya (resim, PDF)
if (await Sharing.isAvailableAsync()) {
  await Sharing.shareAsync(photoUri, { mimeType: "image/jpeg", dialogTitle: "Anını paylaş" });
}
```

### Pano

```bash
npx expo install expo-clipboard
```

```tsx
import * as Clipboard from "expo-clipboard";

await Clipboard.setStringAsync("INDIRIM20");
const text = await Clipboard.getStringAsync();
```

> Kopyaladıktan sonra kullanıcıya geri bildirim ver (titreşim / kısa mesaj).

### Diğer uygulamaları açmak: Linking

```tsx
import { Linking } from "react-native";

Linking.openURL("tel:+905551112233");                     // telefon
Linking.openURL("sms:+905551112233");                     // SMS
Linking.openURL("mailto:destek@magazam.com?subject=Yardım");
Linking.openURL("https://wa.me/905551112233");            // WhatsApp
Linking.openURL(`https://maps.apple.com/?q=${encodeURIComponent("Galata Kulesi")}`);
Linking.openSettings();                                   // uygulama ayarları

const canOpen = await Linking.canOpenURL("instagram://"); // uygulama yüklü mü?
```

### Uygulama içi tarayıcı

```bash
npx expo install expo-web-browser
```

```tsx
import * as WebBrowser from "expo-web-browser";

await WebBrowser.openBrowserAsync("https://magazam.com/kvkk");
```

- iOS'ta Safari View Controller, Android'de Chrome Custom Tabs → güvenli, tarayıcı oturumu ve şifre yöneticisi kullanılabilir.
- İçerik gömmek gerekiyorsa `react-native-webview` (mümkünse native ekran tercih edilir).

> 🌐 **React'te:** `navigator.share()`, `navigator.clipboard.writeText()`, `<a href="tel:...">`, `window.open()`. Web'de tarayıcı desteğine bağlı; mobilde her zaman vardır.

---

## 14.8 Cihaz ve Uygulama Bilgisi

```bash
npx expo install expo-device expo-application
```

```tsx
import * as Device from "expo-device";
import * as Application from "expo-application";
import Constants from "expo-constants";

Device.isDevice;                         // gerçek cihaz mı? (simülatörde false)
Device.brand;                            // "Apple", "Samsung"
Device.modelName;                        // "iPhone 17 Pro"
Device.osName;                           // "iOS", "Android"
Device.osVersion;                        // "27.0"

Application.nativeApplicationVersion;    // "1.4.0"
Application.nativeBuildVersion;          // "42"

Constants.expoConfig?.extra;             // app.json "extra" alanı
```

**Kullanım alanları:** hata raporlarına cihaz bilgisi, "Uygulama sürümü" satırı, simülatörde push token almamak, destek e-postasını otomatik doldurmak.

### Diğer faydalı paketler

| Paket                          | Ne işe yarar?                                             |
| ------------------------------ | --------------------------------------------------------- |
| `expo-haptics`                 | Titreşim geri bildirimi (Konu 9)                          |
| `expo-keep-awake`              | Ekranın kapanmasını engelle                               |
| `expo-screen-orientation`      | Ekran yönünü kilitle / değiştir                           |
| `expo-brightness`              | Ekran parlaklığı (QR bilet gösterirken)                   |
| `expo-media-library`           | Galeriye kaydet, albümlere eriş                           |
| `expo-contacts`, `expo-calendar` | Rehber ve takvim                                        |
| `expo-sensors`                 | İvmeölçer, jiroskop, adımsayar, barometre                 |
| `expo-audio`, `expo-video`     | Ses kaydı / çalma, video oynatma                          |
| `expo-document-picker`         | PDF ve diğer dosyaları seçme                              |
| `expo-network`                 | Ağ durumu (Konu 11.7)                                     |

> Her paket aynı kalıbı izler: `npx expo install` → gerekiyorsa `app.json` izin metni → izin → kullan. Paket sayfasındaki "Expo Go'da var mı" bilgisine bakmayı alışkanlık edin.

> 🌐 **React'te:** `navigator.userAgent` (kaba cihaz bilgisi); Wake Lock, Screen Orientation, Device Orientation API'leri — çoğu sınırlı veya tarayıcıya bağlı.

---

## 14.9 Örnek: Anı Defteri

Fotoğraf (galeri / kamera) + otomatik konum + kalıcı saklama + paylaşma + günlük hatırlatıcı + biyometrik kilit.

```bash
npx expo install expo-image-picker expo-location expo-notifications expo-local-authentication \
  expo-sharing expo-file-system expo-image zustand @react-native-async-storage/async-storage
```

### `app.json` (ilgili kısım)

```json
{
  "expo": {
    "plugins": [
      ["expo-image-picker", {
        "photosPermission": "Anılarına galeriden fotoğraf eklemek için.",
        "cameraPermission": "Anılarına fotoğraf çekip eklemek için."
      }],
      ["expo-location", { "locationWhenInUsePermission": "Anının nerede yazıldığını kaydetmek için." }],
      ["expo-local-authentication", { "faceIDPermission": "Anı defterini korumak için Face ID kullanıyoruz." }],
      "expo-notifications"
    ]
  }
}
```

### `stores/memories.ts`

```tsx
import { create } from "zustand";
import { persist, createJSONStorage } from "zustand/middleware";
import AsyncStorage from "@react-native-async-storage/async-storage";

export type Memory = {
  id: string;
  text: string;
  photoUri: string | null;
  place: string | null;
  createdAt: number;
};

type MemoriesState = {
  memories: Memory[];
  add: (m: Omit<Memory, "id" | "createdAt">) => void;
  remove: (id: string) => void;
};

export const useMemories = create<MemoriesState>()(
  persist(
    set => ({
      memories: [],
      add: m =>
        set(s => ({ memories: [{ ...m, id: Date.now().toString(), createdAt: Date.now() }, ...s.memories] })),
      remove: id => set(s => ({ memories: s.memories.filter(m => m.id !== id) })),
    }),
    {
      name: "memories",
      storage: createJSONStorage(() => AsyncStorage),
      partialize: s => ({ memories: s.memories }),
    }
  )
);
```

### `lib/native.ts` — native işlemler tek yerde

```tsx
import * as ImagePicker from "expo-image-picker";
import * as Location from "expo-location";
import * as Notifications from "expo-notifications";
import * as LocalAuthentication from "expo-local-authentication";
import { File, Directory, Paths } from "expo-file-system";
import { Alert, Linking, Platform } from "react-native";

// Geçici fotoğrafı kalıcı klasöre kopyala (Konu 13.8)
function persistPhoto(tempUri: string): string {
  const dir = new Directory(Paths.document, "memories");
  if (!dir.exists) dir.create();
  const source = new File(tempUri);
  const target = new File(dir, `${Date.now()}.jpg`);
  source.copy(target);
  return target.uri;
}

export async function pickPhoto(fromCamera: boolean): Promise<string | null> {
  if (fromCamera) {
    const { granted, canAskAgain } = await ImagePicker.requestCameraPermissionsAsync();
    if (!granted) {
      if (!canAskAgain) {
        Alert.alert("Kamera izni kapalı", "Ayarlar'dan açabilirsin.", [
          { text: "Vazgeç", style: "cancel" },
          { text: "Ayarlar", onPress: () => Linking.openSettings() },
        ]);
      }
      return null;
    }
  }

  const options: ImagePicker.ImagePickerOptions = { mediaTypes: ["images"], allowsEditing: true, quality: 0.7 };
  const result = fromCamera
    ? await ImagePicker.launchCameraAsync(options)
    : await ImagePicker.launchImageLibraryAsync(options);

  return result.canceled ? null : persistPhoto(result.assets[0].uri);
}

export async function getPlaceName(): Promise<string | null> {
  const { granted } = await Location.requestForegroundPermissionsAsync();
  if (!granted) return null;

  const pos =
    (await Location.getLastKnownPositionAsync()) ??
    (await Location.getCurrentPositionAsync({ accuracy: Location.Accuracy.Balanced }));

  const [place] = await Location.reverseGeocodeAsync(pos.coords);
  if (!place) return null;
  return [place.district, place.city].filter(Boolean).join(", ");
}

Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowBanner: true,
    shouldShowList: true,
    shouldPlaySound: false,
    shouldSetBadge: false,
  }),
});

export async function scheduleDailyReminder(hour = 21): Promise<boolean> {
  if (Platform.OS === "android") {
    await Notifications.setNotificationChannelAsync("reminders", {
      name: "Hatırlatıcılar",
      importance: Notifications.AndroidImportance.HIGH,
    });
  }
  const { granted } = await Notifications.requestPermissionsAsync();
  if (!granted) return false;

  await Notifications.cancelAllScheduledNotificationsAsync(); // eski hatırlatıcıyı kaldır
  await Notifications.scheduleNotificationAsync({
    content: { title: "Bugün neler oldu? ✍️", body: "Anı defterine bir satır ekle.", data: { url: "/" } },
    trigger: { type: Notifications.SchedulableTriggerInputTypes.DAILY, hour, minute: 0 },
  });
  return true;
}

export async function authenticate(): Promise<boolean> {
  const [hasHardware, isEnrolled] = await Promise.all([
    LocalAuthentication.hasHardwareAsync(),
    LocalAuthentication.isEnrolledAsync(),
  ]);
  if (!hasHardware || !isEnrolled) return true; // biyometri yoksa kilitleme
  const { success } = await LocalAuthentication.authenticateAsync({ promptMessage: "Anı defterini aç" });
  return success;
}
```

### `app/index.tsx`

```tsx
import { useEffect, useState } from "react";
import {
  View, Text, TextInput, Pressable, FlatList, ActivityIndicator, Alert, Share, StyleSheet,
} from "react-native";
import { Image } from "expo-image";
import * as Sharing from "expo-sharing";
import { useMemories, type Memory } from "@/stores/memories";
import { pickPhoto, getPlaceName, scheduleDailyReminder, authenticate } from "@/lib/native";

export default function MemoriesScreen() {
  const [unlocked, setUnlocked] = useState(false);
  const { memories, add, remove } = useMemories();

  const [text, setText] = useState("");
  const [photoUri, setPhotoUri] = useState<string | null>(null);
  const [place, setPlace] = useState<string | null>(null);
  const [locating, setLocating] = useState(false);

  // Açılışta biyometrik kilit
  useEffect(() => {
    authenticate().then(setUnlocked);
  }, []);

  const addPhoto = () =>
    Alert.alert("Fotoğraf ekle", undefined, [
      { text: "Kamera", onPress: async () => setPhotoUri(await pickPhoto(true)) },
      { text: "Galeri", onPress: async () => setPhotoUri(await pickPhoto(false)) },
      { text: "Vazgeç", style: "cancel" },
    ]);

  const addLocation = async () => {
    setLocating(true);
    try {
      setPlace(await getPlaceName());
    } finally {
      setLocating(false);
    }
  };

  const save = () => {
    if (!text.trim()) return;
    add({ text: text.trim(), photoUri, place });
    setText("");
    setPhotoUri(null);
    setPlace(null);
  };

  const shareMemory = async (m: Memory) => {
    if (m.photoUri && (await Sharing.isAvailableAsync())) {
      await Sharing.shareAsync(m.photoUri, { dialogTitle: m.text });
    } else {
      await Share.share({ message: `${m.text}${m.place ? ` — ${m.place}` : ""}` });
    }
  };

  if (!unlocked) {
    return (
      <View style={styles.center}>
        <Text style={{ fontSize: 48 }}>🔒</Text>
        <Pressable style={styles.primary} onPress={() => authenticate().then(setUnlocked)}>
          <Text style={styles.primaryText}>Kilidi Aç</Text>
        </Pressable>
      </View>
    );
  }

  return (
    <FlatList
      data={memories}
      keyExtractor={m => m.id}
      contentInsetAdjustmentBehavior="automatic"
      contentContainerStyle={{ padding: 16, gap: 12 }}
      keyboardShouldPersistTaps="handled"
      ListHeaderComponent={
        <View style={styles.composer}>
          <TextInput
            value={text}
            onChangeText={setText}
            placeholder="Bugün aklında kalan bir an..."
            multiline
            style={styles.input}
          />
          {photoUri && <Image source={photoUri} style={styles.preview} contentFit="cover" />}
          {place && <Text style={styles.place}>📍 {place}</Text>}

          <View style={styles.row}>
            <Pressable style={styles.chip} onPress={addPhoto}>
              <Text>📷 Fotoğraf</Text>
            </Pressable>
            <Pressable style={styles.chip} onPress={addLocation} disabled={locating}>
              {locating ? <ActivityIndicator /> : <Text>📍 Konum</Text>}
            </Pressable>
            <Pressable
              style={styles.chip}
              onPress={async () =>
                Alert.alert(
                  (await scheduleDailyReminder()) ? "Her gün 21:00'de hatırlatacağım 🔔" : "Bildirim izni verilmedi"
                )
              }
            >
              <Text>🔔</Text>
            </Pressable>
          </View>

          <Pressable
            style={[styles.primary, !text.trim() && { opacity: 0.5 }]}
            onPress={save}
            disabled={!text.trim()}
          >
            <Text style={styles.primaryText}>Kaydet</Text>
          </Pressable>
        </View>
      }
      ListEmptyComponent={<Text style={styles.empty}>İlk anını yaz ✨</Text>}
      renderItem={({ item }) => (
        <Pressable
          style={styles.card}
          onPress={() => shareMemory(item)}
          onLongPress={() =>
            Alert.alert("Anıyı sil", undefined, [
              { text: "Vazgeç", style: "cancel" },
              { text: "Sil", style: "destructive", onPress: () => remove(item.id) },
            ])
          }
        >
          {item.photoUri && <Image source={item.photoUri} style={styles.cardImage} contentFit="cover" />}
          <View style={{ padding: 12, gap: 4 }}>
            <Text style={{ fontSize: 16 }}>{item.text}</Text>
            <Text style={styles.meta}>
              {new Date(item.createdAt).toLocaleDateString("tr-TR", { day: "numeric", month: "long" })}
              {item.place ? `  ·  📍 ${item.place}` : ""}
            </Text>
          </View>
        </Pressable>
      )}
    />
  );
}

const styles = StyleSheet.create({
  center: { flex: 1, alignItems: "center", justifyContent: "center", gap: 16 },
  composer: { backgroundColor: "white", borderRadius: 16, padding: 14, gap: 10, marginBottom: 8 },
  input: { minHeight: 70, fontSize: 16, textAlignVertical: "top" },
  preview: { width: "100%", aspectRatio: 4 / 3, borderRadius: 12 },
  place: { color: "#6b7280" },
  row: { flexDirection: "row", gap: 8 },
  chip: {
    backgroundColor: "#f3f4f6", paddingHorizontal: 12, paddingVertical: 8,
    borderRadius: 20, minWidth: 44, alignItems: "center",
  },
  primary: { backgroundColor: "#7c3aed", padding: 14, borderRadius: 12, alignItems: "center" },
  primaryText: { color: "white", fontWeight: "600", fontSize: 16 },
  empty: { textAlign: "center", color: "#9ca3af", marginTop: 24 },
  card: { backgroundColor: "white", borderRadius: 16, overflow: "hidden" },
  cardImage: { width: "100%", aspectRatio: 16 / 9 },
  meta: { color: "#9ca3af", fontSize: 13 },
});
```

### Örnekte kullanılan teknikler

| Teknik                                     | Nerede                                                  |
| ------------------------------------------ | ------------------------------------------------------- |
| Bağlam içinde izin                         | Her native işlem butona basınca izin ister              |
| Reddedilen izin → Ayarlar                  | `canAskAgain` + `Linking.openSettings()`                |
| Geçici fotoğrafı kalıcı yapma              | `persistPhoto` (cache → `Paths.document`)               |
| Pil dostu konum                            | Önce `getLastKnownPositionAsync`, sonra `Balanced`      |
| Reverse geocoding                          | `reverseGeocodeAsync` → "Kadıköy, İstanbul"             |
| Günlük yerel bildirim                      | `DAILY` trigger + Android kanalı                        |
| Biyometrik kilit (zarif geri dönüş)        | Donanım/kayıt yoksa kilit atlanır                       |
| Dosya / metin paylaşma                     | `Sharing.shareAsync` / `Share.share`                    |
| Kalıcı state                               | Zustand + persist (Konu 12)                             |
| Native işlemler tek dosyada                | `lib/native.ts`                                         |

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Ortak olanlar

- "İzin iste → kullan → sonucu işle" kalıbı; izni bağlam içinde isteme
- Asenkron API'ler (`async/await`), sonucu state'e koyma
- Dinleyicileri effect'te kurup cleanup'ta kaldırma
- `FormData` ile dosya yükleme fikri
- Paylaşma, pano, `tel:` / `mailto:` bağlantıları

### ⚖️ Farklı olanlar

| Özellik                       | React (Web)                                          | React Native (Expo)                                             |
| ----------------------------- | ---------------------------------------------------- | --------------------------------------------------------------- |
| **İzin açıklaması**           | Verilemez, tarayıcı metni                            | `app.json`'da **zorunlu** açıklama metni                        |
| **Reddedilen izin**           | Tarayıcı ayarları                                    | `Linking.openSettings()`                                        |
| **Fotoğraf seçme**            | `<input type="file" accept="image/*">`               | `expo-image-picker`                                             |
| **Dosya yükleme**             | `FormData` + `File` / `Blob`                         | `FormData` + `{ uri, name, type }`                              |
| **Kamera / QR**               | `getUserMedia` + `<video>`, `BarcodeDetector`        | `expo-camera` (`CameraView`, `onBarcodeScanned`)                |
| **Konum**                     | `navigator.geolocation`                              | `expo-location` (+ yerleşik reverse geocoding)                  |
| **Yerel bildirim**            | `Notification` API (sınırlı)                         | `scheduleNotificationAsync` (zamanlama, tekrar, kanallar)       |
| **Push bildirim**             | Service Worker + Push API (iOS'ta yalnızca PWA)      | Expo Push / FCM / APNs; Expo Go'da yok                          |
| **Bildirimden ekran açma**    | SW `notificationclick`                               | `data.url` + Expo Router                                        |
| **Biyometri**                 | WebAuthn / Passkeys (sunucu protokolü)               | `expo-local-authentication` (yerel kilit)                       |
| **Paylaşma**                  | `navigator.share` (desteğe bağlı)                    | `Share` / `expo-sharing` (her zaman)                            |
| **Pano**                      | `navigator.clipboard`                                | `expo-clipboard`                                                |
| **Cihaz bilgisi**             | `userAgent` (kaba)                                   | `expo-device`, `expo-application` (ayrıntılı)                   |

### Aynı işin iki hali

```tsx
// React (Web) — konum
navigator.geolocation.getCurrentPosition(
  pos => setCoords(pos.coords),
  err => setError(err.message)
);

// React Native — konum
const { granted } = await Location.requestForegroundPermissionsAsync();
if (granted) {
  const pos = await Location.getCurrentPositionAsync({ accuracy: Location.Accuracy.Balanced });
  setCoords(pos.coords);
  const [place] = await Location.reverseGeocodeAsync(pos.coords); // web'de yok
}
```

---

## Özet

- **İzin:** `granted` / `canAskAgain`; reddedilince **Ayarlar**'a yönlendir; **bağlam içinde** iste; iOS için `app.json`'da **açıklama metni** zorunlu.
- **expo-image-picker:** galeri (çoğu zaman izinsiz) ve sistem kamerası; `result.canceled` + `assets`; `quality` ile küçült; geçici `uri`'yi kalıcı klasöre kopyala; yüklemede `{ uri, name, type }`.
- **expo-camera:** özel kamera ekranı ve QR/barkod; tek aktif önizleme; gerçek cihazda test.
- **expo-location:** `getLastKnown` → `getCurrent`; doğruluk = pil; `watchPosition` cleanup; reverse geocoding yerleşik.
- **expo-notifications:** yerel (Expo Go ✅) ve push (development build); handler, Android kanalı, `DAILY` / `TIME_INTERVAL` trigger; `data.url` + Expo Router ile ekran açma.
- **expo-local-authentication:** yerel biyometrik kilit; iOS Face ID Expo Go'da yok.
- **Paylaşma / pano / Linking / web-browser:** sistem menüleri, `tel:` / `mailto:` / harita, `openSettings`, uygulama içi tarayıcı.
- **expo-device / expo-application:** cihaz ve sürüm bilgisi.
- Native işlemleri **tek bir modülde** (`lib/native.ts`) toplamak kodu sade ve test edilebilir tutar.

---

**Önceki konu:** [13 - Yerel Veri Saklama](./13-yerel-veri.md) | **Sonraki konu:** [15 - Animasyonlar](./15-animasyonlar.md)
