# 11 - API'den Veri Çekme

> Kısa formül: **"TanStack Query'yi bir kez öğrenirsen iki platformda da aynı şekilde kullanırsın; React Native'de ek olarak uygulama odağını, ağ durumunu ve ekran odağını ona sen bağlarsın."**

## İçindekiler

- [11.1 Server State vs Client State](#111-server-state-vs-client-state)
- [11.2 fetch'in React Native'deki İncelikleri](#112-fetchin-react-nativedeki-incelikleri-)
- [11.3 API Katmanı](#113-api-katmanı)
- [11.4 TanStack Query Kurulumu](#114-tanstack-query-kurulumu)
- [11.5 useQuery](#115-usequery-)
- [11.6 Sorguları Custom Hook'larda Toplamak](#116-sorguları-custom-hooklarda-toplamak)
- [11.7 React Native Entegrasyonu](#117-react-native-entegrasyonu-odak-ağ-durumu-ekran-)
- [11.8 useInfiniteQuery](#118-useinfinitequery-sonsuz-kaydırma)
- [11.9 useMutation](#119-usemutation-veri-göndermek-)
- [11.10 Prefetch ve Placeholder](#1110-önbellekten-anında-göstermek-prefetch-ve-placeholder)
- [11.11 Hata Yönetimi](#1111-hata-yönetimi)
- [11.12 Çevrimdışı ve Kalıcı Önbellek](#1112-çevrimdışı-ve-kalıcı-önbellek)
- [11.13 DevTools](#1113-devtools)
- [11.14 Örnek: TanStack Query ile Ürün Uygulaması](#1114-örnek-tanstack-query-ile-ürün-uygulaması)
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

## 11.1 Server State vs Client State

|               | Client state                              | Server state                                      |
| ------------- | ----------------------------------------- | ------------------------------------------------- |
| **Örnek**     | Modal açık mı, seçili sekme, form girdisi | Ürün listesi, kullanıcı profili, siparişler       |
| **Sahibi**    | Uygulama                                  | **Sunucu** (sende yalnızca bir kopyası var)       |
| **Güncel mi?**| Her zaman                                 | Her an **eskimiş** olabilir                       |
| **Araç**      | `useState`, Context, Zustand (Konu 12)    | **TanStack Query** gibi kütüphaneler              |

### `useState` + `useEffect` ile elle çözülmesi gerekenler

- Yükleniyor / hata / boş durumları
- Aynı veriyi iki ekran istediğinde **iki kez** istek atmamak
- Önceden çekilen veriyi **önbellekten** anında göstermek
- Eskiyen veriyi arka planda **yenilemek**
- Başarısız isteği **tekrar denemek**
- Sayfalama / sonsuz kaydırma
- Uygulama arka plandan dönünce / internet gelince yenilemek
- Kayıt sonrası ilgili listeleri güncellemek

> TanStack Query bunların hepsini hazır verir.

> 🌐 **React'te:** Ayrım ve sorunlar aynıdır; TanStack Query web'de de en yaygın çözümdür.

---

## 11.2 fetch'in React Native'deki İncelikleri ⭐

`fetch` API'si web ile aynıdır; ortam farklıdır.

### 1) `localhost` telefonda çalışmaz

Telefon için `localhost` **telefonun kendisidir**.

| Nerede çalışıyor?        | Adres                                                  |
| ------------------------ | ------------------------------------------------------ |
| iOS simülatörü           | `http://localhost:3000` çalışır                        |
| Android emülatörü        | `http://10.0.2.2:3000`                                 |
| Gerçek telefon (Expo Go) | Bilgisayarın LAN IP'si: `http://192.168.1.34:3000`     |

- IP bulma: Mac `ipconfig getifaddr en0`, Windows `ipconfig`
- Telefon ve bilgisayar **aynı Wi-Fi**'da olmalı; backend `0.0.0.0`'ı dinlemeli.

### 2) HTTPS zorunluluğu

- iOS (App Transport Security) ve Android (cleartext kısıtı) production'da şifresiz `http://` isteklerini **varsayılan olarak engeller**.
- Gerçek API'ler her zaman `https://` olmalı. Geliştirmede gerekirse HTTPS tüneli (ör. ngrok).

### 3) CORS yok

React Native tarayıcı olmadığı için **CORS kontrolü yoktur** (uygulamanın web sürümü hariç).

### 4) Ortam değişkenleri

```bash
# .env
EXPO_PUBLIC_API_URL=https://api.magazam.com
```

```tsx
const API_URL = process.env.EXPO_PUBLIC_API_URL;
```

- Yalnızca **`EXPO_PUBLIC_`** önekli değişkenler koda aktarılır.
- ⚠️ Değerler uygulama paketine **gömülür**, okunabilir → **gizli anahtar asla konmaz**.
- `.env` değişince: `npx expo start --clear`

> 🌐 **React'te:** `VITE_` / `NEXT_PUBLIC_` önekinin karşılığı. Web'de `localhost` sorunu ve HTTPS zorunluluğu yoktur, **CORS ise vardır**.

---

## 11.3 API Katmanı

Tüm ağ işleri tek dosyada toplanır:

```tsx
// lib/api.ts
const API_URL = process.env.EXPO_PUBLIC_API_URL ?? "https://dummyjson.com";

export class ApiError extends Error {
  constructor(public status: number, message: string) {
    super(message);
  }
}

type RequestOptions = Omit<RequestInit, "body"> & { body?: unknown; token?: string | null };

export async function api<T>(
  path: string,
  { body, token, headers, ...options }: RequestOptions = {}
): Promise<T> {
  const res = await fetch(`${API_URL}${path}`, {
    ...options,
    headers: {
      "Content-Type": "application/json",
      ...(token ? { Authorization: `Bearer ${token}` } : {}),
      ...headers,
    },
    body: body !== undefined ? JSON.stringify(body) : undefined,
    signal: options.signal ?? AbortSignal.timeout(15_000), // 15 sn zaman aşımı
  });

  if (!res.ok) {
    const text = await res.text().catch(() => "");
    throw new ApiError(res.status, text || `İstek başarısız (${res.status})`);
  }

  if (res.status === 204) return undefined as T; // içerik yok
  return res.json() as Promise<T>;
}
```

```tsx
// Kullanım
const products = await api<ProductsResponse>("/products?limit=20");
const created = await api<Product>("/products/add", { method: "POST", body: { title: "Yeni ürün" } });
```

**Faydası:** taban adres, başlıklar, token, zaman aşımı, hata biçimi **tek yerde**.

### Cevabı Zod ile doğrulamak

`res.json() as T` yalnızca TypeScript'e "güven bana" demektir. Zod ile gerçekten doğrulanır:

```tsx
import { z } from "zod";

export const productSchema = z.object({
  id: z.number(),
  title: z.string(),
  price: z.number(),
  thumbnail: z.string(),
  rating: z.number(),
});
export type Product = z.infer<typeof productSchema>;

export const productsResponseSchema = z.object({
  products: z.array(productSchema),
  total: z.number(),
  skip: z.number(),
  limit: z.number(),
});

const data = productsResponseSchema.parse(await api("/products"));
```

> Şema tutmazsa hata **hemen ve anlaşılır** şekilde, isteğin yapıldığı yerde çıkar.

> 💡 **axios** da RN'de sorunsuz çalışır; ancak küçük bir `fetch` sarmalayıcısı çoğu proje için yeterlidir.

> 🌐 **React'te:** Birebir aynı kalıp.

---

## 11.4 TanStack Query Kurulumu

```bash
npx expo install @tanstack/react-query
```

```tsx
// app/_layout.tsx
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { Stack } from "expo-router";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60_000, // veri 1 dakika "taze"
      retry: 2,          // başarısızsa 2 kez daha dene
    },
  },
});

export default function RootLayout() {
  return (
    <QueryClientProvider client={queryClient}>
      <Stack />
    </QueryClientProvider>
  );
}
```

> `QueryClient` **component dışında** oluşturulur (her render'da yeni önbellek yaratılmasın).

> 🌐 **React'te:** Birebir aynı (`main.tsx` veya Next.js `providers.tsx` içinde).

---

## 11.5 useQuery ⭐

```tsx
import { useQuery } from "@tanstack/react-query";
import { api } from "@/lib/api";

function ProductDetail({ id }: { id: string }) {
  const { data, isPending, isError, error, refetch } = useQuery({
    queryKey: ["product", id],                       // önbellek anahtarı
    queryFn: () => api<Product>(`/products/${id}`),  // veriyi getiren fonksiyon
  });

  if (isPending) return <ActivityIndicator />;
  if (isError) return <ErrorView message={error.message} onRetry={refetch} />;

  return <Text>{data.title}</Text>; // data kesinlikle tanımlı
}
```

### queryKey: önbelleğin adresi

- Bir **dizi**dir; sorguyu benzersiz tanımlar: `["product", "42"]`, `["products", { category: "phone" }]`.
- Sorgunun bağlı olduğu **her değişken** anahtarda olmalı → değişince otomatik yeniden çekilir (`useEffect` bağımlılık dizisinin yerini alır).
- Aynı anahtarı kullanan component'ler **tek istek** atar ve veriyi paylaşır.

### Durumlar

| Alan                  | Anlamı                                                        |
| --------------------- | ------------------------------------------------------------- |
| `isPending`           | Henüz hiç veri yok (ilk yükleme)                              |
| `isError` / `error`   | İstek başarısız                                               |
| `isSuccess` / `data`  | Veri hazır                                                    |
| `isFetching`          | Arka planda istek var (önbellekte veri olsa bile)             |
| `isRefetching`        | Veri varken yeniden çekiliyor (pull-to-refresh için)          |
| `refetch()`           | Elle yeniden çek                                              |

> Tam ekran spinner yalnızca **`isPending`**'de gösterilir; `isFetching` arka plan yenilemesidir.

### staleTime ve gcTime

```
istek ─▶ [ taze ] ──staleTime──▶ [ bayat ] ─ ekran kapanınca ─▶ [ boşta ] ──gcTime──▶ silinir
```

| Ayar         | Varsayılan | Anlamı                                                              |
| ------------ | ---------- | ------------------------------------------------------------------- |
| `staleTime`  | 0          | Bu süre boyunca veri taze sayılır, yeniden istek atılmaz            |
| `gcTime`     | 5 dk       | Hiçbir ekran kullanmıyorsa bu süre sonra önbellekten silinir        |

Bayat veri arka planda şu durumlarda yenilenir: yeni bir component sorguyu kullanmaya başlayınca, uygulama öne gelince, internet geri gelince (son ikisi için 11.7).

### Diğer seçenekler

```tsx
useQuery({
  queryKey: ["user", userId],
  queryFn: () => api<User>(`/users/${userId}`),
  enabled: !!userId,                              // userId yoksa istek atma
  select: user => user.firstName,                 // verinin bir kısmını al
  placeholderData: previousData => previousData,  // anahtar değişirken eski veriyi göster
  refetchInterval: 30_000,                        // 30 sn'de bir yenile
});
```

> 🌐 **React'te:** `useQuery` ve tüm seçenekleri **birebir aynı**.

---

## 11.6 Sorguları Custom Hook'larda Toplamak

```tsx
// features/products/api.ts
import { useQuery, queryOptions } from "@tanstack/react-query";
import { api } from "@/lib/api";

// Anahtar fabrikası
export const productKeys = {
  all: ["products"] as const,
  list: (params: { q?: string; category?: string }) => [...productKeys.all, "list", params] as const,
  detail: (id: string) => [...productKeys.all, "detail", id] as const,
};

export const productQuery = (id: string) =>
  queryOptions({
    queryKey: productKeys.detail(id),
    queryFn: () => api<Product>(`/products/${id}`),
    staleTime: 5 * 60_000,
  });

export function useProduct(id: string) {
  return useQuery(productQuery(id));
}
```

```tsx
const { data: product, isPending } = useProduct(id);
```

- **`queryOptions`** → anahtar + fonksiyon + ayarları tipli tutar; `useQuery`, prefetch ve önbellek okumada tekrar kullanılır.
- **Anahtar fabrikası** → yazım hatasını önler; `productKeys.all` ile toplu geçersiz kılma kolaylaşır.

> 🌐 **React'te:** Birebir aynı organizasyon.

---

## 11.7 React Native Entegrasyonu: Odak, Ağ Durumu, Ekran ⭐

Web'de TanStack Query tarayıcı olaylarını kendisi dinler. RN'de bu bağlantı **bir kez elle** kurulur.

### 1) Uygulama öne gelince yenile + 2) Ağ durumu

```bash
npx expo install expo-network
```

```tsx
// lib/query-setup.ts
import { AppState, Platform, type AppStateStatus } from "react-native";
import { focusManager, onlineManager } from "@tanstack/react-query";
import * as Network from "expo-network";

export function setupReactQuery() {
  // Uygulama öne gelince → bayat sorguları yenile
  const appStateSub = AppState.addEventListener("change", (status: AppStateStatus) => {
    if (Platform.OS !== "web") focusManager.setFocused(status === "active");
  });

  // İnternet durumu → kesikken istekler duraklatılır, gelince devam eder
  onlineManager.setEventListener(setOnline => {
    const sub = Network.addNetworkStateListener(state => setOnline(!!state.isConnected));
    return () => sub.remove();
  });

  return () => appStateSub.remove();
}
```

```tsx
// app/_layout.tsx
useEffect(() => setupReactQuery(), []);
```

> Alternatif: `expo-network` yerine `@react-native-community/netinfo`.

### 3) Ekran tekrar odaklanınca yenile

```tsx
// hooks/useRefreshOnFocus.ts
import { useCallback, useRef } from "react";
import { useFocusEffect } from "expo-router";
import { useQueryClient } from "@tanstack/react-query";

export function useRefreshOnFocus() {
  const queryClient = useQueryClient();
  const firstTime = useRef(true);

  useFocusEffect(
    useCallback(() => {
      if (firstTime.current) {   // ilk açılışta zaten çekiliyor
        firstTime.current = false;
        return;
      }
      queryClient.refetchQueries({ stale: true, type: "active" });
    }, [queryClient])
  );
}
```

> 📌 TanStack Query dokümanlarındaki örnekler `@react-navigation/native` kullanır; Expo Router'da (SDK 56+) `useFocusEffect` / `useIsFocused` **`expo-router`**'dan alınır.

### 4) Görünmeyen ekranları susturmak

```tsx
import { useIsFocused } from "expo-router";

const isFocused = useIsFocused();
const { data } = useQuery({ ...productQuery(id), subscribed: isFocused });
```

### 5) Aşağı çekip yenileme

```tsx
const { data, refetch, isRefetching } = useQuery(/* ... */);

<FlatList data={data} refreshing={isRefetching} onRefresh={refetch} /* ... */ />
```

> 🌐 **React'te:** 1 ve 2 **gerekmez** (tarayıcının `visibilitychange` ve `online/offline` olayları otomatik dinlenir). 3 ve 4 web'de yoktur. **Bu konunun asıl mobil farkı budur.**

---

## 11.8 useInfiniteQuery: Sonsuz Kaydırma

Konu 8'deki `loading`, `refreshing`, `loadingMore`, `hasMore`, `error` state'leri ve çift tetiklenme koruması şuna dönüşür:

```tsx
import { useInfiniteQuery } from "@tanstack/react-query";

const PAGE_SIZE = 20;

export function useProductsInfinite(q: string) {
  return useInfiniteQuery({
    queryKey: productKeys.list({ q }),
    queryFn: ({ pageParam, signal }) =>
      api<ProductsResponse>(
        q
          ? `/products/search?q=${encodeURIComponent(q)}&limit=${PAGE_SIZE}&skip=${pageParam}`
          : `/products?limit=${PAGE_SIZE}&skip=${pageParam}`,
        { signal } // anahtar değişince eski istek otomatik iptal
      ),
    initialPageParam: 0,
    getNextPageParam: lastPage => {
      const next = lastPage.skip + lastPage.limit;
      return next < lastPage.total ? next : undefined; // undefined → sayfa yok
    },
  });
}
```

```tsx
const { data, fetchNextPage, hasNextPage, isFetchingNextPage, refetch, isRefetching, isPending } =
  useProductsInfinite(debouncedQuery);

const products = data?.pages.flatMap(p => p.products) ?? []; // sayfaları birleştir

<FlatList
  data={products}
  onEndReached={() => hasNextPage && !isFetchingNextPage && fetchNextPage()}
  onEndReachedThreshold={0.5}
  refreshing={isRefetching}
  onRefresh={refetch}
  ListFooterComponent={isFetchingNextPage ? <ActivityIndicator /> : null}
  /* ... */
/>
```

- `data.pages` → her sayfanın cevabı ayrı eleman; `flatMap` ile birleştirilir.
- `signal` → sorgu iptal edilince istek de iptal edilir (elle `AbortController` gerekmez).
- Arama metni değişince anahtar değişir → baştan yüklenir.

> 🌐 **React'te:** Birebir aynı; web'de `onEndReached` yerine `IntersectionObserver`.

---

## 11.9 useMutation: Veri Göndermek ⭐

```tsx
import { useMutation, useQueryClient } from "@tanstack/react-query";

export function useAddProduct() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (input: { title: string; price: number }) =>
      api<Product>("/products/add", { method: "POST", body: input }),

    onSuccess: () => {
      // İlgili tüm sorgular eski → ekrandakiler yeniden çekilsin
      queryClient.invalidateQueries({ queryKey: productKeys.all });
    },
  });
}
```

```tsx
const addProduct = useAddProduct();

<Pressable
  disabled={addProduct.isPending}
  onPress={() =>
    addProduct.mutate(
      { title: "Yeni kulaklık", price: 999 },
      {
        onSuccess: () => router.back(),
        onError: e => Alert.alert("Hata", e.message),
      }
    )
  }
>
  <Text>{addProduct.isPending ? "Kaydediliyor..." : "Kaydet"}</Text>
</Pressable>
```

| API                       | Açıklama                                                        |
| ------------------------- | --------------------------------------------------------------- |
| `mutate(veri)`            | İsteği başlatır                                                 |
| `mutateAsync(veri)`       | `await` edilebilir Promise döndürür (RHF `onSubmit` için)       |
| `isPending`, `isError`, `error`, `isSuccess`, `reset()` | Durumlar                          |
| **`invalidateQueries`**   | "Bu veriler eski" → ekrandakiler otomatik yeniden çekilir       |

### İyimser güncelleme (optimistic update)

Arayüz **hemen** güncellenir, hata olursa geri alınır:

```tsx
export function useToggleFavorite() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (product: Product) =>
      api(`/products/${product.id}`, { method: "PUT", body: { isFavorite: !product.isFavorite } }),

    onMutate: async product => {
      const key = productKeys.detail(String(product.id));
      await queryClient.cancelQueries({ queryKey: key });          // çakışan istekleri durdur
      const previous = queryClient.getQueryData<Product>(key);     // geri almak için sakla
      queryClient.setQueryData<Product>(key, old =>                // önbelleği hemen güncelle
        old ? { ...old, isFavorite: !old.isFavorite } : old
      );
      return { previous, key };
    },

    onError: (_err, _product, context) => {
      if (context) queryClient.setQueryData(context.key, context.previous); // geri al
    },

    onSettled: (_data, _err, product) => {
      queryClient.invalidateQueries({ queryKey: productKeys.detail(String(product.id)) }); // eşitle
    },
  });
}
```

> Mobilde ağ gecikmesi daha belirgin olduğu için iyimser güncelleme "hızlı uygulama" hissinde büyük fark yaratır.

> 🌐 **React'te:** `useMutation`, `invalidateQueries`, iyimser güncelleme **birebir aynı**.

---

## 11.10 Önbellekten Anında Göstermek: Prefetch ve Placeholder

### placeholderData: listedeki veriyi detayda hemen göster

```tsx
import { useQuery, useQueryClient, type InfiniteData } from "@tanstack/react-query";

const queryClient = useQueryClient();

const { data: product } = useQuery({
  ...productQuery(id),
  placeholderData: () => {
    const lists = queryClient.getQueriesData<InfiniteData<ProductsResponse>>({
      queryKey: [...productKeys.all, "list"],
    });
    for (const [, list] of lists) {
      const found = list?.pages.flatMap(p => p.products).find(p => String(p.id) === id);
      if (found) return found as Product;
    }
  },
});
```

### prefetchQuery: parmak değdiği an çekmeye başla

```tsx
<Pressable
  onPressIn={() => queryClient.prefetchQuery(productQuery(String(item.id)))}
  onPress={() => router.push(`/product/${item.id}`)}
>
```

> `onPressIn` ile `onPress` arasındaki kısa süre, detayın çoğu zaman dolu açılmasına yeter.

> 🌐 **React'te:** Aynı teknikler; web'de prefetch genelde `onMouseEnter` (hover) ile. Mobilde hover yok → `onPressIn`.

---

## 11.11 Hata Yönetimi

### Akıllı tekrar deneme

`useQuery` varsayılan olarak başarısız isteği **3 kez**, artan aralıklarla dener. 4xx hatalarında anlamsızdır:

```tsx
new QueryClient({
  defaultOptions: {
    queries: {
      retry: (failureCount, error) => {
        if (error instanceof ApiError && error.status >= 400 && error.status < 500) return false;
        return failureCount < 2;
      },
    },
  },
});
```

- Mutasyonlar varsayılan olarak **tekrar denenmez** (aynı siparişi iki kez göndermemek için).

### "Tekrar dene" ekranı

```tsx
function ErrorView({ message, onRetry }: { message: string; onRetry: () => void }) {
  return (
    <View style={{ flex: 1, alignItems: "center", justifyContent: "center", gap: 12, padding: 24 }}>
      <Text style={{ fontSize: 40 }}>📡</Text>
      <Text style={{ textAlign: "center", color: "#6b7280" }}>{message}</Text>
      <Pressable
        onPress={onRetry}
        style={{ backgroundColor: "#2563eb", paddingHorizontal: 20, paddingVertical: 10, borderRadius: 8 }}
      >
        <Text style={{ color: "white", fontWeight: "600" }}>Tekrar dene</Text>
      </Pressable>
    </View>
  );
}
```

- 401 (oturum süresi doldu) gibi global hatalar `QueryCache`'in `onError`'ı ile tek yerde yakalanabilir (Konu 12–13).

---

## 11.12 Çevrimdışı ve Kalıcı Önbellek

- TanStack Query önbelleği **bellektedir**; uygulama kapanınca silinir.
- Cihaza kaydetmek için: `@tanstack/query-async-storage-persister` + `PersistQueryClientProvider`.
- Kurulumu **Konu 13 (Yerel Veri Saklama)**'da yapılacak.

---

## 11.13 DevTools

- Web'deki TanStack Query DevTools paneli RN ekranında doğrudan çalışmaz.
- RN / Expo'ya özel araçlar ve eklentiler vardır (bilgisayarda çalışan harici debug uygulamaları vb.).
- Detaylar **Konu 16 (Debugging)**'da.

---

## 11.14 Örnek: TanStack Query ile Ürün Uygulaması

Sonsuz kaydırma + arama + pull-to-refresh, önbellekten anında açılan detay, prefetch, ekran odağında yenileme.

```bash
npx expo install @tanstack/react-query expo-network expo-image
```

```
lib/
├── api.ts                   → 11.3
└── query-setup.ts           → 11.7
features/products/
└── queries.ts               → tipler, anahtarlar, hook'lar
hooks/
├── useDebounce.ts           → Konu 7
└── useRefreshOnFocus.ts     → 11.7
app/
├── _layout.tsx              → QueryClientProvider
├── index.tsx                → liste
└── product/[id].tsx         → detay
```

### `features/products/queries.ts`

```tsx
import { queryOptions, useInfiniteQuery, useQuery, useQueryClient, type InfiniteData } from "@tanstack/react-query";
import { api } from "@/lib/api";

export type Product = {
  id: number;
  title: string;
  price: number;
  thumbnail: string;
  rating: number;
  description?: string;
  images?: string[];
};
export type ProductsResponse = { products: Product[]; total: number; skip: number; limit: number };

const PAGE_SIZE = 20;
const FIELDS = "title,price,thumbnail,rating";

export const productKeys = {
  all: ["products"] as const,
  lists: () => [...productKeys.all, "list"] as const,
  list: (q: string) => [...productKeys.lists(), { q }] as const,
  detail: (id: string) => [...productKeys.all, "detail", id] as const,
};

export const productQuery = (id: string) =>
  queryOptions({
    queryKey: productKeys.detail(id),
    queryFn: ({ signal }) => api<Product>(`/products/${id}`, { signal }),
    staleTime: 5 * 60_000,
  });

export function useProductsInfinite(q: string) {
  return useInfiniteQuery({
    queryKey: productKeys.list(q),
    queryFn: ({ pageParam, signal }) =>
      api<ProductsResponse>(
        q
          ? `/products/search?q=${encodeURIComponent(q)}&limit=${PAGE_SIZE}&skip=${pageParam}&select=${FIELDS}`
          : `/products?limit=${PAGE_SIZE}&skip=${pageParam}&select=${FIELDS}`,
        { signal }
      ),
    initialPageParam: 0,
    getNextPageParam: last => (last.skip + last.limit < last.total ? last.skip + last.limit : undefined),
  });
}

export function useProduct(id: string) {
  const queryClient = useQueryClient();

  return useQuery({
    ...productQuery(id),
    // Liste önbelleğinde varsa, detay gelene kadar onu göster
    placeholderData: () => {
      const lists = queryClient.getQueriesData<InfiniteData<ProductsResponse>>({ queryKey: productKeys.lists() });
      for (const [, list] of lists) {
        const found = list?.pages.flatMap(p => p.products).find(p => String(p.id) === id);
        if (found) return found;
      }
      return undefined;
    },
  });
}
```

### `app/_layout.tsx`

```tsx
import { useEffect } from "react";
import { Stack } from "expo-router";
import { QueryClient, QueryClientProvider } from "@tanstack/react-query";
import { ApiError } from "@/lib/api";
import { setupReactQuery } from "@/lib/query-setup";

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 60_000,
      retry: (count, error) =>
        error instanceof ApiError && error.status >= 400 && error.status < 500 ? false : count < 2,
    },
  },
});

export default function RootLayout() {
  useEffect(() => setupReactQuery(), []);

  return (
    <QueryClientProvider client={queryClient}>
      <Stack screenOptions={{ headerTintColor: "#2563eb" }}>
        <Stack.Screen name="index" options={{ title: "Ürünler", headerLargeTitle: true }} />
        <Stack.Screen name="product/[id]" options={{ title: "", headerBackTitle: "Geri" }} />
      </Stack>
    </QueryClientProvider>
  );
}
```

### `app/index.tsx`

```tsx
import { useState, useCallback, memo } from "react";
import { View, Text, FlatList, Pressable, ActivityIndicator, StyleSheet } from "react-native";
import { Stack, useRouter } from "expo-router";
import { Image } from "expo-image";
import { useQueryClient } from "@tanstack/react-query";
import { useDebounce } from "@/hooks/useDebounce";
import { useRefreshOnFocus } from "@/hooks/useRefreshOnFocus";
import { productQuery, useProductsInfinite, type Product } from "@/features/products/queries";

const ProductRow = memo(function ProductRow({
  product,
  onPressIn,
  onPress,
}: {
  product: Product;
  onPressIn: (id: number) => void;
  onPress: (id: number) => void;
}) {
  return (
    <Pressable
      onPressIn={() => onPressIn(product.id)}
      onPress={() => onPress(product.id)}
      style={({ pressed }) => [styles.row, pressed && { opacity: 0.7 }]}
    >
      <Image source={product.thumbnail} style={styles.thumb} contentFit="cover" />
      <View style={{ flex: 1, gap: 4 }}>
        <Text style={styles.title} numberOfLines={1}>{product.title}</Text>
        <Text style={styles.meta}>⭐ {product.rating.toFixed(1)}</Text>
      </View>
      <Text style={styles.price}>${product.price}</Text>
    </Pressable>
  );
});

export default function ProductsScreen() {
  const router = useRouter();
  const queryClient = useQueryClient();
  const [query, setQuery] = useState("");
  const debouncedQuery = useDebounce(query.trim(), 300);

  const {
    data, isPending, isError, error, refetch, isRefetching,
    fetchNextPage, hasNextPage, isFetchingNextPage,
  } = useProductsInfinite(debouncedQuery);

  useRefreshOnFocus();

  const products = data?.pages.flatMap(p => p.products) ?? [];

  const handlePressIn = useCallback(
    (id: number) => queryClient.prefetchQuery(productQuery(String(id))),
    [queryClient]
  );
  const handlePress = useCallback((id: number) => router.push(`/product/${id}`), [router]);

  return (
    <>
      {/* iOS'ta başlıkta yerel arama çubuğu */}
      <Stack.Screen
        options={{
          headerSearchBarOptions: {
            placeholder: "Ürün ara",
            onChangeText: e => setQuery(e.nativeEvent.text),
          },
        }}
      />

      {isPending ? (
        <ActivityIndicator size="large" style={{ marginTop: 40 }} />
      ) : isError ? (
        <View style={styles.center}>
          <Text style={styles.empty}>⚠️ {error.message}</Text>
          <Pressable onPress={() => refetch()} style={styles.retry}>
            <Text style={{ color: "white", fontWeight: "600" }}>Tekrar dene</Text>
          </Pressable>
        </View>
      ) : (
        <FlatList
          data={products}
          keyExtractor={item => item.id.toString()}
          renderItem={({ item }) => (
            <ProductRow product={item} onPressIn={handlePressIn} onPress={handlePress} />
          )}
          contentInsetAdjustmentBehavior="automatic"
          contentContainerStyle={products.length === 0 ? styles.center : styles.list}
          refreshing={isRefetching}
          onRefresh={refetch}
          onEndReached={() => {
            if (hasNextPage && !isFetchingNextPage) fetchNextPage();
          }}
          onEndReachedThreshold={0.5}
          keyboardDismissMode="on-drag"
          ListEmptyComponent={<Text style={styles.empty}>Sonuç bulunamadı 🔍</Text>}
          ListFooterComponent={
            isFetchingNextPage ? <ActivityIndicator style={{ marginVertical: 16 }} /> :
            !hasNextPage && products.length > 0 ? <Text style={styles.end}>Hepsi bu kadar 🎉</Text> : null
          }
        />
      )}
    </>
  );
}

const styles = StyleSheet.create({
  list: { padding: 16, gap: 8 },
  center: { flex: 1, alignItems: "center", justifyContent: "center", gap: 12, padding: 24 },
  row: { flexDirection: "row", alignItems: "center", gap: 12, backgroundColor: "white", borderRadius: 12, padding: 12 },
  thumb: { width: 56, height: 56, borderRadius: 8, backgroundColor: "#e5e7eb" },
  title: { fontSize: 15, fontWeight: "600" },
  meta: { color: "#6b7280", fontSize: 13 },
  price: { fontSize: 16, fontWeight: "700", color: "#2563eb" },
  empty: { color: "#6b7280", fontSize: 16, textAlign: "center" },
  end: { textAlign: "center", color: "#9ca3af", marginVertical: 16 },
  retry: { backgroundColor: "#2563eb", paddingHorizontal: 20, paddingVertical: 10, borderRadius: 8 },
});
```

### `app/product/[id].tsx`

```tsx
import { ScrollView, Text, View, ActivityIndicator, Pressable, StyleSheet } from "react-native";
import { Stack, useLocalSearchParams } from "expo-router";
import { Image } from "expo-image";
import { useProduct } from "@/features/products/queries";

export default function ProductDetail() {
  const { id } = useLocalSearchParams<{ id: string }>();
  const { data: product, isPending, isError, error, refetch, isPlaceholderData } = useProduct(id);

  if (isPending) return <ActivityIndicator style={{ marginTop: 40 }} />;
  if (isError) {
    return (
      <View style={styles.center}>
        <Text>⚠️ {error.message}</Text>
        <Pressable onPress={() => refetch()}>
          <Text style={{ color: "#2563eb" }}>Tekrar dene</Text>
        </Pressable>
      </View>
    );
  }

  return (
    <>
      <Stack.Screen options={{ title: product.title }} />
      <ScrollView contentInsetAdjustmentBehavior="automatic" contentContainerStyle={styles.container}>
        <Image
          source={product.images?.[0] ?? product.thumbnail} // önce küçük, sonra büyük resim
          style={styles.image}
          contentFit="contain"
          transition={200}
        />
        <Text style={styles.title}>{product.title}</Text>
        <Text style={styles.price}>${product.price}  ·  ⭐ {product.rating}</Text>

        {/* Açıklama yalnızca detay sorgusunda var; placeholder sırasında iskelet */}
        {isPlaceholderData ? (
          <View style={{ gap: 8 }}>
            <View style={styles.skeleton} />
            <View style={[styles.skeleton, { width: "70%" }]} />
          </View>
        ) : (
          <Text style={styles.desc}>{product.description}</Text>
        )}
      </ScrollView>
    </>
  );
}

const styles = StyleSheet.create({
  container: { padding: 16, gap: 12 },
  center: { flex: 1, alignItems: "center", justifyContent: "center", gap: 12 },
  image: { width: "100%", aspectRatio: 1, backgroundColor: "white", borderRadius: 16 },
  title: { fontSize: 22, fontWeight: "700" },
  price: { fontSize: 18, color: "#2563eb", fontWeight: "600" },
  desc: { fontSize: 16, lineHeight: 24, color: "#374151" },
  skeleton: { height: 14, borderRadius: 7, backgroundColor: "#e5e7eb", width: "100%" },
});
```

### Örnekte kullanılan teknikler

| Teknik                                   | Nerede                                                  |
| ---------------------------------------- | ------------------------------------------------------- |
| Sonsuz kaydırma + arama + iptal          | `useProductsInfinite` (`signal`, anahtar değişimi)      |
| Pull-to-refresh                          | `refreshing={isRefetching}` + `onRefresh={refetch}`     |
| Anında açılan detay                      | `placeholderData` + `isPlaceholderData` iskeleti        |
| Önceden çekme                            | `onPressIn` + `prefetchQuery`                           |
| Ekrana dönünce yenileme                  | `useRefreshOnFocus`                                     |
| Uygulama odağı + ağ durumu               | `setupReactQuery` (`focusManager`, `onlineManager`)     |
| Akıllı retry                             | 4xx'te tekrar denememe                                  |
| iOS yerel arama çubuğu                   | `headerSearchBarOptions`                                |
| Anahtar fabrikası + `queryOptions`       | `productKeys`, `productQuery`                           |

> Konu 8'deki altı state ve tüm korumalar `useInfiniteQuery`'ye devredildi.

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Ortak olanlar (konunun büyük kısmı)

- `fetch`, `async/await`, `AbortController` / `AbortSignal.timeout`
- API katmanı, hata sınıfı, Zod ile cevap doğrulama, axios
- Server state / client state ayrımı
- **TanStack Query'nin tamamı:** `QueryClientProvider`, `useQuery`, `queryKey`, `staleTime` / `gcTime`, `enabled`, `select`, `placeholderData`, `queryOptions`, anahtar fabrikaları, `useInfiniteQuery`, `useMutation`, `invalidateQueries`, iyimser güncelleme, `prefetchQuery`, retry ayarları
- "Gizli anahtar istemciye konmaz" kuralı

### ⚖️ Farklı olanlar

| Konu                              | React (Web)                              | React Native                                                  |
| --------------------------------- | ---------------------------------------- | ------------------------------------------------------------- |
| **`localhost`**                   | Bilgisayarın kendisi                     | Telefonun kendisi → emülatörde `10.0.2.2`, cihazda LAN IP     |
| **HTTP**                          | Serbest                                  | Production'da HTTPS zorunlu (ATS / cleartext)                 |
| **CORS**                          | Var                                      | **Yok** (web sürümü hariç)                                    |
| **Ortam değişkeni öneki**         | `VITE_` / `NEXT_PUBLIC_`                 | `EXPO_PUBLIC_`                                                |
| **Odağa dönünce yenileme**        | Otomatik (`visibilitychange`)            | `focusManager` + `AppState` ile **bir kez bağlanır**          |
| **Çevrimiçi / çevrimdışı**        | Otomatik (`online` / `offline`)          | `onlineManager` + `expo-network` / NetInfo                    |
| **Ekrana dönünce yenileme**       | Gerek yok (sayfa yeniden mount olur)     | `useFocusEffect` + `refetchQueries`                           |
| **Görünmeyen ekranı susturma**    | —                                        | `subscribed: useIsFocused()`                                  |
| **Prefetch tetikleyici**          | `onMouseEnter` (hover)                   | `onPressIn`                                                   |
| **Sonsuz kaydırma tetikleyici**   | `IntersectionObserver`                   | `FlatList onEndReached`                                       |
| **Pull-to-refresh**               | Kütüphane                                | `refreshing={isRefetching} onRefresh={refetch}`               |
| **DevTools**                      | Hazır panel                              | RN'e özel araçlar / eklentiler                                |

### Aynı kurulumun iki hali

```tsx
// React (Web) — main.tsx
const queryClient = new QueryClient();

createRoot(document.getElementById("root")!).render(
  <QueryClientProvider client={queryClient}>
    <App />
  </QueryClientProvider>
);
// Odak ve ağ durumu: tarayıcıdan otomatik ✅

// React Native — app/_layout.tsx
const queryClient = new QueryClient();

export default function RootLayout() {
  useEffect(() => setupReactQuery(), []); // AppState + expo-network bağlantısı
  return (
    <QueryClientProvider client={queryClient}>
      <Stack />
    </QueryClientProvider>
  );
}
```

---

## Özet

- **Server state** (sunucudaki verinin kopyası) ile **client state** ayrı araçlarla yönetilir.
- RN'de `fetch` aynıdır; ama `localhost` telefonda çalışmaz, production'da **HTTPS** zorunludur, **CORS yoktur**.
- `EXPO_PUBLIC_` değişkenleri pakete gömülür → **gizli anahtar konmaz**.
- Ağ işleri tek bir **API katmanında** toplanır; cevaplar gerekirse **Zod** ile doğrulanır.
- **`useQuery`**: `queryKey` (bağımlı her değişken içinde) + `queryFn`; `isPending` vs `isFetching`; `staleTime` / `gcTime`.
- Sorgular **custom hook**'larda, **`queryOptions`** ve **anahtar fabrikası** ile toplanır.
- RN entegrasyonu: **`focusManager` + `AppState`**, **`onlineManager` + `expo-network`**, **`useRefreshOnFocus`**, `subscribed: useIsFocused()`.
- **`useInfiniteQuery`** sonsuz kaydırmayı; **`useMutation` + `invalidateQueries`** yazma işlemlerini; **iyimser güncelleme** anlık arayüzü sağlar.
- **`placeholderData`** ve **`prefetchQuery` (`onPressIn`)** ile ekranlar dolu açılır.
- 4xx'te retry yapılmaz; kullanıcıya her zaman **"Tekrar dene"** sunulur.
- Kalıcı önbellek → Konu 13; DevTools → Konu 16.

---

**Önceki konu:** [10 - Navigasyon](./10-navigasyon.md) | **Sonraki konu:** [12 - Global State Yönetimi](./12-global-state.md)
