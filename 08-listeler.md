# 08 - Listeler: FlatList ve SectionList

> Mobil uygulamaların büyük kısmı listelerden oluşur: mesajlar, ürünler, bildirimler, kişiler, akışlar.
> Web'de kütüphanelerle kurulan liste özelliklerinin çoğu React Native'de **FlatList'in hazır prop'ları** olarak gelir; buna karşılık mobilde **performansa çok daha erken** dikkat etmek gerekir.

## İçindekiler

- [8.1 Neden map Yetmiyor? Sanallaştırma](#81-neden-map-yetmiyor-sanallaştırma)
- [8.2 FlatList Temelleri](#82-flatlist-temelleri)
- [8.3 Liste Yapı Taşları](#83-liste-yapı-taşları)
- [8.4 Yatay Liste, Izgara, Ters Liste](#84-yatay-liste-ızgara-ters-liste)
- [8.5 Aşağı Çekip Yenileme](#85-aşağı-çekip-yenileme-pull-to-refresh)
- [8.6 Sonsuz Kaydırma](#86-sonsuz-kaydırma-infinite-scroll)
- [8.7 Performans](#87-performans-)
- [8.8 Kaydırmayı Kontrol Etmek](#88-kaydırmayı-kontrol-etmek)
- [8.9 FlatList'i ScrollView İçine Koymamak](#89-️-flatlisti-scrollview-içine-koymamak)
- [8.10 SectionList](#810-sectionlist-gruplu-listeler)
- [8.11 Arama ve Filtreleme](#811-arama-ve-filtreleme)
- [8.12 Alternatifler: FlashList ve Legend List](#812-alternatifler-flashlist-ve-legend-list)
- [8.13 Örnek: Sonsuz Kaydırmalı Ürün Listesi](#813-örnek-sonsuz-kaydırmalı-ürün-listesi)
- [React (Web) ile Karşılaştırma](#-react-web-ile-karşılaştırma)
- [Özet](#özet)

---

## 8.1 Neden `map` Yetmiyor? Sanallaştırma

```tsx
<ScrollView>
  {products.map(p => <ProductCard key={p.id} product={p} />)}
</ScrollView>
```

1.000 ürün varsa **1.000 kartın hepsi** bir anda oluşturulur; ekranda ise aynı anda 6-8 tanesi görünür.
Sonuç: geç açılan ekran, yüksek bellek, takılan kaydırma.

**FlatList sanallaştırma (virtualization) yapar:** yalnızca ekranda görünenleri ve yakınındakileri render eder.

```
       ┌───────────────┐
       │  (render yok) │  ← çok yukarıda: bellekten çıkarıldı
       ├───────────────┤
       │   tampon      │  ← hazırda bekliyor
  ┌────┼───────────────┼────┐
  │    │   Ürün 21     │    │
  │EKRAN   Ürün 22     │    │  ← görünen
  │    │   Ürün 23     │    │
  └────┼───────────────┼────┘
       │   tampon      │  ← hazırda bekliyor
       ├───────────────┤
       │  (render yok) │  ← henüz çizilmedi
       └───────────────┘
```

| İçerik                                   | Kullanılacak            |
| ---------------------------------------- | ----------------------- |
| Kısa ve sabit                            | `ScrollView` + `map`    |
| Uzun, dinamik veya sonsuz                | **`FlatList`**          |

> 🌐 **React'te:** Web'de çok uzun listelerde aynı sorun yaşanır ve `react-window`, `react-virtuoso`, TanStack Virtual gibi kütüphaneler kullanılır. RN'de sanallaştırma **hazır gelir** ve mobilde çok daha erken ihtiyaç duyulur.

---

## 8.2 FlatList Temelleri

```tsx
import { FlatList, Text, View } from "react-native";

type Product = { id: string; name: string; price: number };

const products: Product[] = [
  { id: "1", name: "Kalem", price: 10 },
  { id: "2", name: "Defter", price: 45 },
  { id: "3", name: "Silgi", price: 5 },
];

export default function ProductList() {
  return (
    <FlatList
      data={products}                          // 1) veri dizisi
      keyExtractor={item => item.id}           // 2) benzersiz anahtar
      renderItem={({ item, index }) => (       // 3) her eleman nasıl çizilecek
        <View style={{ padding: 16 }}>
          <Text>{index + 1}. {item.name} — {item.price} ₺</Text>
        </View>
      )}
    />
  );
}
```

| Prop           | Görevi                                                           |
| -------------- | ---------------------------------------------------------------- |
| `data`         | Veri dizisi                                                      |
| `keyExtractor` | `key`'in karşılığı; **string** döndürmeli (`item.id.toString()`) |
| `renderItem`   | Obje alır: `{ item, index, separators }`                         |

> ⚠️ **Sık hata:** `renderItem={item => ...}` değil, **`renderItem={({ item }) => ...}`**

### TypeScript ile

```tsx
import type { ListRenderItem } from "react-native";

const renderItem: ListRenderItem<Product> = ({ item }) => <ProductRow product={item} />;

<FlatList data={products} keyExtractor={item => item.id} renderItem={renderItem} />
```

> ⚠️ **FlatList'in bir yüksekliği olmalıdır.** `flex: 1` olan bir ebeveyn içinde bulunmalı; aksi halde görünmez veya kaydırmaz.

> 🌐 **React'te:** `products.map(item => <Row key={item.id} />)`. FlatList'te `map` → `data` + `renderItem`, `key` → `keyExtractor`.

---

## 8.3 Liste Yapı Taşları

```tsx
<FlatList
  data={products}
  keyExtractor={item => item.id}
  renderItem={({ item }) => <ProductRow product={item} />}

  ListHeaderComponent={<Text style={styles.title}>Ürünler</Text>}   // en üstte (listeyle kayar)
  ListFooterComponent={<Text>Listenin sonu</Text>}                 // en altta
  ListEmptyComponent={<Text>Henüz ürün yok 🛒</Text>}              // data boşsa
  ItemSeparatorComponent={() => <View style={styles.separator} />} // elemanlar arası

  contentContainerStyle={{ padding: 16, gap: 8 }}
  showsVerticalScrollIndicator={false}
/>
```

- `ItemSeparatorComponent` → ilk elemanın üstünde ve son elemanın altında **çizilmez**.
- `ListEmptyComponent` → "boş liste" için ayrıca `if` yazmaya gerek kalmaz.

Boş durumu ortalamak:

```tsx
contentContainerStyle={products.length === 0 ? { flex: 1, justifyContent: "center" } : undefined}
```

> 🌐 **React'te:** Hazır karşılığı yok; liste öncesi/sonrasına JSX yazılır, boşluk kontrolü `{items.length === 0 ? ... : ...}` ile yapılır.

---

## 8.4 Yatay Liste, Izgara, Ters Liste

### Yatay (kategori şeritleri, hikayeler)

```tsx
<FlatList
  horizontal
  data={categories}
  keyExtractor={c => c.id}
  renderItem={({ item }) => <Chip label={item.name} />}
  showsHorizontalScrollIndicator={false}
  contentContainerStyle={{ gap: 8, paddingHorizontal: 16 }}
/>
```

### Izgara (ürün galerisi)

```tsx
<FlatList
  data={products}
  numColumns={2}
  keyExtractor={p => p.id}
  renderItem={({ item }) => <ProductCard product={item} />}
  columnWrapperStyle={{ gap: 12 }}              // aynı satırdaki elemanlar arası
  contentContainerStyle={{ gap: 12, padding: 12 }}
/>
```

- Kartlara `flex: 1` verilirse eşit dağılır; son satır tek kalırsa tam genişlik olur → gerekirse sabit genişlik (`useWindowDimensions` hesabı).
- `numColumns` render sırasında **değiştirilemez**; değişecekse `key={numColumns}` verilerek liste yeniden oluşturulur.

### Ters (sohbet ekranı)

```tsx
<FlatList inverted data={messages} /* ... */ />
```

- Liste aşağıdan başlar.
- `data` **en yeniden eskiye** sıralı verilmelidir.

> 🌐 **React'te:** Yatay şerit `overflow-x: auto`, ızgara CSS Grid, sohbet listesi `flex-direction: column-reverse`.

---

## 8.5 Aşağı Çekip Yenileme (Pull-to-Refresh)

```tsx
const [refreshing, setRefreshing] = useState(false);

const handleRefresh = async () => {
  setRefreshing(true);
  await loadProducts();
  setRefreshing(false);
};

<FlatList
  data={products}
  /* ... */
  refreshing={refreshing}
  onRefresh={handleRefresh}
/>
```

- İki prop verildiğinde platformun yerel yenileme animasyonu otomatik gelir.
- ScrollView'de: `refreshControl={<RefreshControl refreshing={...} onRefresh={...} />}`

> 🌐 **React'te:** Component seviyesinde hazır karşılığı yok; kütüphane gerekir.

---

## 8.6 Sonsuz Kaydırma (Infinite Scroll)

```tsx
<FlatList
  data={products}
  /* ... */
  onEndReached={loadMore}         // sona yaklaşınca çağrılır
  onEndReachedThreshold={0.5}     // ekran yüksekliğinin %50'si kala tetikle
  ListFooterComponent={loadingMore ? <ActivityIndicator style={{ margin: 16 }} /> : null}
/>
```

> ⚠️ `onEndReached` **birden fazla kez** tetiklenebilir. Koruma şarttır:

```tsx
const loadMore = async () => {
  if (loadingMore || !hasMore) return; // zaten yükleniyorsa veya bittiyse çık
  setLoadingMore(true);
  // ...
};
```

> 🌐 **React'te:** Listenin sonuna konan bir eleman `IntersectionObserver` ile izlenir. RN'de bu hazır bir prop.

---

## 8.7 Performans ⭐

### 1) Satır component'ini ayır ve `memo` ile sar

```tsx
const ProductRow = memo(function ProductRow({ product, onPress }: Props) {
  return (
    <Pressable onPress={() => onPress(product.id)} style={styles.row}>
      <Text>{product.name}</Text>
    </Pressable>
  );
});
```

### 2) Satıra verilen fonksiyonları sabitle

```tsx
const handlePress = useCallback((id: string) => {
  router.push(`/product/${id}`);
}, []);

const renderItem = useCallback<ListRenderItem<Product>>(
  ({ item }) => <ProductRow product={item} onPress={handlePress} />,
  [handlePress]
);
```

> React Compiler açıksa bu sabitleme büyük ölçüde otomatik yapılır (Konu 7.9).

### 3) Satır yüksekliği sabitse `getItemLayout`

```tsx
const ITEM_HEIGHT = 72;

<FlatList
  /* ... */
  getItemLayout={(_, index) => ({ length: ITEM_HEIGHT, offset: ITEM_HEIGHT * index, index })}
/>
```

- FlatList her satırı ölçmek zorunda kalmaz → kaydırma ve `scrollToIndex` hızlanır.
- Satır yükseklikleri farklıysa **kullanılmaz**.

### 4) İnce ayar prop'ları

| Prop                    | Varsayılan        | Anlamı                                                                      |
| ----------------------- | ----------------- | --------------------------------------------------------------------------- |
| `initialNumToRender`    | 10                | İlk açılışta kaç satır çizilsin                                             |
| `maxToRenderPerBatch`   | 10                | Kaydırırken her turda kaç satır eklensin                                    |
| `windowSize`            | 21                | Ekranın kaç katı alan hazırda tutulsun (küçültmek belleği azaltır, hızlı kaydırmada boşluk görünebilir) |
| `removeClippedSubviews` | Android'de `true` | Ekran dışı view'ları native taraftan ayırır                                 |

> Bunlara **yalnızca sorun görüldüğünde** dokunulmalı; varsayılanlar çoğu durumda iyidir.

### 5) `extraData`

FlatList yalnızca `data` değişince yeniden render olur. `renderItem` dışarıdaki başka bir state'e bağlıysa bildirilmelidir:

```tsx
<FlatList data={items} extraData={selectedId} renderItem={/* ... */} />
```

### 6) Satırları hafif tut

- Satır içinde ağır hesaplama, büyük resim, iç içe FlatList'ten kaçınılmalı.
- Resimlerde `expo-image` kullanılmalı.

> 🌐 **React'te:** `memo` / `useCallback` mantığı aynı; ama web'de liste performansı nadiren bu kadar kritiktir. `getItemLayout` / `windowSize` ayarlarının karşılığı react-window'daki sabit `itemSize` gibi seçeneklerdir.

---

## 8.8 Kaydırmayı Kontrol Etmek

```tsx
const listRef = useRef<FlatList<Message>>(null);

<FlatList ref={listRef} /* ... */ />

listRef.current?.scrollToIndex({ index: 10, animated: true });
listRef.current?.scrollToOffset({ offset: 0, animated: true }); // başa dön
listRef.current?.scrollToEnd({ animated: true });               // sona git
```

### Görünür satırları izlemek

Görünen videoyu oynatmak, "okundu" işaretlemek vb. için:

```tsx
const onViewableItemsChanged = useRef(({ viewableItems }) => {
  console.log(viewableItems.map(v => v.item.id));
}).current;

<FlatList
  /* ... */
  onViewableItemsChanged={onViewableItemsChanged}
  viewabilityConfig={{ itemVisiblePercentThreshold: 50 }}
/>
```

> ⚠️ `onViewableItemsChanged` render'lar arasında **değişmemelidir**; bu yüzden `useRef` ile sabitlenir.

> 🌐 **React'te:** `element.scrollIntoView()`, `window.scrollTo()` ve `IntersectionObserver`.

---

## 8.9 ⚠️ FlatList'i ScrollView İçine Koymamak

```tsx
// ❌ Uyarı: "VirtualizedLists should never be nested inside plain ScrollViews..."
<ScrollView>
  <Header />
  <Banner />
  <FlatList data={products} /* ... */ />
</ScrollView>
```

Dıştaki ScrollView FlatList'e "sonsuz yükseklik" verir → görünür alan hesaplanamaz → **sanallaştırma bozulur** (hepsi çizilir).

```tsx
// ✅ Üstteki içerik ListHeaderComponent'e
<FlatList
  data={products}
  ListHeaderComponent={
    <>
      <Header />
      <Banner />
    </>
  }
  /* ... */
/>
```

> Farklı yönde iç içe kullanım sorun değildir: dikey FlatList içinde **yatay** FlatList (Netflix tarzı satırlar).

> 🌐 **React'te:** Böyle bir kısıt yok; iç içe kaydırılabilir alanlar serbestçe kullanılır.

---

## 8.10 SectionList: Gruplu Listeler

Kişiler (harfe göre), ayarlar (kategoriye göre), işlemler (tarihe göre) gibi **başlıklı gruplar** için.

```tsx
import { SectionList, Text, View } from "react-native";

type Contact = { id: string; name: string; phone: string };

const sections = [
  { title: "A", data: [{ id: "1", name: "Ahmet", phone: "0555..." }, { id: "2", name: "Ayşe", phone: "0532..." }] },
  { title: "B", data: [{ id: "3", name: "Burak", phone: "0544..." }] },
  { title: "C", data: [{ id: "4", name: "Ceren", phone: "0505..." }] },
];

export default function Contacts() {
  return (
    <SectionList
      sections={sections}
      keyExtractor={item => item.id}
      renderItem={({ item }) => (
        <View style={{ padding: 14, backgroundColor: "white" }}>
          <Text>{item.name}</Text>
        </View>
      )}
      renderSectionHeader={({ section }) => (
        <Text style={{ paddingHorizontal: 14, paddingVertical: 6, backgroundColor: "#eee", fontWeight: "700" }}>
          {section.title}
        </Text>
      )}
      stickySectionHeadersEnabled // başlık yukarıda yapışık kalsın
    />
  );
}
```

| Prop / Kavram                  | Açıklama                                                       |
| ------------------------------ | -------------------------------------------------------------- |
| `sections`                     | `[{ title, data: [...] }, ...]` — ek alanlar eklenebilir       |
| `renderSectionHeader`          | Her grubun başlığı                                             |
| `renderSectionFooter`          | Her grubun altı (isteğe bağlı)                                 |
| `SectionSeparatorComponent`    | Gruplar arası ayırıcı (isteğe bağlı)                           |
| `stickySectionHeadersEnabled`  | iOS'ta varsayılan açık, Android'de kapalı → açıkça yazılmalı   |

### Düz diziyi gruplara çevirmek

```tsx
function groupByLetter(contacts: Contact[]) {
  const groups = contacts.reduce<Record<string, Contact[]>>((acc, c) => {
    const letter = c.name[0].toLocaleUpperCase("tr-TR");
    (acc[letter] ??= []).push(c);
    return acc;
  }, {});

  return Object.keys(groups)
    .sort((a, b) => a.localeCompare(b, "tr"))
    .map(letter => ({ title: letter, data: groups[letter] }));
}
```

> `localeCompare(b, "tr")` → Ç, Ğ, İ, Ö, Ş, Ü Türkçe alfabe sırasına göre dizilir.

> 🌐 **React'te:** İç içe `map` ile çizilir; yapışkan başlık CSS `position: sticky` ile yapılır.

---

## 8.11 Arama ve Filtreleme

```tsx
const [query, setQuery] = useState("");
const debouncedQuery = useDebounce(query, 250); // Konu 7.11

const filtered = useMemo(() => {
  const q = debouncedQuery.trim().toLocaleLowerCase("tr-TR");
  if (!q) return contacts;
  return contacts.filter(c => c.name.toLocaleLowerCase("tr-TR").includes(q));
}, [contacts, debouncedQuery]);

<TextInput value={query} onChangeText={setQuery} placeholder="Ara..." />
<FlatList
  data={filtered}
  /* ... */
  keyboardShouldPersistTaps="handled"
  keyboardDismissMode="on-drag"
/>
```

- Filtrelenmiş liste **state'e konmaz**, hesaplanır (türetilmiş değer).
- `toLocaleLowerCase("tr-TR")` → "İ / ı" sorununu çözer.
- `keyboardDismissMode="on-drag"` → listeyi kaydırınca klavye kapanır (iOS'ta `"interactive"` da var).

> 🌐 **React'te:** Filtreleme mantığı birebir aynı. `keyboardDismissMode` web'de yoktur.

---

## 8.12 Alternatifler: FlashList ve Legend List

| Kütüphane                 | Özellik                                                                                      |
| ------------------------- | -------------------------------------------------------------------------------------------- |
| **FlashList** (Shopify)   | Satırları yok etmek yerine **geri dönüştürür** (recycling); daha az bellek, daha akıcı kaydırma. API'si FlatList'e çok benzer. |
| **Legend List**           | Yüksek performans; farklı yükseklikteki satırlarda ve sohbet tarzı listelerde güçlü.        |

```bash
npx expo install @shopify/flash-list
```

```tsx
import { FlashList } from "@shopify/flash-list";

<FlashList
  data={products}
  renderItem={({ item }) => <ProductRow product={item} />}
  keyExtractor={p => p.id}
/>
```

> **Öneri:** FlatList ile başlanmalı; ölçülmüş bir performans sorunu olduğunda FlashList'e geçmek genellikle import'u değiştirmek kadar kolaydır.

---

## 8.13 Örnek: Sonsuz Kaydırmalı Ürün Listesi

Gerçek API (dummyjson.com): arama, pull-to-refresh, sonsuz kaydırma, boş/hata durumları, `memo`'lu satır, `getItemLayout`.

> Gereken paket: `npx expo install expo-image`

```tsx
import { useState, useEffect, useCallback, memo } from "react";
import {
  View, Text, TextInput, FlatList, Pressable, ActivityIndicator, StyleSheet,
  type ListRenderItem,
} from "react-native";
import { Image } from "expo-image";
import { SafeAreaView } from "react-native-safe-area-context";

type Product = { id: number; title: string; price: number; thumbnail: string; rating: number };
type ApiResponse = { products: Product[]; total: number; skip: number; limit: number };

const PAGE_SIZE = 20;
const ITEM_HEIGHT = 88;

// --- Satır: memo ile sarılı ---
const ProductRow = memo(function ProductRow({
  product,
  onPress,
}: {
  product: Product;
  onPress: (id: number) => void;
}) {
  return (
    <Pressable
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
  const [products, setProducts] = useState<Product[]>([]);
  const [query, setQuery] = useState("");
  const [loading, setLoading] = useState(true);        // ilk yükleme
  const [refreshing, setRefreshing] = useState(false); // aşağı çekip yenileme
  const [loadingMore, setLoadingMore] = useState(false);
  const [hasMore, setHasMore] = useState(true);
  const [error, setError] = useState<string | null>(null);

  const fetchPage = useCallback(async (skip: number, q: string) => {
    const base = q
      ? `https://dummyjson.com/products/search?q=${encodeURIComponent(q)}`
      : "https://dummyjson.com/products?";
    const sep = q ? "&" : "";
    const res = await fetch(`${base}${sep}limit=${PAGE_SIZE}&skip=${skip}&select=title,price,thumbnail,rating`);
    if (!res.ok) throw new Error("Ürünler yüklenemedi");
    return (await res.json()) as ApiResponse;
  }, []);

  // İlk yükleme + arama değişince baştan yükle (basit debounce)
  useEffect(() => {
    let cancelled = false;
    const id = setTimeout(async () => {
      setLoading(true);
      setError(null);
      try {
        const data = await fetchPage(0, query.trim());
        if (cancelled) return;
        setProducts(data.products);
        setHasMore(data.products.length < data.total);
      } catch (e) {
        if (!cancelled) setError((e as Error).message);
      } finally {
        if (!cancelled) setLoading(false);
      }
    }, 300);

    return () => {
      cancelled = true;
      clearTimeout(id);
    };
  }, [query, fetchPage]);

  const handleRefresh = async () => {
    setRefreshing(true);
    try {
      const data = await fetchPage(0, query.trim());
      setProducts(data.products);
      setHasMore(data.products.length < data.total);
      setError(null);
    } catch (e) {
      setError((e as Error).message);
    } finally {
      setRefreshing(false);
    }
  };

  const loadMore = async () => {
    if (loading || loadingMore || !hasMore) return; // çift tetiklenme koruması
    setLoadingMore(true);
    try {
      const data = await fetchPage(products.length, query.trim());
      setProducts(prev => [...prev, ...data.products]);
      setHasMore(products.length + data.products.length < data.total);
    } catch {
      // sessizce geç; kullanıcı tekrar kaydırınca yeniden denenir
    } finally {
      setLoadingMore(false);
    }
  };

  const handlePress = useCallback((id: number) => {
    console.log("Ürün seçildi:", id); // Navigasyon konusunda detay sayfasına gidilecek
  }, []);

  const renderItem = useCallback<ListRenderItem<Product>>(
    ({ item }) => <ProductRow product={item} onPress={handlePress} />,
    [handlePress]
  );

  return (
    <SafeAreaView style={styles.screen} edges={["top"]}>
      <Text style={styles.header}>Ürünler</Text>

      <TextInput
        value={query}
        onChangeText={setQuery}
        placeholder="Ürün ara (ör. phone)"
        style={styles.search}
        autoCapitalize="none"
        clearButtonMode="while-editing"
      />

      {loading ? (
        <ActivityIndicator size="large" style={{ marginTop: 40 }} />
      ) : (
        <FlatList
          data={products}
          keyExtractor={item => item.id.toString()}
          renderItem={renderItem}
          getItemLayout={(_, index) => ({ length: ITEM_HEIGHT, offset: ITEM_HEIGHT * index, index })}
          contentContainerStyle={products.length === 0 ? styles.emptyContainer : styles.listContent}
          refreshing={refreshing}
          onRefresh={handleRefresh}
          onEndReached={loadMore}
          onEndReachedThreshold={0.5}
          keyboardDismissMode="on-drag"
          keyboardShouldPersistTaps="handled"
          ListEmptyComponent={
            <Text style={styles.empty}>{error ? `⚠️ ${error}` : "Sonuç bulunamadı 🔍"}</Text>
          }
          ListFooterComponent={
            loadingMore ? <ActivityIndicator style={{ marginVertical: 16 }} /> :
            !hasMore && products.length > 0 ? <Text style={styles.end}>Hepsi bu kadar 🎉</Text> : null
          }
        />
      )}
    </SafeAreaView>
  );
}

const styles = StyleSheet.create({
  screen: { flex: 1, backgroundColor: "#f3f4f6" },
  header: { fontSize: 28, fontWeight: "700", paddingHorizontal: 16, paddingTop: 8 },
  search: {
    margin: 16, padding: 12, backgroundColor: "white", borderRadius: 10,
    borderWidth: 1, borderColor: "#e5e7eb",
  },
  listContent: { paddingHorizontal: 16, paddingBottom: 24 },
  emptyContainer: { flex: 1, justifyContent: "center", alignItems: "center" },
  row: {
    height: ITEM_HEIGHT - 8, marginBottom: 8, flexDirection: "row", alignItems: "center",
    gap: 12, backgroundColor: "white", borderRadius: 12, paddingHorizontal: 12,
  },
  thumb: { width: 56, height: 56, borderRadius: 8, backgroundColor: "#e5e7eb" },
  title: { fontSize: 15, fontWeight: "600" },
  meta: { color: "#6b7280", fontSize: 13 },
  price: { fontSize: 16, fontWeight: "700", color: "#2563eb" },
  empty: { color: "#6b7280", fontSize: 16 },
  end: { textAlign: "center", color: "#9ca3af", marginVertical: 16 },
});
```

### Örnekte kullanılan teknikler

| Teknik                                    | Nerede                                                  |
| ----------------------------------------- | ------------------------------------------------------- |
| `memo` + `useCallback`                    | `ProductRow`, `handlePress`, `renderItem`               |
| `getItemLayout`                           | Sabit satır yüksekliği (`height: ITEM_HEIGHT - 8` + `marginBottom: 8`) |
| Pull-to-refresh                           | `refreshing` + `onRefresh`                              |
| Sonsuz kaydırma + çift istek koruması     | `onEndReached` + `loadMore` içindeki guard              |
| Boş / hata durumu                         | `ListEmptyComponent`                                    |
| Yükleniyor / liste sonu                   | `ListFooterComponent`                                   |
| Debounce + iptal                          | `setTimeout` + `cancelled` bayrağı                      |
| Klavye yönetimi                           | `keyboardDismissMode`, `keyboardShouldPersistTaps`      |

> Bu ekrandaki loading / refreshing / loadingMore / hasMore / error kalabalığı, Konu 11'de **TanStack Query `useInfiniteQuery`** ile birkaç satıra inecek.

---

## 🔁 React (Web) ile Karşılaştırma

### ✅ Ortak olanlar

- Listeyi diziden üretmek, her elemana **benzersiz ve sabit anahtar** vermek
- Satırı ayrı component'e çıkarmak; `memo` / `useCallback` ile gereksiz render'ı önlemek
- Arama / filtreleme: türetilmiş değer, `useMemo`, debounce
- Sonsuz kaydırma ve sayfalama mantığı (sayfa sayacı, `hasMore`, çift istek koruması)
- Boş / yükleniyor / hata durumlarını ayrı göstermek

### ⚖️ Farklı olanlar

| Konu                              | React (Web)                                                    | React Native                                                       |
| --------------------------------- | -------------------------------------------------------------- | ------------------------------------------------------------------ |
| **Liste render**                  | `items.map(...)`                                               | `<FlatList data renderItem>`                                       |
| **Anahtar**                       | `key` prop'u                                                   | `keyExtractor` (string döndürmeli)                                 |
| **Sanallaştırma**                 | Kütüphane (react-window, Virtuoso, TanStack Virtual)           | **Hazır** (FlatList / SectionList)                                 |
| **Header / footer / boş durum**   | Elle JSX                                                       | `ListHeaderComponent`, `ListFooterComponent`, `ListEmptyComponent` |
| **Ayırıcı**                       | CSS `border-bottom` / `:not(:last-child)`                      | `ItemSeparatorComponent`                                           |
| **Izgara**                        | CSS Grid                                                       | `numColumns` + `columnWrapperStyle`                                |
| **Sohbet listesi**                | `flex-direction: column-reverse`                               | `inverted`                                                         |
| **Sonsuz kaydırma**               | `IntersectionObserver`                                         | `onEndReached` + `onEndReachedThreshold`                           |
| **Aşağı çekip yenileme**          | Kütüphane                                                      | `refreshing` + `onRefresh` (hazır)                                 |
| **Görünür elemanları izleme**     | `IntersectionObserver`                                         | `onViewableItemsChanged`                                           |
| **Kaydırma kontrolü**             | `scrollIntoView`, `scrollTo`                                   | `scrollToIndex`, `scrollToOffset`, `scrollToEnd`                   |
| **Gruplu liste + yapışkan başlık**| İç içe `map` + `position: sticky`                              | `SectionList` + `stickySectionHeadersEnabled`                      |
| **İç içe kaydırma**               | Serbest                                                        | Aynı yönde **FlatList ScrollView içine konmaz**                    |
| **Kaydırınca klavye kapatma**     | Yok                                                            | `keyboardDismissMode`                                              |

### Aynı listenin iki hali

```tsx
// React (Web)
<div className="list">
  <h2>Ürünler</h2>
  {products.length === 0 ? (
    <p>Henüz ürün yok</p>
  ) : (
    products.map(p => <ProductRow key={p.id} product={p} />)
  )}
  <div ref={sentinelRef} /> {/* IntersectionObserver ile sonsuz kaydırma */}
</div>

// React Native
<FlatList
  data={products}
  keyExtractor={p => p.id}
  renderItem={({ item }) => <ProductRow product={item} />}
  ListHeaderComponent={<Text>Ürünler</Text>}
  ListEmptyComponent={<Text>Henüz ürün yok</Text>}
  onEndReached={loadMore}
/>
```

---

## Özet

- Uzun / dinamik listelerde **`FlatList`**; kısa ve sabit içerikte `ScrollView` + `map`.
- FlatList **sanallaştırma** yapar: yalnızca görünenleri render eder.
- Temel prop'lar: `data`, `keyExtractor` (string), `renderItem={({ item }) => ...}`.
- FlatList'in yüksekliği olmalı (`flex: 1` ebeveyn).
- Hazır parçalar: `ListHeaderComponent`, `ListFooterComponent`, `ListEmptyComponent`, `ItemSeparatorComponent`.
- `horizontal`, `numColumns`, `inverted` → yatay şerit, ızgara, sohbet.
- `refreshing` + `onRefresh` → pull-to-refresh; `onEndReached` → sonsuz kaydırma (**çift tetiklenme koruması şart**).
- Performans: `memo`'lu satır, sabit callback'ler, sabit yükseklikte `getItemLayout`, gerekirse `extraData`.
- **FlatList aynı yönde ScrollView içine konmaz** → `ListHeaderComponent` kullanılır.
- Gruplu listeler → **`SectionList`**; Türkçe sıralama için `localeCompare(b, "tr")`.
- Çok büyük listelerde **FlashList** / **Legend List** alternatifleri.

---

**Önceki konu:** [07 - State ve Hooks](./07-state-hooks.md) | **Sonraki konu:** [09 - Kullanıcı Etkileşimi ve Formlar](./09-formlar.md)
