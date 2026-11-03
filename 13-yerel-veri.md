# 13 - Yerel Veri Saklama

> Kısa formül: **"Web'de tarayıcının verdiği depolama araçları, mobilde işletim sisteminin araçlarıyla yer değiştirir. En kritik fark güvenliktir: web'in HttpOnly cookie'si yerine mobilde token'ı SecureStore'da sen saklarsın."**
>
> 📌 **Expo Go notu:** MMKV native kod içerdiği için Expo Go'da çalışmaz; development build gerektirir (Konu 17).

## İçindekiler

- [13.1 Seçenekler Haritası](#131-seçenekler-haritası)
- [13.2 AsyncStorage](#132-asyncstorage)
- [13.3 expo-sqlite/kv-store ve localStorage](#133-expo-sqlitekv-store-ve-localstorage)
- [13.4 MMKV](#134-mmkv-en-hızlı-anahtardeğer-deposu)
- [13.5 expo-secure-store](#135-expo-secure-store-hassas-veriler-)
- [13.6 expo-sqlite](#136-expo-sqlite-yerel-veritabanı-)
- [13.7 Açılışta Oturumu Geri Yüklemek + Splash Screen](#137-açılışta-oturumu-geri-yüklemek--splash-screen-)
- [13.8 expo-file-system](#138-expo-file-system-dosyalar)
- [13.9 TanStack Query Kalıcı Önbellek](#139-tanstack-query-kalıcı-önbellek)
- [13.10 Örnek: Notlar Uygulaması](#1310-örnek-notlar-uygulaması-sqlite--tanstack-query)
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

## 13.1 Seçenekler Haritası

| Araç                     | Ne saklar?                          | Hız                         | Şifreli mi?                  | Expo Go          | Ne zaman?                                         |
| ------------------------ | ----------------------------------- | --------------------------- | ---------------------------- | ---------------- | ------------------------------------------------- |
| **AsyncStorage**         | Anahtar–değer (string)              | Orta, **asenkron**          | ❌                           | ✅               | Basit tercihler, küçük veriler, öğrenme           |
| **expo-sqlite/kv-store** | Anahtar–değer (string)              | İyi, senkron + asenkron     | ❌                           | ✅               | AsyncStorage'a Expo alternatifi                   |
| **MMKV**                 | Anahtar–değer (string, sayı, bool)  | **Çok hızlı, senkron**      | İsteğe bağlı                 | ❌ (dev build)   | Production'da sık okunan/yazılan veri             |
| **expo-secure-store**    | Küçük anahtar–değer                 | Yavaş                       | ✅ **Keychain / Keystore**   | ✅               | **Token, şifre, gizli anahtar**                   |
| **expo-sqlite**          | İlişkisel veritabanı (SQL)          | Hızlı                       | İsteğe bağlı                 | ✅               | Çok kayıt, sorgulama, offline-first               |
| **expo-file-system**     | Dosyalar (resim, PDF, JSON, ses)    | —                           | ❌                           | ✅               | Büyük veriler, indirilen içerik                   |

### Karar kuralı

```
Gizli mi? (token, şifre)               → expo-secure-store
Çok kayıt + sorgulama gerekiyor mu?    → expo-sqlite
Büyük dosya mı? (resim, PDF)           → expo-file-system
Kalan küçük anahtar–değer verisi       → AsyncStorage / kv-store (öğrenirken), MMKV (production)
```

> 🌐 **React'te:** `localStorage` / `sessionStorage` (anahtar–değer), **IndexedDB** (yapısal veri), **cookie** (oturum, özellikle HttpOnly), Cache API / OPFS (dosyalar). Mobilde `localStorage` ve cookie tabanlı oturum **yoktur**.

---

## 13.2 AsyncStorage

```bash
npx expo install @react-native-async-storage/async-storage
```

```tsx
import AsyncStorage from "@react-native-async-storage/async-storage";

await AsyncStorage.setItem("onboardingDone", "true");       // yaz
const done = await AsyncStorage.getItem("onboardingDone");  // oku (yoksa null)
await AsyncStorage.removeItem("onboardingDone");             // sil

// Toplu işlemler
await AsyncStorage.multiSet([["lang", "tr"], ["fontSize", "16"]]);
const values = await AsyncStorage.multiGet(["lang", "fontSize"]);
const keys = await AsyncStorage.getAllKeys();
await AsyncStorage.clear(); // ⚠️ her şeyi siler
```

### JSON yardımcıları

```tsx
// lib/storage.ts
export async function setJSON<T>(key: string, value: T) {
  await AsyncStorage.setItem(key, JSON.stringify(value));
}

export async function getJSON<T>(key: string, fallback: T): Promise<T> {
  try {
    const raw = await AsyncStorage.getItem(key);
    return raw ? (JSON.parse(raw) as T) : fallback;
  } catch {
    return fallback; // bozuk veri uygulamayı çökertmesin
  }
}
```

### Dikkat edilecekler

- **Yalnızca string** saklar → obje/dizi için JSON.
- **Asenkron**dur → her okuma `await` ister; açılışta kısa bir yükleme anı olur (13.7).
- **Şifrelenmemiştir** → token / şifre **konmaz**.
- Küçük veriler içindir.

> 🌐 **React'te:** `localStorage` ile aynı fikir. Fark: `localStorage` **senkron**, AsyncStorage **asenkron**.

---

## 13.3 expo-sqlite/kv-store ve localStorage

```bash
npx expo install expo-sqlite
```

```tsx
import Storage from "expo-sqlite/kv-store";

// AsyncStorage ile aynı asenkron API
await Storage.setItem("lang", "tr");
const lang = await Storage.getItem("lang");

// Senkron API
Storage.setItemSync("theme", "dark");
const theme = Storage.getItemSync("theme");
```

### Web `localStorage` taklidi

```tsx
import "expo-sqlite/localStorage/install";

localStorage.setItem("key", "value"); // web'deki gibi, senkron
```

> Web için yazılmış kütüphaneler (ör. Supabase oturum saklama) değişiklik yapmadan çalışır. Expo Go'da çalışır ve senkron okuma sunar.

> 🌐 **React'te:** `localStorage` kurulumu sayesinde web kodu birebir aynı çalışır.

---

## 13.4 MMKV: En Hızlı Anahtar–Değer Deposu

JSI ile doğrudan C++'a bağlanır → çok hızlı ve **senkron**.

```bash
npx expo install react-native-mmkv react-native-nitro-modules
# Expo Go'da çalışmaz → development build gerekir
```

```tsx
// lib/mmkv.ts
import { createMMKV } from "react-native-mmkv";

export const storage = createMMKV();

// Senkron — await yok
storage.set("user.name", "Ayşe");
storage.set("user.age", 28);
storage.set("onboardingDone", true);

const name = storage.getString("user.name");
const age = storage.getNumber("user.age");
const done = storage.getBoolean("onboardingDone");

storage.remove("user.name");
storage.contains("user.age");
storage.getAllKeys();
storage.clearAll();
```

### Zustand persist ile

```tsx
import { createJSONStorage, type StateStorage } from "zustand/middleware";
import { storage } from "@/lib/mmkv";

const mmkvStorage: StateStorage = {
  getItem: key => storage.getString(key) ?? null,
  setItem: (key, value) => storage.set(key, value),
  removeItem: key => storage.remove(key),
};

// persist(..., { name: "cart", storage: createJSONStorage(() => mmkvStorage) })
```

> Senkron olduğu için store **açılır açılmaz** dolu gelir; AsyncStorage'daki hydration beklemesi kalkar.

- `encryptionKey` ile şifrelenebilir; ancak anahtarın kendisi de güvenle (SecureStore) tutulmalıdır.

> 🌐 **React'te:** Karşılığı yok; `localStorage` zaten senkron. MMKV, mobilde AsyncStorage'ın asenkronluğunu ve yavaşlığını çözmek için vardır.

---

## 13.5 expo-secure-store: Hassas Veriler ⭐

Arka planda **iOS Keychain** ve **Android Keystore** → veriler işletim sistemi tarafından şifrelenir.

```bash
npx expo install expo-secure-store
```

```tsx
import * as SecureStore from "expo-secure-store";

await SecureStore.setItemAsync("session_token", token);
const token = await SecureStore.getItemAsync("session_token"); // yoksa null
await SecureStore.deleteItemAsync("session_token");
```

### Seçenekler

```tsx
await SecureStore.setItemAsync("session_token", token, {
  keychainAccessible: SecureStore.AFTER_FIRST_UNLOCK, // iOS: ilk kilit açılışından sonra erişilebilir
});

// Okurken Face ID / parmak izi iste
await SecureStore.setItemAsync("vault_key", key, { requireAuthentication: true });
```

### Kurallar

- Anahtar adları: harf, rakam, `.`, `-`, `_`.
- **Küçük** değerler içindir (token boyutu).
- Yavaştır → açılışta bir kez okunup bellekte (Context / Zustand) tutulur.
- iOS'ta Keychain verisi uygulama silinip yeniden yüklense de **kalabilir** → gerekirse "temiz kurulum" kontrolü.

### Neden kritik?

Mobilde HttpOnly cookie yoktur; token'ı istemci saklamak zorundadır. AsyncStorage'daki token yedekten veya root'lu cihazda düz metin olarak okunabilir.

> 🌐 **React'te:** Web'de güvenli oturumun standardı **HttpOnly cookie**'dir (JS token'a dokunmaz). `localStorage`'a token koymak web'de de önerilmez. Mobilde **token + SecureStore** modeli kullanılır.

---

## 13.6 expo-sqlite: Yerel Veritabanı ⭐

Çok kayıt, arama, filtreleme, sıralama, ilişkiler gerektiğinde.

### Kurulum ve migration

```tsx
// app/_layout.tsx
import { SQLiteProvider, type SQLiteDatabase } from "expo-sqlite";

async function migrateDb(db: SQLiteDatabase) {
  const DATABASE_VERSION = 1;
  const result = await db.getFirstAsync<{ user_version: number }>("PRAGMA user_version");
  let currentVersion = result?.user_version ?? 0;

  if (currentVersion >= DATABASE_VERSION) return;

  if (currentVersion === 0) {
    await db.execAsync(`
      PRAGMA journal_mode = WAL;
      CREATE TABLE IF NOT EXISTS notes (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        title TEXT NOT NULL,
        body TEXT NOT NULL DEFAULT '',
        pinned INTEGER NOT NULL DEFAULT 0,
        updated_at INTEGER NOT NULL
      );
    `);
    currentVersion = 1;
  }

  // if (currentVersion === 1) { /* ALTER TABLE ... */ currentVersion = 2; }

  await db.execAsync(`PRAGMA user_version = ${DATABASE_VERSION}`);
}

export default function RootLayout() {
  return (
    <SQLiteProvider databaseName="app.db" onInit={migrateDb}>
      <Stack />
    </SQLiteProvider>
  );
}
```

> **Migration neden önemli?** Yeni sürümde şema değişirse, eski kullanıcıların veritabanı eski şemadadır. `PRAGMA user_version` ile sürüm tutulup adım adım güncellenir → veri kaybolmaz.

### CRUD

```tsx
import { useSQLiteContext } from "expo-sqlite";

type Note = { id: number; title: string; body: string; pinned: number; updated_at: number };

function useNotesDb() {
  const db = useSQLiteContext();

  return {
    list: (search = "") =>
      db.getAllAsync<Note>(
        "SELECT * FROM notes WHERE title LIKE ? OR body LIKE ? ORDER BY pinned DESC, updated_at DESC",
        [`%${search}%`, `%${search}%`]
      ),
    get: (id: number) => db.getFirstAsync<Note>("SELECT * FROM notes WHERE id = ?", [id]),
    create: async (title: string, body: string) => {
      const result = await db.runAsync(
        "INSERT INTO notes (title, body, updated_at) VALUES (?, ?, ?)",
        [title, body, Date.now()]
      );
      return result.lastInsertRowId;
    },
    update: (id: number, title: string, body: string) =>
      db.runAsync("UPDATE notes SET title = ?, body = ?, updated_at = ? WHERE id = ?", [title, body, Date.now(), id]),
    remove: (id: number) => db.runAsync("DELETE FROM notes WHERE id = ?", [id]),
  };
}
```

| Metot                          | Görevi                                                       |
| ------------------------------ | ------------------------------------------------------------ |
| `execAsync(sql)`               | Parametresiz, birden çok komut (tablo oluşturma)             |
| `runAsync(sql, params)`        | INSERT / UPDATE / DELETE → `lastInsertRowId`, `changes`      |
| `getAllAsync<T>(sql, params)`  | Tüm satırlar                                                 |
| `getFirstAsync<T>(sql, params)`| İlk satır veya `null`                                        |
| `withTransactionAsync(fn)`     | Birden çok işlemi tek transaction olarak yap                 |

### ⚠️ SQL injection

```tsx
// ❌ Tehlikeli
db.getAllAsync(`SELECT * FROM notes WHERE title = '${search}'`);

// ✅ Güvenli: her zaman ? parametreleri
db.getAllAsync("SELECT * FROM notes WHERE title = ?", [search]);
```

### TanStack Query ile

SQLite asenkron bir veri kaynağıdır → okuma `useQuery`, yazma `useMutation` + `invalidateQueries` (13.10).

### ORM: Drizzle

`expo-sqlite` ile çalışır; şemayı TypeScript ile tanımlar, migration üretir, sonuçları tipler. Önce düz SQL ile temelleri öğrenmek daha öğreticidir.

> 🌐 **React'te:** Karşılığı **IndexedDB** (ve Dexie). Web frontend'inde SQL nadiren kullanılır.

---

## 13.7 Açılışta Oturumu Geri Yüklemek + Splash Screen ⭐

Token okunana kadar **splash screen** gösterilir → ekran giriş sayfasına bir an "zıplamaz".

```bash
npx expo install expo-splash-screen expo-secure-store
```

### `context/auth.tsx`

```tsx
import { createContext, use, useEffect, useState, type ReactNode } from "react";
import * as SecureStore from "expo-secure-store";
import { api } from "@/lib/api";

type User = { id: number; firstName: string; username: string };
type AuthContextType = {
  user: User | null;
  token: string | null;
  isLoading: boolean;
  signIn: (username: string, password: string) => Promise<void>;
  signOut: () => Promise<void>;
};

const TOKEN_KEY = "session_token";
const AuthContext = createContext<AuthContextType | null>(null);

export function AuthProvider({ children }: { children: ReactNode }) {
  const [user, setUser] = useState<User | null>(null);
  const [token, setToken] = useState<string | null>(null);
  const [isLoading, setIsLoading] = useState(true);

  // Açılışta: kayıtlı token var mı? Varsa kullanıcıyı getir
  useEffect(() => {
    (async () => {
      try {
        const saved = await SecureStore.getItemAsync(TOKEN_KEY);
        if (saved) {
          const me = await api<User>("/auth/me", { token: saved });
          setToken(saved);
          setUser(me);
        }
      } catch {
        await SecureStore.deleteItemAsync(TOKEN_KEY); // geçersiz / süresi dolmuş token
      } finally {
        setIsLoading(false);
      }
    })();
  }, []);

  const signIn = async (username: string, password: string) => {
    const res = await api<User & { accessToken: string }>("/auth/login", {
      method: "POST",
      body: { username, password },
    });
    await SecureStore.setItemAsync(TOKEN_KEY, res.accessToken);
    setToken(res.accessToken);
    setUser(res);
  };

  const signOut = async () => {
    await SecureStore.deleteItemAsync(TOKEN_KEY);
    setToken(null);
    setUser(null);
  };

  return (
    <AuthContext value={{ user, token, isLoading, signIn, signOut }}>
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
import * as SplashScreen from "expo-splash-screen";
import { AuthProvider, useAuth } from "@/context/auth";

SplashScreen.preventAutoHideAsync(); // modül seviyesinde: otomatik kapanmasın
SplashScreen.setOptions({ duration: 300, fade: true });

function SplashController() {
  const { isLoading } = useAuth();
  if (!isLoading) SplashScreen.hideAsync(); // oturum kontrolü bitince kapat
  return null;
}

function RootNavigator() {
  const { user, isLoading } = useAuth();
  if (isLoading) return null; // splash hâlâ görünüyor

  return (
    <Stack screenOptions={{ headerShown: false }}>
      <Stack.Protected guard={!!user}>
        <Stack.Screen name="(app)" />
      </Stack.Protected>
      <Stack.Protected guard={!user}>
        <Stack.Screen name="sign-in" />
      </Stack.Protected>
    </Stack>
  );
}

export default function RootLayout() {
  return (
    <AuthProvider>
      <SplashController />
      <RootNavigator />
    </AuthProvider>
  );
}
```

### Akış

```
Uygulama açılır → Splash görünür
       ↓
SecureStore'dan token oku → /auth/me ile doğrula
       ↓
isLoading = false → Splash kapanır → Stack.Protected doğru ekranı gösterir
```

- Aynı kalıp **font yükleme**, **Zustand hydration**, **veritabanı migration** için de kullanılır: hepsi hazır olana kadar `hideAsync` çağrılmaz.
- Token'ı API katmanına bağlamak: Zustand'da tutuluyorsa `useAuthStore.getState().token` (Konu 12.6); Context'te hook içinden `api(..., { token })`.

> 🌐 **React'te:** Oturum genelde HttpOnly cookie ile sunucuda doğrulanır, sayfa hazır gelir; splash kavramı yoktur. Next.js'te middleware yönlendirmeyi sunucuda yapar.

---

## 13.8 expo-file-system: Dosyalar

```bash
npx expo install expo-file-system
```

```tsx
import { File, Directory, Paths } from "expo-file-system";

// Dosya
const file = new File(Paths.document, "notes-backup.json");
file.write(JSON.stringify(notes)); // yaz
const text = await file.text();     // oku
file.exists;                        // var mı?
file.delete();                      // sil

// Klasör
const dir = new Directory(Paths.document, "images");
if (!dir.exists) dir.create();

// İndirme
const pdf = await File.downloadFileAsync("https://example.com/menu.pdf", new Directory(Paths.cache));
```

| Klasör           | Özellik                                                                 |
| ---------------- | ----------------------------------------------------------------------- |
| `Paths.document` | Kalıcı; kullanıcı verisi. Yedeklemeye dahil olabilir.                   |
| `Paths.cache`    | Geçici; sistem yer açmak için **silebilir**.                            |

> 📌 Güncel API nesne tabanlıdır (`File`, `Directory`, `Paths`). `FileSystem.documentDirectory`, `readAsStringAsync` gibi örnekler eski API'dir (`expo-file-system/legacy`).

> 🌐 **React'te:** Web'de dosya sistemi erişimi çok kısıtlıdır (File API, `<input type="file">`, OPFS). Mobilde uygulama klasörlerine tam erişim vardır.

---

## 13.9 TanStack Query Kalıcı Önbellek

Açılışta son görülen veriyi (internet olmasa bile) hemen göstermek için:

```bash
npx expo install @tanstack/react-query-persist-client @tanstack/query-async-storage-persister
```

```tsx
// app/_layout.tsx
import { QueryClient } from "@tanstack/react-query";
import { PersistQueryClientProvider } from "@tanstack/react-query-persist-client";
import { createAsyncStoragePersister } from "@tanstack/query-async-storage-persister";
import AsyncStorage from "@react-native-async-storage/async-storage";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      gcTime: 1000 * 60 * 60 * 24, // 24 saat — maxAge'den kısa olmamalı
      staleTime: 60_000,
    },
  },
});

const persister = createAsyncStoragePersister({ storage: AsyncStorage });

export default function RootLayout() {
  return (
    <PersistQueryClientProvider
      client={queryClient}
      persistOptions={{ persister, maxAge: 1000 * 60 * 60 * 24 }}
    >
      <Stack />
    </PersistQueryClientProvider>
  );
}
```

- `QueryClientProvider` yerine **`PersistQueryClientProvider`**.
- `gcTime` ≥ `maxAge` olmalı; yoksa sorgular kaydedilmeden silinir.
- Açılışta kayıtlı veri hemen görünür, bayatsa arka planda yenilenir.
- ⚠️ Kişisel veri saklanıyorsa çıkışta `queryClient.clear()` + depo temizliği.
- `storage` olarak MMKV veya `expo-sqlite/kv-store` da verilebilir.

> 🌐 **React'te:** Aynı paketler; web'de `createSyncStoragePersister({ storage: window.localStorage })`.

---

## 13.10 Örnek: Notlar Uygulaması (SQLite + TanStack Query)

Arama, sabitleme, ekleme / düzenleme / silme; tamamen cihazda. Expo Go'da çalışır.

```bash
npx expo install expo-sqlite @tanstack/react-query
```

```
db/
└── migrate.ts               → şema + migration
features/notes/
└── queries.ts               → SQLite + TanStack Query hook'ları
app/
├── _layout.tsx              → SQLiteProvider + QueryClientProvider
├── index.tsx                → not listesi
└── note/[id].tsx            → düzenleme ("new" = yeni not)
```

### `db/migrate.ts`

```tsx
import type { SQLiteDatabase } from "expo-sqlite";

export async function migrateDb(db: SQLiteDatabase) {
  const DATABASE_VERSION = 1;
  const row = await db.getFirstAsync<{ user_version: number }>("PRAGMA user_version");
  let version = row?.user_version ?? 0;
  if (version >= DATABASE_VERSION) return;

  if (version === 0) {
    await db.execAsync(`
      PRAGMA journal_mode = WAL;
      CREATE TABLE IF NOT EXISTS notes (
        id INTEGER PRIMARY KEY AUTOINCREMENT,
        title TEXT NOT NULL,
        body TEXT NOT NULL DEFAULT '',
        pinned INTEGER NOT NULL DEFAULT 0,
        updated_at INTEGER NOT NULL
      );
    `);
    version = 1;
  }

  await db.execAsync(`PRAGMA user_version = ${DATABASE_VERSION}`);
}
```

### `features/notes/queries.ts`

```tsx
import { useSQLiteContext } from "expo-sqlite";
import { useMutation, useQuery, useQueryClient } from "@tanstack/react-query";

export type Note = { id: number; title: string; body: string; pinned: number; updated_at: number };

const noteKeys = {
  all: ["notes"] as const,
  list: (q: string) => [...noteKeys.all, "list", q] as const,
  detail: (id: number) => [...noteKeys.all, "detail", id] as const,
};

export function useNotes(search: string) {
  const db = useSQLiteContext();
  return useQuery({
    queryKey: noteKeys.list(search),
    queryFn: () =>
      db.getAllAsync<Note>(
        "SELECT * FROM notes WHERE title LIKE ? OR body LIKE ? ORDER BY pinned DESC, updated_at DESC",
        [`%${search}%`, `%${search}%`]
      ),
  });
}

export function useNote(id: number | null) {
  const db = useSQLiteContext();
  return useQuery({
    queryKey: noteKeys.detail(id ?? 0),
    queryFn: () => db.getFirstAsync<Note>("SELECT * FROM notes WHERE id = ?", [id!]),
    enabled: id !== null, // yeni notta sorgu yok
  });
}

export function useSaveNote() {
  const db = useSQLiteContext();
  const qc = useQueryClient();
  return useMutation({
    mutationFn: async ({ id, title, body }: { id: number | null; title: string; body: string }) => {
      if (id === null) {
        const r = await db.runAsync(
          "INSERT INTO notes (title, body, updated_at) VALUES (?, ?, ?)",
          [title, body, Date.now()]
        );
        return r.lastInsertRowId;
      }
      await db.runAsync(
        "UPDATE notes SET title = ?, body = ?, updated_at = ? WHERE id = ?",
        [title, body, Date.now(), id]
      );
      return id;
    },
    onSuccess: () => qc.invalidateQueries({ queryKey: noteKeys.all }),
  });
}

export function useTogglePin() {
  const db = useSQLiteContext();
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (note: Note) =>
      db.runAsync("UPDATE notes SET pinned = ? WHERE id = ?", [note.pinned ? 0 : 1, note.id]),
    onSuccess: () => qc.invalidateQueries({ queryKey: noteKeys.all }),
  });
}

export function useDeleteNote() {
  const db = useSQLiteContext();
  const qc = useQueryClient();
  return useMutation({
    mutationFn: (id: number) => db.runAsync("DELETE FROM notes WHERE id = ?", [id]),
    onSuccess: () => qc.invalidateQueries({ queryKey: noteKeys.all }),
  });
}
```

### `app/_layout.tsx`

```tsx
import { Stack } from "expo-router";
import { SQLiteProvider } from "expo-sqlite";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { migrateDb } from "@/db/migrate";

// Yerel veritabanı: ağ yok → retry ve bayatlama gereksiz
const queryClient = new QueryClient({
  defaultOptions: { queries: { retry: false, staleTime: Infinity } },
});

export default function RootLayout() {
  return (
    <SQLiteProvider databaseName="notes.db" onInit={migrateDb}>
      <QueryClientProvider client={queryClient}>
        <Stack screenOptions={{ headerTintColor: "#f59e0b" }}>
          <Stack.Screen name="index" options={{ title: "Notlarım", headerLargeTitle: true }} />
          <Stack.Screen name="note/[id]" options={{ title: "", presentation: "modal" }} />
        </Stack>
      </QueryClientProvider>
    </SQLiteProvider>
  );
}
```

### `app/index.tsx`

```tsx
import { useState } from "react";
import { View, Text, FlatList, Pressable, Alert, StyleSheet } from "react-native";
import { Stack, useRouter } from "expo-router";
import { useNotes, useTogglePin, useDeleteNote, type Note } from "@/features/notes/queries";

function formatDate(ms: number) {
  return new Date(ms).toLocaleDateString("tr-TR", {
    day: "numeric", month: "short", hour: "2-digit", minute: "2-digit",
  });
}

export default function NotesScreen() {
  const router = useRouter();
  const [search, setSearch] = useState("");
  const { data: notes = [] } = useNotes(search.trim());
  const togglePin = useTogglePin();
  const deleteNote = useDeleteNote();

  const confirmDelete = (note: Note) =>
    Alert.alert("Notu sil", `"${note.title}" silinsin mi?`, [
      { text: "Vazgeç", style: "cancel" },
      { text: "Sil", style: "destructive", onPress: () => deleteNote.mutate(note.id) },
    ]);

  return (
    <>
      <Stack.Screen
        options={{
          headerSearchBarOptions: { placeholder: "Notlarda ara", onChangeText: e => setSearch(e.nativeEvent.text) },
          headerRight: () => (
            <Pressable onPress={() => router.push("/note/new")} hitSlop={10} accessibilityLabel="Yeni not">
              <Text style={{ fontSize: 28, color: "#f59e0b" }}>＋</Text>
            </Pressable>
          ),
        }}
      />
      <FlatList
        data={notes}
        keyExtractor={n => n.id.toString()}
        contentInsetAdjustmentBehavior="automatic"
        contentContainerStyle={notes.length === 0 ? styles.empty : { padding: 16, gap: 10 }}
        ListEmptyComponent={
          <Text style={{ color: "#9ca3af", fontSize: 16 }}>
            {search ? "Sonuç yok 🔍" : "Henüz not yok. ＋ ile ekle ✍️"}
          </Text>
        }
        renderItem={({ item }) => (
          <Pressable
            onPress={() => router.push(`/note/${item.id}`)}
            onLongPress={() => confirmDelete(item)}
            style={({ pressed }) => [styles.card, pressed && { opacity: 0.8 }]}
          >
            <View style={{ flex: 1, gap: 4 }}>
              <Text style={styles.title} numberOfLines={1}>{item.title}</Text>
              {!!item.body && <Text style={styles.body} numberOfLines={2}>{item.body}</Text>}
              <Text style={styles.date}>{formatDate(item.updated_at)}</Text>
            </View>
            <Pressable
              onPress={() => togglePin.mutate(item)}
              hitSlop={10}
              accessibilityLabel={item.pinned ? "Sabitlemeyi kaldır" : "Sabitle"}
            >
              <Text style={{ fontSize: 20, opacity: item.pinned ? 1 : 0.25 }}>📌</Text>
            </Pressable>
          </Pressable>
        )}
      />
    </>
  );
}

const styles = StyleSheet.create({
  empty: { flex: 1, alignItems: "center", justifyContent: "center" },
  card: {
    flexDirection: "row", gap: 12, backgroundColor: "#fffbeb", borderRadius: 14,
    padding: 14, borderWidth: 1, borderColor: "#fde68a",
  },
  title: { fontSize: 17, fontWeight: "700" },
  body: { color: "#4b5563", lineHeight: 20 },
  date: { color: "#9ca3af", fontSize: 12 },
});
```

### `app/note/[id].tsx`

```tsx
import { useEffect, useState } from "react";
import { TextInput, Pressable, Text, KeyboardAvoidingView, Platform, StyleSheet } from "react-native";
import { Stack, useLocalSearchParams, useRouter } from "expo-router";
import { useNote, useSaveNote } from "@/features/notes/queries";

export default function NoteEditor() {
  const { id: idParam } = useLocalSearchParams<{ id: string }>();
  const id = idParam === "new" ? null : Number(idParam);
  const router = useRouter();

  const { data: note } = useNote(id);
  const saveNote = useSaveNote();

  const [title, setTitle] = useState("");
  const [body, setBody] = useState("");

  // Var olan not yüklenince forma doldur
  useEffect(() => {
    if (note) {
      setTitle(note.title);
      setBody(note.body);
    }
  }, [note]);

  const handleSave = () => {
    if (!title.trim()) return;
    saveNote.mutate({ id, title: title.trim(), body }, { onSuccess: () => router.back() });
  };

  return (
    <KeyboardAvoidingView style={{ flex: 1 }} behavior={Platform.OS === "ios" ? "padding" : undefined}>
      <Stack.Screen
        options={{
          title: id === null ? "Yeni Not" : "Notu Düzenle",
          headerRight: () => (
            <Pressable onPress={handleSave} disabled={!title.trim() || saveNote.isPending} hitSlop={10}>
              <Text style={{ color: title.trim() ? "#f59e0b" : "#d1d5db", fontWeight: "700", fontSize: 16 }}>
                Kaydet
              </Text>
            </Pressable>
          ),
        }}
      />
      <TextInput
        value={title}
        onChangeText={setTitle}
        placeholder="Başlık"
        style={styles.title}
        autoFocus={id === null}
        returnKeyType="next"
      />
      <TextInput
        value={body}
        onChangeText={setBody}
        placeholder="Yazmaya başla..."
        style={styles.body}
        multiline
        textAlignVertical="top"
      />
    </KeyboardAvoidingView>
  );
}

const styles = StyleSheet.create({
  title: { fontSize: 24, fontWeight: "700", padding: 16, paddingBottom: 8 },
  body: { flex: 1, fontSize: 17, lineHeight: 24, paddingHorizontal: 16 },
});
```

### Örnekte kullanılan teknikler

| Teknik                                  | Nerede                                                  |
| --------------------------------------- | ------------------------------------------------------- |
| Sürümlü şema                            | `migrateDb` + `PRAGMA user_version`                     |
| SQLite'ı TanStack Query ile sarmak      | `useNotes`, `useNote`, mutasyonlar                      |
| Kayıt sonrası otomatik yenileme         | `invalidateQueries({ queryKey: noteKeys.all })`         |
| Yerel veri için sorgu ayarı             | `retry: false`, `staleTime: Infinity`                   |
| SQL injection koruması                  | Tüm sorgularda `?` parametreleri                        |
| Tek ekranla ekleme + düzenleme          | `note/new` → `id === null`                              |
| Bağımlı sorgu                           | `enabled: id !== null`                                  |
| Modal düzenleyici + iOS arama çubuğu    | `presentation: "modal"`, `headerSearchBarOptions`       |

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Ortak olanlar

- Anahtar–değer saklama mantığı (`setItem` / `getItem` / `removeItem`, string, JSON)
- "Hassas veri düz depoya konmaz" ilkesi
- Zustand `persist` ve TanStack Query persist paketleri (yalnızca depolama katmanı değişir)
- Asenkron veri kaynağını TanStack Query ile sarmak
- `expo-sqlite/localStorage/install` ile web kodunun aynen çalışması

### ⚖️ Farklı olanlar

| İhtiyaç                          | React (Web)                                    | React Native                                                          |
| -------------------------------- | ---------------------------------------------- | --------------------------------------------------------------------- |
| **Küçük anahtar–değer**          | `localStorage` (senkron)                       | AsyncStorage (asenkron), kv-store, MMKV (senkron, hızlı)              |
| **Oturum / token**               | **HttpOnly cookie** (JS erişemez)              | **expo-secure-store** (Keychain / Keystore)                           |
| **Yapısal / çok kayıtlı veri**   | IndexedDB (Dexie)                              | **SQLite** (expo-sqlite, Drizzle)                                     |
| **Dosyalar**                     | File API, OPFS, kısıtlı                        | expo-file-system, uygulama klasörlerine tam erişim                    |
| **Açılışta oturum**              | Sunucu cookie'yi doğrular, sayfa hazır gelir   | Token oku → doğrula → **splash** kapanır                              |
| **Şema değişikliği**             | IndexedDB `onupgradeneeded`                    | `PRAGMA user_version` ile migration                                   |
| **Native kod gerektiren depo**   | —                                              | MMKV → Expo Go'da yok, dev build gerekir                              |
| **Silinme riski**                | Kullanıcı tarayıcı verisini temizleyebilir     | Uygulama silinince gider (iOS Keychain hariç); `cache`'i sistem silebilir |

### Aynı işin iki hali

```tsx
// React (Web)
localStorage.setItem("theme", "dark");               // senkron
const theme = localStorage.getItem("theme");
// Oturum: sunucu HttpOnly cookie ayarlar, JS dokunmaz

// React Native
await AsyncStorage.setItem("theme", "dark");          // asenkron
const theme = await AsyncStorage.getItem("theme");
// Oturum: token SecureStore'a
await SecureStore.setItemAsync("session_token", token);
```

---

## Özet

- **Karar kuralı:** gizli → **SecureStore**, çok kayıt + sorgu → **SQLite**, büyük dosya → **file-system**, kalan küçük veri → **AsyncStorage / kv-store** (öğrenirken) veya **MMKV** (production).
- **AsyncStorage:** yalnızca string, asenkron, şifresiz; JSON yardımcıları kullanılır.
- **expo-sqlite/kv-store:** aynı API + senkron metotlar; `localStorage/install` ile web kodu çalışır.
- **MMKV:** çok hızlı ve senkron; Zustand persist için ideal; **Expo Go'da çalışmaz**.
- **SecureStore:** Keychain / Keystore; token ve şifreler için; küçük değerler; açılışta bir kez okunur.
- **SQLite:** `SQLiteProvider` + `useSQLiteContext`; **migration** (`PRAGMA user_version`); her zaman **`?` parametreleri**; TanStack Query ile sarılır.
- **Splash + oturum:** `preventAutoHideAsync` → token oku/doğrula → `hideAsync` → `Stack.Protected`.
- **file-system:** `File`, `Directory`, `Paths` (document = kalıcı, cache = geçici).
- **TanStack persist:** `PersistQueryClientProvider` + `createAsyncStoragePersister`; `gcTime` ≥ `maxAge`.

---

**Önceki konu:** [12 - Global State](./12-global-state.md) | **Sonraki konu:** [14 - Native Özellikler](./14-native-ozellikler.md)
