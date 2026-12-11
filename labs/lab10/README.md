# LAB 10 — Döngüsel İşlem Ağı Analizi

## 1. Genel Bakış

| Öğe | Değer |
|---|---|
| Lab | 10 |
| Başlık | Döngüsel İşlem Ağı Analizi |
| Oturum | Gün 03 — Oturum 10 |
| Konu | Kosaraju Algoritmasıyla Strongly Connected Components ve Condensation Graph |
| Dil | Python 3.12 |
| Biçim | Jupyter Notebook, eğitmen eşliğinde |
| Notebook | `labs/lab10/lab10_circular_transaction_network_analysis.ipynb` |
| Hedef Uygulama Süresi | ~30 dakika, planlama üst sınırı 40 dakika; gerçek sınıfta henüz doğrulanmamış planlama hedefi |
| Veri | Tamamen sentetik |

Bu lab, küçük bir **sentetik banka hesapları directed network'ünün** yapısını analiz eder. Katılımcılar iterative depth-first search kullanan özel **Kosaraju** algoritmasıyla birbirlerine ulaşabilen hesap gruplarını (**strongly connected components**, SCC'ler) bulur, directed cycle içeren component'leri işaretler, her component'i tek vertex'e indirerek **condensation graph** oluşturur ve sonucu bağımsız referansa karşı doğrular.

Lab, LAB 01–LAB 09'dan **bağımsızdır**: notebook önceki notebook'lardan hiçbir şey içe aktarmaz. Dolandırıcılık tespit sistemi değil, küçük sentetik örnek üzerinde graph yapısı alıştırmasıdır.

## 2. İş Problemi

Bir banka, paranın hesaplar kümesi içinde nasıl hareket edebileceğini anlamak ister. Her vertex sentetik **hesaptır**. Her `X → Y` directed edge'i, **`X`'ten `Y`'ye en az bir transfer gözlemlendiğini** belirtir. Model toplulaştırılmış ilişki graph'ıdır; tekil işlem kayıtları tutmaz.

Analiz beş yapısal soruyu yanıtlar:

- Hangi hesap gruplarındaki tüm hesaplar yönlü transferlerle birbirlerine ulaşabilir (SCC'ler)?
- Hangi component'ler **directed cycle** içerir?
- Hangi tek hesaplı component'ler cyclic'tir (self-loop vardır), hangileri değildir?
- Her SCC'nin tek vertex olduğu **condensation graph** nedir?
- Component'ler birbirleriyle nasıl ilişkilidir?

**Mutual reachability yapısal graph özelliğidir.** SCC üyeliği, directed cycle veya self-loop bulunması; dolandırıcılık, kara para aklama veya şüpheli müşteri davranışı kanıtı **değildir**. Graph'ın şekline ilişkin olgulardır. Gerçek araştırma tutarlar, zaman damgaları, sıklık, müşteri bilgileri ve karar süreci gerektirir; bunların tümü **bu lab'ın dışındadır**.

Tüm hesaplar ve ilişkiler **sentetiktir**. İşlem tutarı, zaman damgası, müşteri kimliği, işlem sıklığı ve dolandırıcılık kararı yoktur.

**Toplulaştırma.** Bir hesap diğerine birden fazla transfer yaptıysa, bu modele girmeden önce tek edge altında toplulaştırılmalıdır. Lab'ın simple directed graph'ında sıralı hesap çifti başına en fazla bir edge vardır.

### Strong ve weak connectivity

**Weakly** connected grup, edge yönleri yok sayıldığında bağlantılıdır. **Strongly** connected grup, her iki yöndeki directed path'lerle bağlantılıdır. Baseline'da `J` dışındaki on hesap bir weakly connected grup oluşturur; ancak para `A`'dan `F`'ye akıp geri dönemediği için beş strongly connected component'e ayrılır.

### Component tek bir cycle olmak zorunda değildir

Strongly connected component, birbirlerine ulaşabilen hesaplar grubudur. Tüm hesaplarının aynı simple cycle üzerinde olduğu anlamına **gelmez**. `{A, B, C}` component'inde `A → C → A` cycle'ı `B`'yi atlarken `A → B → C → A` cycle'ı üçünü de ziyaret eder.

### Varsayımlar

- Her edge gözlemlenen ilişkinin varlığını kaydeder; edge yönü ilişkinin yönüdür.
- Graph analiz çalıştırması sırasında sabittir.
- Zıt edge'ler (`X → Y` ve `Y → X`) bağımsız, geçerli edge'lerdir.
- İzole hesaplar ve outgoing edge'i olmayan hesaplar graph'a dahildir.

Bu, production risk puanlama sistemi değil, **graph analizi alıştırmasıdır**.

## 3. Öğrenme Hedefleri

Bu lab sonrasında katılımcılar:

- Toplulaştırılmış transferleri simple directed graph olarak modelleyebilir; sink ve izole hesaplar dahil her hesabın neden korunması gerektiğini açıklayabilir.
- Reachability, mutual reachability, strong connectivity ve maximal strongly connected component tanımlayabilir.
- Her vertex'in neden tam bir SCC'ye ait olduğunu ve self-loop'u olmayan vertex'in neden yine SCC olduğunu açıklayabilir.
- **DFS discovery order** ile **DFS finishing order** ayrımını yapabilir; açık stack frame kullanan iterative DFS ile finishing order hesaplayabilir.
- Transpose graph oluşturabilir; component'leri toplamak için ikinci geçişi azalan finishing order ile çalıştırabilir.
- Canonical component sırası ve canonical component kimlikleriyle sonucu deterministic yapabilir.
- Singleton component'ler ve self-loop'lar dahil component'i cyclic veya non-cyclic olarak sınıflandırabilir.
- Condensation graph oluşturabilir; neden directed acyclic graph olduğunu açıklayabilir.
- Sonucu bağımsız referans ve bağımsız reachability kontrolüyle doğrulayabilir.
- Doğrusal çekirdek algoritmayı deterministic çıktı için gereken sıralamadan ayırarak her aşamanın zaman ve alan karmaşıklığını belirtebilir.

## 4. Ön Koşullar

- Python temelleri: fonksiyonlar, listeler, sözlükler, kümeler, tuple'lar ve sıralama.
- LAB 02'den directed graph terimleri ve depth-first traversal.
- LAB 04'ten DAG terimleri (DAG, directed cycle içermeyen directed graph'tır).
- Ortam: `pyproject.toml` içinde zaten tanımlı Python 3.12, JupyterLab, Matplotlib ve NetworkX.
- Bağımlılık değişikliği gerekmez.

NetworkX **yalnızca** bağımsız doğrulama için kullanılır. Özel algoritma graph kütüphanesi kullanmaz; notebook önceki hiçbir notebook'u içe aktarmaz.

## 5. Sentetik Veri Kümesi Sözleşmesi

### Hesap tanımlayıcıları

Onaylı on bir hesap tanımlayıcısı bu sıradadır:

```text
["A", "B", "C", "D", "E", "F", "G", "H", "I", "J", "K"]
```

Hesaplar başka öznitelik taşımaz: ad, bakiye, tutar veya ağırlık yoktur.

### Directed edges

Onaylı on yedi directed edge aşağıda listelenmiştir. Component sütunları bu bölümdeki ground truth'un canonical component kimliklerini kullanır.

| # | Edge | Kaynak component | Hedef component | Tür |
|---:|---|---:|---:|---|
| 1 | `A → B` | 0 | 0 | dahili |
| 2 | `A → C` | 0 | 0 | dahili |
| 3 | `B → C` | 0 | 0 | dahili |
| 4 | `B → E` | 0 | 1 | component'ler arası |
| 5 | `C → A` | 0 | 0 | dahili |
| 6 | `C → D` | 0 | 1 | component'ler arası |
| 7 | `C → F` | 0 | 2 | component'ler arası |
| 8 | `D → E` | 1 | 1 | dahili |
| 9 | `E → D` | 1 | 1 | dahili |
| 10 | `E → F` | 1 | 2 | component'ler arası |
| 11 | `F → G` | 2 | 3 | component'ler arası |
| 12 | `G → H` | 3 | 3 | dahili |
| 13 | `H → I` | 3 | 3 | dahili |
| 14 | `H → K` | 3 | 5 | component'ler arası |
| 15 | `I → G` | 3 | 3 | dahili |
| 16 | `I → K` | 3 | 5 | component'ler arası |
| 17 | `K → K` | 5 | 5 | dahili (self-loop) |

Ham veri gösterimleri:

- `vertex_ids: list[str]`
- `edges: list[tuple[str, str]]`; `(source, destination)` edge'i yönlüdür.

Tüm kayıtlar sentetiktir. Veri kümesi LAB 10 notebook'u içinde tanımlanır; harici dosya kullanılmaz.

### Beklenen yapı

| Özellik | Değer |
|---|---|
| Vertices | 11 |
| Directed edges | 17 |
| Self-loops | 1 (`K → K`) |
| İzole vertex (hiç edge yok) | `J` |
| Zıt edge çiftleri | 2 (`A` ve `C`, `D` ve `E`) |
| Dahili component edge'leri (self-loop dahil) | 10 |
| Component'ler arası orijinal edge'ler | 7 |
| Benzersiz condensation edge'leri | 5 |

### Girdi doğrulama sözleşmesi

| Girdi | Kural |
|---|---|
| Vertex kapsayıcısı | `list` olmalıdır; boş liste geçerlidir |
| Vertex tanımlayıcıları | Benzersiz, boş olmayan string'ler; büyük/küçük harfe duyarlı; asla sessizce normalize edilmez |
| Edge kapsayıcısı | `list` olmalıdır; boş liste geçerlidir |
| Her edge | Tam iki elemanlı `tuple` |
| Edge uçları | Bilinen vertex tanımlayıcıları olan string'ler |
| Yinelenen directed edges | Reddedilir |
| Zıt directed edges | Geçerli |
| Self-loops | Geçerli |
| İzole vertices | Geçerli ve korunur |
| Connectivity | Gerekmez |

Geçersiz girdiler `ValueError` üretir; orijinal girdiler değişmeden kalır. Tanımlayıcı türleri, hashing veya üyelik işlemlerinden önce kontrol edilir.

### Bağımsız ground truth (baseline veri kümesi)

Aşağıdaki değerler, geçici bir script'te **aynı sonucu veren üç ayrı hesaplamayla** türetilmiştir: NetworkX (`strongly_connected_components` ve `condensation`), 121 sıralı vertex çiftinin tümünün mutual reachability'sini kontrol eden her vertex'ten breadth-first reachability araması ve açık stack frame kullanan iterative aramayla çapraz kontrol edilmiş recursive depth-first search.

**Canonical component'ler.** Üyeler sıralanır; component'ler üye tuple'larına göre lexicographic sıralanır. Component kimliği bu sıradaki konumudur.

| Component ID | Üyeler | Boyut | Cyclic |
|---:|---|---:|---|
| 0 | `A, B, C` | 3 | evet |
| 1 | `D, E` | 2 | evet |
| 2 | `F` | 1 | hayır |
| 3 | `G, H, I` | 3 | evet |
| 4 | `J` | 1 | hayır |
| 5 | `K` | 1 | evet (self-loop) |

- Canonical partition: `[("A", "B", "C"), ("D", "E"), ("F",), ("G", "H", "I"), ("J",), ("K",)]`.
- Vertex-component eşlemesi: `A, B, C → 0`, `D, E → 1`, `F → 2`, `G, H, I → 3`, `J → 4`, `K → 5`.
- Component boyutları: `[3, 2, 1, 3, 1, 1]`.
- Cyclic component kimlikleri: `[0, 1, 3, 5]`. Non-cyclic component kimlikleri: `[2, 4]`.
- Cyclic vertex sayısı: 9. Cyclic vertex'ler: `["A", "B", "C", "D", "E", "G", "H", "I", "K"]`.
- `F`, self-loop'u olmadığı için non-cyclic singleton'dır. `K`, self-loop'u olduğu için cyclic singleton'dır. `J`, izole non-cyclic singleton'dır.

Onaylı politika altında **deterministic traversal sıraları** (vertex'ler artan, komşular artan).

| Öğe | Değer |
|---|---|
| İlk geçiş kökleri | Önce `A`, sonra `J` |
| İlk geçiş discovery order (finishing order değil) | `A, B, C, D, E, F, G, H, I, K, J` |
| **İlk geçiş finishing order** | `["K", "I", "H", "G", "F", "E", "D", "C", "B", "A", "J"]` |
| İkinci geçiş vertex sırası (azalan finishing time) | `J, A, B, C, D, E, F, G, H, I, K` |
| **İkinci geçiş kök sırası** | `["J", "A", "D", "F", "G", "K"]` |
| Ham ikinci geçiş component keşif sırası | `{J}, {A, B, C}, {D, E}, {F}, {G, H, I}, {K}` |

Ham keşif sırası canonical sıra **değildir**: `J` ilk bulunur ancak canonical kimliği 4'tür. Sonucu girdi sırasından bağımsız yapan canonical sıradır. NetworkX'in bu traversal sıralarını yeniden üretmesi **beklenmez**; yalnızca partition'ı üretmesi beklenir.

**Condensation graph.** Component başına tek vertex ve farklı component çifti başına tek edge.

| Condensation edge | Bunu üreten orijinal edges |
|---|---|
| `0 → 1` | `B → E`, `C → D` |
| `0 → 2` | `C → F` |
| `1 → 2` | `E → F` |
| `2 → 3` | `F → G` |
| `3 → 5` | `H → K`, `I → K` |

- Canonical edges: `[(0, 1), (0, 2), (1, 2), (2, 3), (3, 5)]`.
- Altı component vertex'i, beş benzersiz directed edge; self-loop ve yinelenen edge yok.
- Component 4 (`J`) izoledir. Condensation graph acyclic'tir.
- Component'ler arası 7 orijinal edge, iki component çifti iki kez bağlandığı için yalnızca 5 benzersiz condensation edge üretir.
- Her baseline condensation edge'i düşük component kimliğinden yükseğe gider. Bu, veri kümesinin ve lexicographic kimlik politikasının özelliğidir. Genel garanti **değildir**; canonical kimlikler topological order **değildir**.

Notebook tam partition'ı, eşlemeyi ve condensation graph'ı doğrular. Orijinal girdiler ve saklanan adjacency ile transpose gösterimleri her işlemde değişmeden kalmalıdır.

## 6. Graph Modelleme Sözleşmesi

**Simple directed graph**: sıralı hesap çifti başına en fazla bir edge, self-loop'lara izin verilir, ağırlık yoktur. Graph'ın connected olması gerekmez.

| Gösterim | Tür | Amaç |
|---|---|---|
| Vertex tanımlayıcıları | `list[str]` | Değiştirilmeden tutulan ham girdi |
| Edges | `list[tuple[str, str]]` | Değiştirilmeden tutulan ham girdi |
| Adjacency | `dict[str, list[str]]` | Her vertex'in outgoing komşuları |
| Transpose | `dict[str, list[str]]` | Ters graph'ın outgoing listeleri olarak her vertex'in incoming komşuları |

**Canonical biçim.** Özel gösterimler deterministic'tir:

- Vertex tanımlayıcıları sıralanır.
- Her outgoing komşu listesi sıralanır.
- Directed edge'ler `(source, destination)` çiftleri olarak sıralanır.
- Boş komşu listeli sink ve izole vertex'ler dahil **her vertex**, adjacency anahtarı olarak korunur.

Gereksinimler:

- Boş graph'ı, self-loop'lu ve self-loop'suz tek vertex'i, izole vertex'leri ve connected olmayan graph'ı destekleyin.
- Girdileri değiştirmeyin; oluşturulduktan sonra saklanan adjacency veya transpose'u değiştirmeyin.
- Özel graph gösterimini NetworkX olmadan oluşturun. NetworkX yalnızca bağımsız doğrulamada kullanılır.
- Doğrulamayı kısa tutun. Önceki lab'ların doğrulama altyapısı yeniden oluşturulmaz.

## 7. Algoritma Seçimi

### Tanımlar

`G = (V, E)` bir directed graph olsun.

- Bir vertex'ten kendisine **sıfır uzunluklu yol** her zaman vardır; dolayısıyla her vertex kendisine **ulaşır**.
- `u`'dan `v`'ye directed path varsa `u`, `v`'ye **ulaşır**.
- `u`, `v`'ye ve `v`, `u`'ya ulaşıyorsa `u` ve `v` **mutually reachable**'dır.
- Mutual reachability bir **eşdeğerlik ilişkisidir**: reflexive'dir (sıfır uzunluklu yol), symmetric'tir (tanım gereği) ve transitive'dir (iki yolu birleştirin). Eşdeğerlik sınıfları `V`'yi partition'lara ayırır.
- **Strongly connected component**, mutually reachable vertex'lerin **maximal** kümesidir; yani bir eşdeğerlik sınıfıdır. Maximal, mutual reachability kaybedilmeden başka vertex eklenemeyeceği anlamına gelir.
- Dolayısıyla **her vertex tam bir SCC'ye aittir**; self-loop'u olmayan vertex de boyutu bir olan SCC'dir.

**Cycle sınıflandırması.** **Birden fazla vertex** içeren component cyclic'tir: farklı iki mutually reachable vertex, kapalı directed walk üzerinde yer alır. **Singleton** component yalnızca vertex'inde **self-loop** varsa cyclic'tir. SCC her zaman boş olmayan directed cycle içermez: singleton `F` içermez. Lab, component'in simple cycle'larını enumerate etmez.

### Neden Kosaraju?

Tek vertex'ten başlayan traversal, vertex'in ulaşabildiği her şeyi bulur; ancak bu küme birden fazla component içerebilir. Kosaraju algoritması bunları ayırmak için iki depth-first geçiş kullanır ve graph boyutunda doğrusal zamanda çalışır.

### Kosaraju sözleşmesi

**Geçiş 1: orijinal graph üzerinde finishing order.**

- Canonical vertex'leri traversal kökleri olarak **artan sırada** alın; hâlâ ziyaret edilmemiş her vertex'te yeni traversal başlatın. Bu, bağlantısız kısımları ve izole vertex'leri kapsar.
- Outgoing komşuları **artan sırada** ziyaret edin.
- Recursion yerine açık stack frame'lerle (vertex ve komşu listesindeki konumu) **iterative** DFS kullanın.
- Vertex, finishing order'a **yalnızca tüm outgoing komşuları işlendikten sonra** eklenir. Gerçek **finishing order** budur. Vertex'i ilk ulaşıldığında kaydeden discovery order değildir.

**Transpose.**

- Her directed edge'i ters çevirin; **tüm vertex'leri** ve **self-loop'ları** koruyun.
- Komşu listelerini artan sırada tutun.

**Geçiş 2: transpose üzerinde component'ler.**

- Vertex'leri kök olarak **azalan finishing order** ile alın.
- Zaten atanmış vertex'i atlayın. Yeni kök bir component başlatır; **transpose** üzerindeki DFS, atanmamış vertex'ler arasında ulaşabildiği her şeyi toplar.

**Neden çalışır?** İlk geçişte en son tamamlanan vertex, condensation graph'ın **source** component'inde, yani başka component'ten incoming edge'i olmayan component'te bulunur. Transpose'da component'ler arası edge'ler ters yöne baktığından, bu vertex'ten DFS kendi component'inden çıkamaz ve tam olarak onu toplar. Bunu kaldırmak, sonraki kök için aynı durumu bırakır.

**Canonical çıktı.**

- Her component içindeki tanımlayıcıları sıralayın; component'leri üye tuple'larına göre lexicographic sıralayın.
- Bu sırada `0`'dan başlayan ardışık tamsayı component kimlikleri atayın.
- Deterministic vertex-component eşlemesi üretin.
- Ham ikinci geçiş keşif sırası canonical sıradan farklıdır. Canonical politika, nihai sonucu **girdi vertex ve edge sırasından bağımsız** yapar.

**Uygulanmayan:** Tarjan algoritması. Yalnızca SCC'leri tek DFS geçişinde, yine doğrusal zamanda bulan kavramsal alternatif olarak anılır.

### Condensation graph sözleşmesi

**Condensation graph**, SCC başına bir vertex içerir.

- Her orijinal directed edge için kaynak ve hedefinin component kimliğini bulun.
- İki uç aynı component'e aitse edge'i **yok sayın**.
- Aynı component çiftini bağlayan edge'leri **tekilleştirin**.
- Component 4 gibi izole component'ler dahil **tüm component vertex'lerini koruyun**.
- Edge'leri sıralı `(source component, destination component)` çiftleri olarak döndürün.

**DAG'dır.** Condensation graph'ın farklı `C1, ...,
Ck` component'lerinden geçen directed cycle içerdiğini varsayın. Her `Ci`'nin her vertex'i, cycle boyunca her iki yönde diğer her `Cj`'nin her vertex'ine ulaşabilirdi. Hepsi mutually reachable olur, **tek** büyük SCC'ye ait olurdu. Bu, component'lerin maximal olmasına aykırıdır. Dolayısıyla condensation graph acyclic'tir. Lab topological sort uygulamaz.

### Bağımsız referans doğrulama stratejisi

Doğrulama, NetworkX'i black-box oracle olarak kullanır.

- Referans graph'ı özel adjacency veya component'lerden değil, **doğrudan ham vertex tanımlayıcıları ve edge'lerden** oluşturun. İzole vertex'lerin mevcut olması için önce tüm vertex'leri ekleyin.
- `networkx.strongly_connected_components`, `networkx.condensation` ve `networkx.is_directed_acyclic_graph` kullanın.
- Karşılaştırmadan önce referans component'lerini sıralı üye tuple'larına **normalize edin**. NetworkX component kimliklerini özel kimliklerle **karşılaştırmayın**. Referans condensation vertex'lerini gerçek üye kümeleri üzerinden eşleyin.
- Tam partition, üyelik, boyutlar, cyclic sınıflandırma, condensation vertex ve edge'leri, acyclicity ve korunan izole vertex'i karşılaştırın.
- Küçük bağımsız **reachability kontrolü** ekleyin: referans traversal yardımcılarıyla her vertex'ten traversal çalıştırın; her sıralı vertex çifti için mutual reachability'nin SCC üyeliğiyle uyumlu olduğunu doğrulayın. Baseline'da bu, 11 traversal ve 121 sıralı çifttir.
- Acyclicity'yi **iki kez ve ayrı ayrı** kontrol edin: bir kez referans condensation üzerinde; bir kez de özel condensation çıktısının edge'leri tekrarlar ve self-loop'lar açısından kontrol edildikten sonra oluşturulan ayrı `DiGraph` üzerinde. Özel graph, yalnızca referans geçtiği için geçmiş sayılmamalıdır.
- Notebook'ta ikinci SCC algoritması uygulamayın; özel Kosaraju uygulamasında NetworkX kullanmayın.

NetworkX'in deterministic traversal sıralarını yeniden üretmesi beklenmez. Özel sıralar Bölüm 5'in beklenen sabitlerine karşı doğrulanır.

### Edge case stratejisi

Kısa, yeniden kullanılabilir fixture'lar şunları kapsar:

- Boş graph, self-loop'suz tek vertex, self-loop'lu tek vertex ve birkaç izole vertex.
- Directed acyclic zincir, tek directed cycle ve birkaç bağlantısız cyclic component.
- Tek yönlü edge ile birleştirilmiş iki SCC ve zıt directed edge'ler.
- Condensation'ın tekilleştirmesi gereken, aynı iki component arasındaki birden fazla edge.
- Aynı sonucu vermesi gereken, vertex ve edge sırası değiştirilmiş baseline.
- Condensation edge'i `1 → 0` ile canonical component kimliklerinin topological order olmadığını gösteren, daha küçük tanımlayıcıya giden tek edge (`B → A`).
- Geçersiz vertex tanımlayıcıları, yinelenen vertex tanımlayıcıları, bilinmeyen edge uçları, yinelenen directed edge'ler, geçersiz edge kapsayıcıları ve kayıtları.
- Girdi mutation koruması ve saklanan adjacency ile transpose'un mutation koruması.

Temsilî fixture verileri yeniden kullanılır. Notebook 10 geçerli fixture (adjacency ve Kosaraju bölümlerindeki dokuz fixture ile reverse-ID fixture'ı) ve 14 geçersiz girdi çalıştırır. Bağımsız doğrulamanın gerçek sayıları Bölüm 11'de listelenir. Önceki lab'ların doğrulama paketleri yeniden oluşturulmaz.

### Karmaşıklık sözleşmesi

Gösterim: `V` vertex sayısı, `E` directed edge sayısıdır. Sınırlar beklenen sabit zamanlı hashing ve indeksleme, sabit zamanlı tanımlayıcı karşılaştırması varsayar.

| Bileşen | Zaman | Alan |
|---|---|---|
| Girdi doğrulama ve sıralanmamış adjacency oluşturma | Beklenen O(V + E) | O(V + E) |
| Canonical hazırlık: vertex'leri sıralama | O(V log V) | O(V) |
| Canonical hazırlık: komşu listelerini sırayla dolduran edge sıralaması | O(E log E); V ≥ 2 olan simple graph için O(E log V) | O(E) |
| Geçiş 1 (DFS finishing order) | O(V + E) | Visited set ve stack için O(V) |
| Transpose oluşturma | Artan vertex sırasında ziyaret edilen canonical adjacency'den O(V + E); listelere ek sıralama gerekmez | O(V + E) |
| Geçiş 2 (transpose üzerinde DFS) | O(V + E) | O(V) |
| **Hazırlanmış adjacency ve transpose ile çekirdek Kosaraju** | **O(V + E)** | **O(V) yardımcı alan, graph'lar için O(V + E)** |
| Component canonicalization | O(V log V) | O(V) |
| Vertex-component eşlemesi | Beklenen O(V) | O(V) |
| Cyclic sınıflandırma | O(C + E): singleton, **liste** üyelik testiyle kontrol edilir; maliyet O(d) | O(C) |
| Condensation oluşturma (sıralamadan önce) | Tüm V adjacency anahtarını ve E kaydını dolaştığı, C ≤ V olduğu için beklenen O(C + V + E) = O(V + E) | Geçici kümeler için O(C + E_c) |
| Condensation komşu sıralaması | O(Σ d_c log d_c); C ≥ 2 için en fazla O(E_c log C) | in place |
| Döndürülen condensation graph | — | C ≤ V ve E_c ≤ E ile O(C + E_c) |
| Bağımsız referans oluşturma ve normalizasyon | `DiGraph` oluşturmak için O(V + E), üye ve component'leri sıralamak için O(V log V) | O(V + E) |
| Reachability doğrulaması | Her biri breadth-first search olan V referans sorgusu: en kötü durumda O(V · (V + E)), ayrıca O(V²) sıralı çift karşılaştırması | Tek senaryonun tutulan erişilebilir kümeleri için en kötü durumda O(V²) |
| Mutation koruma snapshot'ları | `deepcopy` başına O(V + E) zaman | Snapshot başına O(V + E) |
| Canlı tutulan referans sonuçları | — | Tutulan senaryolar boyunca O(V_i² + E_i) toplamı: notlara bakın |
| `descendants` dışındaki NetworkX işlemleri | Black box: dahili maliyetleri özel algoritmanın sınırlarına dahil değildir | — |

Notlar:

- **Doğrusal sınır, hazırlanmış gösterimlerle çekirdek algoritmaya aittir.** Deterministic sıralamalı uçtan uca sonuç sıralama ekler: `O(V log V + E log V)`. Doğrusal uçtan uca çalıştırma **iddia edilmez**.
- Komşu listelerinin sıralanması, out-degree `d` için `O(Σ d log d)` maliyetlidir; en fazla `O(E log V)` olur. `E` edge'i sıralamak `O(E log E)` maliyetlidir; `E ≤ V²` olduğundan bu `O(E log V)`'dir.
- Component'ler ayrıktır; dolayısıyla iki sıralı üye tuple'ı ilk elemanlarında farklılaşır. Component sıralaması bu nedenle karşılaştırma başına `O(1)`, `k ≤ V` component için `O(k log k)` gerektirir.
- DFS stack'i en fazla `V` frame tutar. Her frame bir vertex'e ve komşu listesindeki konuma başvurur.
- Gösterim: `C` component sayısı, `E_c` benzersiz condensation edge sayısı, `d_c` ise condensation vertex'inin out-degree'sidir. Tekrarlanan component çiftleri birleştiğinden `C ≤ V` ve `E_c ≤ E`.
- Condensation maliyetinin `V` terimi, edge'i olmayan anahtarlar dahil her adjacency anahtarını dolaşmaktan gelir. Döndürülen condensation graph yalnızca O(C + E_c) alan gerektirir.
- `nx.descendants` breadth-first search'tür (NetworkX kaynağı incelenmiştir); dolayısıyla V reachability sorgusunun her biri O(V + E) maliyetlidir ve döndürdüğü küme en fazla V vertex tutar.
- **Canlı tutulan referans saklama alanı.** Notebook baseline'ın ve her fixture'ın referans sonucunu tutar: `ref`, kopya değil baseline sonucu olduğundan 11 nesne. Her biri vertex başına bir erişilebilir küme ve condensation `DiGraph` tutar. Canlı tutulan alan tek senaryonun peak'i değil, senaryoların **toplamıdır**. Gerçek veride erişilebilir kümeler baseline için 63, on fixture için 107 kayıt tutar (toplam 170; 316 sıralı çiftin altında). `run_fixture` içinde alınan snapshot'lar geçicidir; baseline `original_*` snapshot'ları ve fixture koleksiyonunun kopyası canlı tutulur.
- Boş graph'ta vertex ve edge yoktur. Sabit işle ayrı durum olarak ele alınır.
- Oracle, canonical çıktı sıralaması, fixture'lar ve şekil doğrusal çekirdek iddiasına dahil değildir. Ampirik performans benchmark'ı yapılmaz.

## 8. Notebook Yapısı

| Bölüm | Konu |
|---|---|
| 00 | Öğrenme Hedefleri ve İş Problemi |
| 01 | Sentetik İşlem Ağı Veri Kümesi |
| 02 | Directed Graph ve Strong Connectivity Modelleme |
| 03 | Kosaraju Strongly Connected Components |
| 04 | Condensation Graph Oluşturma |
| 05 | Döngüsel İşlem Yorumu ve Görselleştirme |
| 06 | Bağımsız Doğruluk Doğrulaması |
| 07 | Karmaşıklık ve Mühendislik Ödünleşimleri |
| 08 | Mühendislik Kararı |

Notebook yolu: `labs/lab10/lab10_circular_transaction_network_analysis.ipynb`.

Hedef boyut: toplam 30 hücre, yaklaşık 15 Markdown ve 15 kod; **maksimum 35 hücre**.
Notebook yalnızca Markdown içeren üç kısa öğrenci alıştırması ve **iki eşgüdümlü panelli tek statik şekil** içerir: component'e göre renklendirilmiş orijinal graph ve condensation graph. İki panel tek görselleştirme sayılır. Şekil yalnızca Matplotlib ve sabit konumlarla çizilmiş şematik yerleşimdir. Notebook tamamlanmış sınıf materyali olarak okunmalı; geliştirme aşaması ifadeleri **içermemelidir**.

**Kod bütçesi (ölçümler değil, ilk planlama hedefleri).** Gerçek bütçe geçmişi ve son satır sayısı aşağıdaki "Son notebook ve kod bütçesi" kısmında belgelenir. Satırlar fiziksel kaynak satırlarıdır; yorumlar ve boş satırlar sayılır. Çekirdek algoritma ve oracle, destekleyici doğrulama kodundan ayrı bütçelenir.

| Aşama | Çekirdek / oracle | Destek ve doğrulama | Toplam |
|---|---:|---:|---:|
| 02 | 50 | 140 | 190 |
| 03 | 55 | 70 | 125 |
| 04 | 50 | 85 | 135 |
| 05 | 30 | 90 | 120 |
| 06 | 0 | 35 | 35 |
| **Planlanan toplam** | 185 | 420 | **605** |

- İlk kod hedefi 550–650 satırdır. Planlanan toplam 605 satırdır.
- Genel planlama üst sınırı 750 satırdır; dolayısıyla **145 satır yedek kapasite ayrılmıştır**. Yedek kapasite otomatik kullanılmaz.
- 60 satırdan kısa kod hücrelerini tercih edin; 80 satırı aşan her kod hücresini raporlayın.
- Çekirdek algoritmayı kısa tutun. Fixture ve doğrulama altyapısı hazırlanmış sınıf gösterimidir.
- Okunabilirlik satır sınırından önce gelir. Sıkıştırılmış biçimlendirme bütçeye ulaşmanın kabul edilebilir yolu değildir.
- **Bütçe kontrolü.** Aşama notebook'u değiştirmeden önce aday kodu depo dışında hazırlanır ve fiziksel satırları sayılır. Aşama bütçesi aşılırsa depo değiştirilmeden durulur ve onay istenir.

**Rehberli kodlama odağı.** Sınıf süresi üç fikre ayrılır: DFS **finishing order**, **transpose oluşturma** ve **ikinci geçişte component keşfi**. Doğrulama, fixture'lar, referans kontrolü ve şekil hazırlanmış gösterimlerdir.

### Son notebook ve kod bütçesi

Tamamlanmış notebook **30 hücre** içerir: maksimum 35 sınırı içinde 15 Markdown ve 15 kod hücresi. Yalnızca Markdown içeren üç öğrenci alıştırması (Bölüm 03, 04 ve 05; hücre 9, 15 ve 18) ve iki eşgüdümlü panelli tek statik şekil (Bölüm 05, hücre 19) içerir.

**İlk 550–650 satırlık kod hedefine ulaşılamadı.** Notebook, yorumlar ve boş satırlar dahil **661 fiziksel kod satırı** içerir. Bu, ilk 605 öngörüsünden 56 ve ilk hedefin üst sınırından 11 satır fazladır. Aşama 03, 04 ve 05'in her biri notebook'u değiştirmeden durdu, gereken istisnayı raporladı ve yalnızca onaydan sonra devam etti. Onaylı istisnalar ilk hedefi karşılamaz. 750 satırlık planlama üst sınırında kalan gerçek bütçeyi belgeler.

| Aşama | Açıklama | İlk plan | Onaylı sınır | Gerçekleşen | Çekirdek / oracle | Destek |
|---|---|---:|---:|---:|---:|---:|
| 02 | Veri kümesi, doğrulama, canonical graph | 190 | 190 | 190 | 38 | 152 |
| 03 | Kosaraju strongly connected components | 125 | 145 | 145 | 75 | 70 |
| 04 | Cyclic sınıflandırma, condensation, şekil | 135 | 150 | 150 | 24 | 126 |
| 05 | Bağımsız doğrulama | 120 | 141 | 141 | 37 | 104 |
| 06 | Son kontrol noktası | 35 | 35 | 35 | 0 | 35 |
| **Toplam** | | **605** | | **661** | **174** | **487** |

- Üç onaylı istisna: Aşama 03 (+20 satır, 125'ten 145'e), Aşama 04 (+15, 135'ten 150'ye) ve Aşama 05 (+21, 120'den 141'e). Birlikte ilk öngörünün üzerindeki 56 satırı oluştururlar.
- İlk hedef 550–650, ilk öngörü 605, genel planlama üst sınırı 750 satırdı; bu **145 satır** yedek kapasite bırakmıştı. Gerçek toplam bunun 56'sını kullanır; **89 satır** ayrılmamış kalır. Yedek kapasite hiçbir zaman otomatik kullanılmadı.
- Notebook sırasıyla kod hücresi başına gerçek fiziksel satır sayıları: 18, 29, 19, 65, 59, 26, 49, 70, 24, 79, 47, 37, 70, 34 ve 35.
- Hiçbir kod hücresi 80 satırı aşmaz. Dört hücre tercih edilen 60'ı aşar: hücre 7 (65, ground truth sabitleri), hücre 13 (70, baseline sonuçları ve ikinci geçiş fixture döngüsü), hücre 17 (79, condensation baseline sonuçları ve fixture'ları), hücre 23 (70, bağımsız doğrulama). Dördü de hazırlanmış gösterimdir veya birkaç kontrol içerir; hiçbiri canlı kodlama bileşeni değildir.

### Notebook'u çalıştırma

Proje ortamı kurulmuşken (`uv sync`) notebook'u depo kökünden çalıştırın:

```text
uv run jupyter lab labs/lab10/lab10_circular_transaction_network_analysis.ipynb
```

Depoyu değiştirmeden temiz kernel'den çalıştırmak için lock dosyasının güncel olduğunu kontrol edin; çalıştırılmış kopyayı depo dışına yazın:

```text
uv lock --check
uv run --locked --no-sync jupyter nbconvert --to notebook --execute labs/lab10/lab10_circular_transaction_network_analysis.ipynb --output lab10_final_verified.ipynb --output-dir <a temporary directory outside the repository>
```

Hücreleri yukarıdan aşağıya çalıştırın ("Restart & Run All"); sonraki hücreler önceki değişkenleri yeniden kullanır. Son kontrol noktası hücresi saklanan sonuçları yeniden kontrol eder ve tam çalıştırmayı tamamlar; ancak yerini almaz. Commit edilmiş notebook'un çıktıları temiz tutulur.

## 9. Kapsam Kısıtları

- Eğitmen eşliğinde ~30 dakikalık uygulama; planlama üst sınırı 40 dakika (yalnızca hedef süreler; doğrulanmadı).
- Katılımcıların tüm kodu sıfırdan yazması beklenmez.
- Küçük statik sentetik veri kümesi (11 hesap, 17 edge) ve edge case'ler için küçük fixture'lar.
- Yalnızca Markdown içeren üç kısa öğrenci alıştırması ve iki eşgüdümlü panelli tek statik şekil.
- Temel assertion tabanlı doğruluk doğrulaması ve kısa karmaşıklık analizi.
- Temiz kernel'den bağımsız çalıştırma; önceki LAB'lara bağımlılık yok.
- Yeni bağımlılık, mimari, design pattern veya sınıf hiyerarşisi yok.
- Yalnızca toplulaştırılmış ilişkiler: tutar, zaman damgası veya müşteri verisi yok.

### Öğretim tasarımı incelemesi

30 ve 40 dakikalık süreler planlama hedefidir. **Sınıf süresi ölçülmemiştir.**

- **En büyük kod hücreleri:** hücre 17 (79 satır), hücre 13 (70), hücre 23 (70), hücre 7 (65). Hiçbiri 80'i aşmaz. Hazırlanmış materyaldir veya birkaç kontrol içerir.
- **Canlı veya rehberli kodlama.** Açık stack frame'lerle iterative DFS, discovery ve finishing order (hücre 10), transpose oluşturma ve ikinci geçiş component keşfi (hücre 12), condensation edge'lerinin temel eşleme ve tekilleştirilmesi (hücre 16).
- **Hazırlanmış gösterimler.** Girdi doğrulama (hücre 4), ground truth sabitleri (hücre 7), fixture'lar ve savunmacı assertion'lar (hücre 8, 13, 17), canonicalization desteği, şekil (hücre 19), NetworkX referansı ve mutual-reachability doğrulaması (hücre 22–24), son kontrol noktası (hücre 29).
- **Sınıf darboğazları.** **Finishing-order semantiği** en çok yeni fikri taşır: vertex komşularından sonra tamamlanır; bu, keşif sırası değildir. **Transpose üzerinde azalan finishing order ile ikinci geçiş**, ikinci zor adımdır; çünkü her aramanın tek component içinde kalmasının nedeni gözlem değil kanıttır. Açık stack frame'ler, recursion'a alışkın katılımcılar için ek yük getirir.
- **Algoritma neden doğrulamadan ayrılır?** Öğrenme hedefi finishing order, transpose ve ikinci geçiştir. Doğrulama altyapısı sonuca güven oluşturur; ancak onu yazmak algoritmanın ihtiyaç duyduğu zamanı tüketir. Notebook algoritma hücrelerini kısa tutar ve altyapıyı hazırlanmış materyal olarak sunar.

## 10. Kapsam Dışı

- Gerçek banka hesapları veya işlemleri
- Gerçek müşteri kimlikleri
- Dolandırıcılık tespit modelleri
- Kara para aklama sınıflandırması
- İşlem tutarı veya zaman damgası analizi
- Cycle enumeration
- Tarjan uygulaması
- Johnson cycle enumeration
- Shortest-path optimizasyonu
- Başka topological sorting uygulaması
- Dinamik veya streaming SCC güncellemeleri
- Distributed graph processing
- Graph database'ler
- Production risk puanlama
- Performans benchmarking
- Ek bağımlılıklar

## 11. Kabul Kriterleri

Sonlu yapısal değerler tam eşitlikle karşılaştırılır. Kriterler tamamlanmış notebook'a göre değerlendirildi. Sonuçlar tablodan sonra listelenir.

| # | Kriter | Doğrulama yöntemi |
|---|---|---|
| AC-1 | Geçersiz graph girdileri `ValueError` üretir | Liste olmayan vertex/edge kapsayıcısı, boş/yinelenen/string olmayan vertex tanımlayıcısı, iki elemanlı tuple olmayan edge, bilinmeyen/string olmayan uç ve yinelenen directed edge için `ValueError` oluştuğunu doğrulayın |
| AC-2 | Yapısal veri kümesi ground truth'u onaylı değerlerle eşleşir | 11 vertex, 17 directed edge, 1 self-loop (`K`), izole vertex `J`, 10 dahili component edge'i, component'ler arası 7 edge ve 5 benzersiz condensation edge'i doğrulayın |
| AC-3 | Canonical vertex, edge ve komşu sıralaması deterministic'tir | Sıralı vertex'ler, sıralı komşu listeleri, sıralı canonical edge'ler, her vertex'in adjacency anahtarı olarak bulunması (`J` ve sink'ler dahil) ve yeniden sıralanmış girdide aynı sonucu doğrulayın |
| AC-4 | İlk geçiş DFS finishing order doğrudur ve her vertex'i tam bir kez kapsar | `["K", "I", "H", "G", "F", "E", "D", "C", "B", "A", "J"]` sırasını, 11 farklı vertex'i ve discovery order'dan farklı olduğunu doğrulayın |
| AC-5 | Transpose tüm vertex ve self-loop'ları koruyarak her edge'i ters çevirir | Her `(u, v)` edge'inin `(v, u)` olarak bulunduğunu, aynı edge sayısını, 11 vertex'in tümünü, `K → K` self-loop'unu ve sıralı komşu listelerini doğrulayın |
| AC-6 | Özel Kosaraju onaylı tam SCC partition'ını döndürür | Altı canonical component ve ikinci geçiş kök sırası `["J", "A", "D", "F", "G", "K"]` ile tam karşılaştırma |
| AC-7 | Her vertex tam bir boş olmayan component'e aittir | Component'lerin boş olmadığını, ikişerli ayrık olduğunu ve 11 vertex'in tümünü kapsadığını doğrulayın |
| AC-8 | Canonical component kimlikleri ve vertex-component eşlemesi deterministic'tir | Lexicographic sırada `0`–`5` kimliklerini, onaylı eşlemeyi, `[3, 2, 1, 3, 1, 1]` boyutlarını ve yeniden sıralanmış girdide aynı sonucu doğrulayın |
| AC-9 | Cyclic sınıflandırma çok vertex'li SCC, singleton SCC ve self-loop'ları ele alır | Cyclic kimlikler `[0, 1, 3, 5]`, non-cyclic kimlikler `[2, 4]`, 9 cyclic vertex ve self-loop'lu/self-loop'suz singleton fixture'larını doğrulayın |
| AC-10 | Condensation graph onaylı component vertex'lerini ve tekilleştirilmiş edge'leri içerir | Self-loop ve tekrar olmadan 6 vertex ve `[(0, 1), (0, 2), (1, 2), (2, 3), (3, 5)]` edge'leriyle tam karşılaştırma |
| AC-11 | Condensation graph acyclic'tir ve izole component'leri korur | Acyclicity'yi ve component 4'ün hiçbir incident edge'i olmadığını doğrulayın; izole vertex ve zincir fixture'larını kontrol edin |
| AC-12 | Bağımsız NetworkX ve mutual-reachability doğrulaması özel sonuçlarla uyumludur | Baseline ve fixture'larda normalize partition, boyutlar, cyclic sınıflandırma, condensation vertex/edge'leri ve acyclicity'yi ham girdilerden oluşturulmuş NetworkX ile karşılaştırın; tüm sıralı vertex çiftlerinin reachability'sini SCC üyeliğiyle karşılaştırın |
| AC-13 | Ham girdiler, saklanan adjacency ve transpose değişmez | Her işlemden önce ve sonra alınan deep copy'leri karşılaştırın |
| AC-14 | Notebook temiz kernel'den bağımsız çalışır | Önceki notebook'ları içe aktarmadan `jupyter nbconvert --execute` ile temiz kernel'de çalıştırma |
| AC-15 | Notebook onaylı öğretim kapsamını, hücre sayısını ve kod bütçesini karşılar | Bölüm 8 hedeflerine uygun hücre sayıları, üç alıştırma, iki panelli tek şekil, Bölüm 8'in onaylı bütçesinde kod satırları ve Bölüm 10 öğelerinin olmaması |

### Son doğrulama sonuçları

Her kriter, Restart & Run All eşdeğerleriyle (temiz namespace ve temiz kernel) tamamlanmış notebook'a göre değerlendirildi. Kanıt, onu sağlayan notebook hücresini belirtir (hücreler 0'dan numaralanır).

| # | Durum | Kanıt |
|---|---|---|
| AC-1 | PASS | Hücre 4 ve 8: 14 geçersiz girdi beklenen mesajla `ValueError` üretti; ham girdiler değişmedi |
| AC-2 | PASS | Hücre 7, 17 ve 29: 11 vertex, 17 directed edge, 1 self-loop (`K`), izole vertex `J`, 10 dahili edge, component'ler arası 7 edge, 5 benzersiz condensation edge |
| AC-3 | PASS | Hücre 5, 7, 8 ve 13: sıralı vertex'ler, komşu listeleri ve canonical edge'ler, her vertex'in anahtar olması (`J` ve sink'ler dahil), yeniden sıralanmış baseline için aynı sonuç |
| AC-4 | PASS | Hücre 7, 10, 13 ve 29: tam finishing order, 11 farklı vertex ve ondan farklı discovery order |
| AC-5 | PASS | Hücre 12 ve 13: her edge ters çevrilir, 17 edge, 11 vertex, `K → K` self-loop'u, sıralı listeler; çift transpose orijinali geri getirir |
| AC-6 | PASS | Hücre 13 ve 29: altı canonical component ve ikinci geçiş kökleri `["J", "A", "D", "F", "G", "K"]` |
| AC-7 | PASS | Hücre 13: baseline ve bölümün dokuz fixture'ı için 11 vertex'in tümünü kapsayan, boş olmayan, ikişerli ayrık component'ler |
| AC-8 | PASS | Hücre 13, 23 ve 24: `0`–`5` kimlikleri, onaylı eşleme, `[3, 2, 1, 3, 1, 1]` boyutları ve aynı yeniden sıralanmış sonuç |
| AC-9 | PASS | Hücre 17, 24 ve 29: cyclic kimlikler `[0, 1, 3, 5]`, non-cyclic kimlikler `[2, 4]`, 9 cyclic vertex, self-loop'lu/self-loop'suz singleton fixture'ları |
| AC-10 | PASS | Hücre 17 ve 29: 6 vertex ve `[(0, 1), (0, 2), (1, 2), (2, 3), (3, 5)]` edge'leri; self-loop ve tekrar yok; bunları üreten 7 orijinal edge |
| AC-11 | PASS | Hücre 17, 23 ve 24: component 4 izoledir, izole vertex ve zincir fixture'ları geçerlidir; acyclicity, reverse-ID fixture'ı dahil referansta ve ayrı olarak özel condensation üzerinde kontrol edildi |
| AC-12 | PASS | Hücre 22–24 ve 29: 11 senaryo, 44 reachability sorgusu, 316 sıralı çift (86 mutual, 230 mutual değil) özel sonuçlarla uyumludur |
| AC-13 | PASS | Hücre 8, 13, 17, 23, 24 ve 29: kontrollerden önce alınan girdi, saklanan adjacency, transpose, component ve condensation deep-copy snapshot'ları |
| AC-14 | PASS | `uv lock --check` sonrasında, önceki notebook import'ları olmadan temiz kernel'de doğrudan ve `uv run --locked --no-sync` üzerinden `jupyter nbconvert --execute` |
| AC-15 | Onaylı istisnalarla PASS | 30 hücre (15 Markdown, 15 kod), üç alıştırma, iki panelli tek şekil; Bölüm 10 öğeleri uygulanmadı. Kod bütçesi 661 satır, onaylı aşama bütçeleri içinde. İlk 550–650 hedefine ulaşılamadı |

**Bağımsız doğrulama metrikleri.** Bunlar farklı sayımlardır; tek test toplamında birleştirilmemelidir.

| Metrik | Baseline | Fixture'lar | Birleşik |
|---|---:|---:|---:|
| Referans senaryolar | 1 | 10 | 11 |
| SCC partition karşılaştırmaları | 1 | 10 | 11 |
| Vertex üyelik karşılaştırmaları | 11 | 33 | 44 |
| Cyclic sınıflandırma karşılaştırmaları | 1 | 10 | 11 |
| Condensation karşılaştırmaları | 1 | 10 | 11 |
| Referans DAG kontrolleri | 1 | 10 | 11 |
| Özel DAG kontrolleri | 1 | 10 | 11 |
| Reachability sorguları | 11 | 33 | 44 |
| Sıralı vertex çifti karşılaştırmaları | 121 | 195 | 316 |
| Mutually reachable çiftler | 25 | 61 | 86 |
| Mutually reachable olmayan çiftler | 96 | 134 | 230 |

Sıralı çiftler köşegeni içerir; mutually reachable çift sayısı component boyutlarının kareleri toplamına eşittir. Yeniden sıralanmış baseline, baseline'ın topolojisini tekrarlar; dolayısıyla 11 senaryo, 11 farklı graph şekli değildir. Bu odaklı senaryoların geçmesi, kodun her graph için doğru olduğunu ortaya koymaz.

**Doğrulanmamış kontroller.**

- Node.js mevcut olmadığı için görselleştirme rehberinin palet doğrulayıcısı **çalıştırılmadı**.
- Notebook'un JupyterLab, tarayıcı veya LaTeX ile render'ı **incelenmedi**. HTML dışa aktarımı başarılı oldu; bu, dışa aktarımın çalıştığını gösterir, sayfanın nasıl göründüğünü değil.
- Sınıf süresi ölçülmedi.

Şekil PNG olarak (1027 × 513 piksel) incelendi: iki panel, iki zıt edge çifti, `K` self-loop'u, izole `J` ve izole component 4 görünür; renkler riski değil component'leri tanımlar.

AC-15 ayrı belgelenir: kod bütçesi, Bölüm 8'de "Son notebook ve kod bütçesi" altında listelenen onaylı aşama istisnalarıyla ilk planı aşar.

## 12. Geliştirme Yol Haritası

| Aşama | Açıklama | Durum |
|---|---|---|
| Aşama 01 | İş Problemi ve Kapsam | Tamamlandı |
| Aşama 02 | Sentetik Veri Kümesi ve Graph Modelleme | Tamamlandı |
| Aşama 03 | Kosaraju Strongly Connected Components | Tamamlandı |
| Aşama 04 | Condensation Graph ve Görselleştirme | Tamamlandı |
| Aşama 05 | Bağımsız Doğruluk ve Karmaşıklık | Tamamlandı |
| Aşama 06 | Mühendislik Kararı ve Son Doğrulama | Tamamlandı |

Bir sonraki aşama başlamadan önce her aşama onay gerektirir.

## 13. Beklenen Öğrenme Çıktıları

Katılımcılar:

- Strongly connected component'i tek cycle veya dolandırıcılık sinyalinin değil, mutual reachability'nin neden tanımladığını ve SCC'nin neden tek simple cycle üzerinde bulunmak zorunda olmadığını açıklayabilir.
- Baseline örneğiyle weak ve strong connectivity ayrımını yapabilir.
- Her vertex'in neden tam bir SCC'ye ait olduğunu ve self-loop'suz singleton'ın neden SCC olduğunu açıklayabilir.
- Iterative DFS ile DFS finishing order hesaplayabilir; discovery order'dan farkını açıklayabilir.
- Transpose graph oluşturabilir; component'leri toplamak için ikinci geçişi azalan finishing order ile çalıştırabilir.
- İkinci geçişin kök başına neden tam bir component topladığını açıklayabilir.
- Sonuç girdi sırasına bağlı olmayacak şekilde component'leri canonical hale getirebilir.
- Çok vertex'li component'leri, singleton component'leri ve self-loop'ları cyclic veya non-cyclic olarak sınıflandırabilir.
- Condensation graph oluşturabilir, edge'lerini tekilleştirebilir; neden DAG olduğunu açıklayabilir.
- Sonucu bağımsız referans ve bağımsız reachability kontrolüne karşı doğrulayabilir.
- Her aşamanın karmaşıklığını belirtebilir; çekirdek algoritma doğrusal olsa da deterministic sıralamalı uçtan uca sonucun neden doğrusal olmadığını açıklayabilir.
- Toplulaştırılmış graph'ın yapısal özelliğinin neden dolandırıcılık kararı olmadığını açıklayabilir; veriyi sentetik olarak değerlendirebilir.

