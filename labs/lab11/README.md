# LAB 11 — Graph Algoritması Performans Benchmark'ı

## 1. Genel Bakış

| Öğe | Değer |
|---|---|
| Lab | 11 |
| Başlık | Graph Algoritması Performans Benchmark'ı |
| Oturum | Gün 03 — Oturum 11 |
| Konu | Sentetik Directed Graph'larda BFS, Dijkstra ve Bellman-Ford için Tekrarlanabilir Runtime ve Bellek Benchmark'ı |
| Dil | Python 3.12 |
| Biçim | Jupyter Notebook, eğitmen eşliğinde |
| Notebook | `labs/lab11/lab11_graph_algorithm_performance_benchmark.ipynb` |
| Hedef Uygulama Süresi | ~30 dakika, planlama üst sınırı 40 dakika; gerçek bir sınıfta henüz doğrulanmamış bir planlama hedefi |
| Veri | Tamamen sentetik |

Bu lab, büyüyen boyutlara ve farklı edge density değerlerine sahip sentetik directed graph'larda graph algoritmalarının **uygulamalarının** nasıl davrandığını ölçer. Katılımcılar altı deterministic graph üretir, graph gösterimlerini oluşturur, **her algoritmayı bağımsız bir referansa karşı doğrular** ve ancak bundan sonra belgelenmiş bir protokolle her uygulamanın çalıştırma süresini ve izlenen bellek tahsisini ölçer.

Lab, dört rakibi değil, **iki eşdeğer uygulama çiftini** karşılaştırır:

- **Grup A, graph gösterimi:** adjacency list ve adjacency matrix üzerinde breadth-first search (BFS). İkisi de ağırlıksız shortest-hop mesafelerini hesaplar.
- **Grup B, shortest path:** binary heap kullanan Dijkstra algoritması ve early termination kullanan Bellman-Ford. İkisi de weighted shortest-path mesafelerini hesaplar.

Lab, LAB 01–LAB 10'dan **bağımsızdır**: notebook önceki notebook'lardan hiçbir şey içe aktarmaz. Amacı, evrensel olarak en hızlı algoritmayı belirlemek değil, **deney tasarımını ve ölçümlerin yorumlanmasını** öğretmektir.

## 2. İş Problemi

Bir bankanın işlem ağı platformu, vertex sayısı büyüyen ve edge density değeri iş alanına göre değişen **sentetik hesaplardan oluşan directed graph'ları** işlemelidir. Her vertex sentetik bir hesaptır ve `X → Y` yönlü edge'i, `X` hesabından `Y` hesabına bir ilişki gözlemlendiğini ifade eder. Tamsayı edge weight, soyut ve pozitif bir yönlendirme maliyetini temsil eder.

Bir ekip bir uygulamayı benimsemeden önce şunları anlamalıdır:

- Hazırlanmış bir girdi üzerinde algoritmanın çalıştırılmasının ne kadar sürdüğü.
- **Graph gösteriminin** ne kadar etkili olduğu (adjacency list ile adjacency matrix karşılaştırması).
- Girdinin saklanmasından ayrı bir soru olarak, çalıştırmanın ne kadar bellek tahsis ettiği.
- **Sparse** ve **dense** graph'ların davranışı nasıl değiştirdiği.
- **Teorik** karmaşıklığın **ampirik** ölçümlerle nasıl ilişkili olduğu ve neden birbirlerini kanıtlamadıkları.
- Bir optimizasyonun yalnızca **sonuç doğru kaldığında** nasıl kabul edilebileceği.
- Başka bir mühendisin **tekrarlayabilmesi** için benchmark'ın nasıl tasarlanması gerektiği.

**Amaç, evrensel olarak en hızlı algoritmayı belirlemek değil, uygulama davranışını değerlendirmektir.**
Ölçülen bir fark, tek bir uygulamaya, tek bir interpreter'a, tek bir makineye ve altı graph'a aittir. İki grup farklı problemler çözdüğü için dört uygulama **asla birbirine karşı sıralanmaz**.

Tüm graph verileri **sentetiktir**. Müşteri verisi, işlem verisi ve gerçek hesap yoktur.

### Varsayımlar

- Graph, pozitif tamsayı ağırlıklara sahip bir **simple directed graph**'tır ve çalıştırma sırasında sabittir.
- Ölçüm yapılan makine, diğer süreçlerle paylaşılan sıradan bir geliştirme makinesidir. Lab donanımı izole etmez ve işletim sistemi ayarlarını değiştirmez.
- Ölçülen sonuçlar tek bir çalıştırmanın **betimleyici** değerleridir. Tahmin değildirler.

Bu, bir production performans şartnamesi değil, bir **benchmark tasarım alıştırmasıdır**.

## 3. Öğrenme Hedefleri

Bu lab sonrasında katılımcılar:

- İki adil karşılaştırma grubu tanımlayabilir ve farklı problemler çözen algoritmaların neden birlikte sıralanmadığını açıklayabilir.
- Yerel bir rastgele sayı üreteci ve belgelenmiş seed politikasıyla, vertex ve edge sayısı kesin olan deterministic bir sentetik graph üretebilir.
- Aynı ham graph'tan adjacency list, adjacency matrix ve weighted edge list oluşturabilir ve saklama maliyetlerini açıklayabilir.
- `collections.deque` ile BFS, `heapq` ve stale-entry atlama ile Dijkstra, early termination ile Bellman-Ford uygulayabilir.
- Bir algoritmayı ölçmeden **önce** bağımsız bir referansa ve elle kontrol edilmiş fixture'lara karşı doğrulayabilir.
- Warm-up çalıştırmaları, tekrarlı çalıştırmalar ve bir sıralama politikası kullanarak `time.perf_counter_ns()` ile çalıştırma süresini ölçebilir; minimum, medyan ve maksimumu raporlayabilir.
- **Ayrı** bir aşamada `tracemalloc` ile peak traced allocation ölçebilir; bunun neyi ölçüp neyi ölçmediğini açıklayabilir.
- Her uygulamanın zaman ve alan karmaşıklığını belirtebilir; algoritmayı girdi saklama maliyetinden, benchmark altyapısından ve referans doğrulamasından ayırabilir.
- Üç graph boyutunun ve her boyut ile yoğunluk için tek graph'ın neden bir karmaşıklık sınıfını ortaya koyamayacağını açıklayabilir.
- Ölçülen bir sonucu sıralamaya veya hızlanma vaadine dönüştürmeden okuyabilir.

## 4. Ön Koşullar

- Python temelleri: fonksiyonlar, listeler, sözlükler, tuple'lar ve sıralama.
- LAB 02'den breadth-first search ve hop mesafeleri.
- LAB 06'dan Dijkstra algoritması ve Bellman-Ford (bu lab'ın ağırlıkları kesinlikle pozitiftir).
- Ortam: `pyproject.toml` içinde zaten tanımlı olan Python 3.12, JupyterLab, Matplotlib ve NetworkX.
- Standart kütüphane modülleri: `collections`, `copy`, `gc`, `heapq`, `importlib.metadata`, `itertools`, `math`, `platform`, `random`, `statistics`, `sys`, `time` ve `tracemalloc`.
- Bağımlılık değişikliği gerekmez.

NetworkX **yalnızca** bağımsız doğruluk referansı için kullanılır. **Asla** bir benchmark rakibi değildir ve özel algoritmalar graph kütüphanesi kullanmaz. Notebook, önceki hiçbir notebook'u içe aktarmaz.

## 5. Sentetik Veri Kümesi Sözleşmesi

### Graph senaryoları

Vertex kimlikleri `0` ile `V − 1` arasında ve kaynak vertex'i `0` olan altı onaylı senaryo:

| Vertices `V` | Yoğunluk | Directed edges `E` | Formül | Olası edges `V(V − 1)` | `E / V(V − 1)` |
|---:|---|---:|---|---:|---:|
| 64 | Sparse | 256 | `E = 4V` | 4,032 | 0.0635 |
| 64 | Dense | 1,008 | `E = ⌊V(V − 1) / 4⌋` | 4,032 | 0.2500 |
| 128 | Sparse | 512 | `E = 4V` | 16,256 | 0.0315 |
| 128 | Dense | 4,064 | `E = ⌊V(V − 1) / 4⌋` | 16,256 | 0.2500 |
| 256 | Sparse | 1,024 | `E = 4V` | 65,280 | 0.0157 |
| 256 | Dense | 16,320 | `E = ⌊V(V − 1) / 4⌋` | 65,280 | 0.2500 |

`V = 64`, `128` ve `256` için `V(V − 1)` çarpımı 4'e tam bölünür; dolayısıyla floor sonucu tamdır ve dense graph'lar olası tüm directed edge'lerin tam olarak dörtte birini içerir. İki yoğunluk adı bu lab'ın etiketleridir. Tüm sparse ve dense graph'ları tanımlamazlar.

### Graph modeli

- Bir **simple directed graph**: yinelenen directed edge ve self-loop yoktur. Zıt edge'ler (`X → Y` ve `Y → X`) geçerli ve bağımsızdır.
- Vertex kimlikleri `0` ile `V − 1` arasındaki tamsayılardır; kaynak vertex'i `0`'dır.
- Her edge, 1 ile 20 arasında **kesinlikle pozitif bir tamsayı ağırlığa** sahiptir. Kesinlikle pozitif ağırlıklar, Dijkstra ve Bellman-Ford'un aynı geçerli problemi çözmesini sağlar. İki BFS uygulaması ağırlıkları dikkate almaz.
- **Kaynak erişilebilirliği backbone'u.** Her graph, `0 → 1 → 2 → ... → V − 1` yönlü yolunu içerir; böylece her vertex'e kaynak `0`'dan ulaşılabilir. Backbone, strong connectivity'yi **değil**, kaynaktan erişilebilirliği garanti eder.
- Kesin edge sayısı `E`'ye ulaşılana kadar ek benzersiz directed edge'ler örneklenir.

### Deterministic üretim politikası

Üreteç (notebook'un Bölüm 01'indeki `generate_benchmark_graph`) şu sözleşmeye uyar:

| Öğe | Sözleşme |
|---|---|
| Rastgele sayı üreteci | **Yerel** bir `random.Random(seed)` örneği; asla global üreteç değil |
| Temel seed | `42` |
| Senaryo başına seed | `seed = BASE_SEED × 1,000,000 + V × 10 + density_code`; sparse için `density_code = 0`, dense için `1` |
| Altı senaryonun seed'leri | `42000640`, `42000641`, `42001280`, `42001281`, `42002560`, `42002561` |
| Hashing | String hash'i süreçler arasında değiştiği için herhangi bir seed türetmek üzere Python `hash()` **kullanılmaz** |
| Topoloji | Backbone ile başla. `u ≠ v` koşulunu sağlayan diğer tüm aday `(u, v)` çiftlerinin listesini artan lexicographic sırayla oluştur ve `E − (V − 1)` ek edge'i `rng.sample` ile seç |
| Canonical sıra | Tam edge kümesini `(source, destination)` çiftleri olarak sırala |
| Ağırlıklar | Aynı üreteçten `rng.randint(1, 20)` ile canonical sırada her edge için bir ağırlık seç |

Aday listesi ve son sıra sıralı olduğundan sonuç, bir kümenin iteration sırasına bağlı değildir. `random.sample` ve `random.randint` akışı aynı Python sürümü için belgelenmiştir; bu nedenle notebook Python sürümünü kaydeder ve tekrarlanabilirlik iddiası Python 3.12 ile sınırlıdır.

### Veri kümesinin uygulanabilirliği

| Vertices | Yoğunluk | Backbone edges `V − 1` | Ek edges | Aday havuzu `V(V − 1) − (V − 1)` |
|---:|---|---:|---:|---:|
| 64 | Sparse | 63 | 193 | 3,969 |
| 64 | Dense | 63 | 945 | 3,969 |
| 128 | Sparse | 127 | 385 | 16,129 |
| 128 | Dense | 127 | 3,937 | 16,129 |
| 256 | Sparse | 255 | 769 | 65,025 |
| 256 | Dense | 255 | 16,065 | 65,025 |

Her senaryoda ek edge sayısı negatif değildir ve aday havuzundan küçüktür; dolayısıyla kesin edge sayıları uygulanabilirdir. Notebook üreteci ve doğrulaması, altı graph'ın tümü için şu özellikleri yeniden kontrol eder: kesin edge sayıları, yinelenen edge olmaması, self-loop olmaması, 1 ile 20 arasındaki ağırlıklar, her vertex'in kaynaktan erişilebilir olması ve tekrar üretildiğinde graph'ın aynı olması.

Her boyut ve yoğunluk için bir deterministic graph içeren altı graph, **bir üretecin altı örneğidir**. Tüm olası sparse ve dense graph dağılımlarını temsil etmezler.

### Girdi doğrulama sözleşmesi

Üreteç dahili altyapıdır. Parametrelerini (onaylı üç boyuttan bir vertex sayısı ve iki yoğunluk etiketinden biri) doğrular ve `ValueError` üretir. Gösterim oluşturucular ham graph sözleşmesine güvenir ve girdilerini doğrulamaz. Dört algoritma fonksiyonu, zaman ölçülen çağrı içinde girdilerini **doğrulamaz**.

## 6. Graph Modelleme Sözleşmesi

Her senaryo **tek bir ham graph** ile başlar: vertex sayısı `V` ve `(source, destination, weight)` öğelerinden oluşan canonical weighted edge list `list[tuple[int, int, int]]`. Bir senaryonun tüm gösterimleri aynı ham graph'tan oluşturulur.

| Gösterim | Tür | Kullanan | Saklama alanı |
|---|---|---|---|
| Weighted adjacency list | `list[list[tuple[int, int]]]`; canonical sırada, her kaynak için bir `(destination, weight)` listesi | BFS (adjacency list, ağırlıklar dikkate alınmaz), Dijkstra | O(V + E) |
| Adjacency matrix | `list[list[bool]]`; `[u][v]` kaydı, yalnızca `u → v` edge'i varsa `True` olur; bağlantılılığı tutar, ağırlık tutmaz | BFS (adjacency matrix) | O(V²) |
| Weighted edge list | Canonical `list[tuple[int, int, int]]` | Bellman-Ford | O(E) |

**Mesafe vektörü.** Her algoritma, vertex kimliğiyle indekslenen, `V` uzunluğunda bir `list` döndürür. BFS kayıtları hop sayılarıdır; Dijkstra ve Bellman-Ford kayıtları toplam ağırlıklardır; `math.inf` ise erişilemeyen bir vertex'i işaretler. Altı benchmark graph'ının tamamına kaynaktan erişilebilir; ancak doğruluk fixture'ları erişilemeyen vertex'ler içerir.

Gereksinimler:

- Bir senaryonun tüm gösterimleri **aynı yönlü bağlantılılığı** ve ağırlık sakladıkları yerlerde aynı ağırlıkları tanımlar.
- Gösterimler, zaman ölçümü başlamadan **önce** oluşturulur. Oluşturma süreleri ve graph üretiminin geçici tahsisleri, algoritma ölçümlerinin **dışındadır**. Bu durum, lab'ın tüm sonuçlarını **hazırlanmış girdilerle algoritma çalıştırma** ile sınırlar. Gösterimi de oluşturması gereken bir ekip bu maliyeti öder; bu lab o maliyeti ölçmez.
- Gösterimlerin saklama alanı **teorik olarak hesaba katılır**: adjacency list için O(V + E), adjacency matrix için O(V²), edge list için O(E). Bellek ölçümleri önceden oluşturulmuş bu yapıları **içermez**; dolayısıyla adjacency matrix'in toplam bellek tüketimi hakkında bir şey söylemez.
- Hiçbir algoritma ham graph'ı veya herhangi bir gösterimi değiştirmez; notebook bunu snapshot'larla doğrular.
- Notebook, önceki hiçbir notebook'u içe aktarmaz.

## 7. Algoritma Seçimi

### Eşdeğer problemlerden oluşan iki grup

| Grup | Problem | Uygulamalar | Girdi |
|---|---|---|---|
| A, graph gösterimi | Kaynak `0`'dan ağırlıksız **shortest-hop** mesafeleri | Weighted adjacency list üzerinde BFS (ağırlıklar dikkate alınmaz), adjacency matrix üzerinde BFS | Aynı yönlü bağlantılılık |
| B, shortest path | Kaynak `0`'dan **weighted** shortest-path mesafeleri | Binary heap ile Dijkstra, early termination ile Bellman-Ford | Aynı pozitif tamsayı ağırlıklar |

- Her grup **tek** bir problemin uygulamalarını karşılaştırır. Hop mesafesi, ağırlıklı mesafe değildir; bu nedenle BFS sonuçları asla Dijkstra veya Bellman-Ford sonuçlarıyla karşılaştırılmaz ve dört uygulama tek bir liste olarak sıralanmaz.
- Başka hiçbir benchmark algoritması (örneğin Kosaraju, Held-Karp veya Floyd-Warshall) bu lab'ın parçası değildir.

### Algoritma sözleşmeleri

Notebook dört kısa fonksiyon uygular (Bölüm 03).

**Adjacency list üzerinde BFS.**

- `collections.deque` kullanın; asla `list.pop(0)` kullanmayın.
- Bir vertex'i queue'ya girmeden önce, **keşfedildiği** anda işaretleyin.
- Edge ağırlıklarını dikkate almayın.
- Tam hop mesafesi vektörünü döndürün.

**Adjacency matrix üzerinde BFS.**

- `collections.deque` kullanın ve bir vertex'i keşfedildiği anda işaretleyin.
- Queue'dan alınan her vertex için **matris satırının tamamını tarayın**.
- Aynı hop mesafesi vektörünü döndürün.

**Binary heap ile Dijkstra.**

- `heapq` modülünü, `(distance, vertex)` kayıtlarından oluşan bir binary min-heap olarak kullanın.
- Yalnızca **kesin bir iyileşme** sonrasında kayıt ekleyin ve **stale kayıtları atlayın**: bunlar, mesafesi vertex'in mevcut en iyi mesafesinden büyük olan kayıtlardır.
- Tam ağırlıklı mesafe vektörünü döndürün.
- Ağırlıklar pozitiftir; dolayısıyla algoritma doğrudur.

**Early termination ile Bellman-Ford.**

- **Weighted directed edge list** üzerinde yineleyin.
- En fazla `V − 1` relaxation geçişi çalıştırın.
- Hiçbir mesafenin değişmediği bir geçişten sonra **erken** durun.
- Tam ağırlıklı mesafe vektörünü döndürün.
- Ağırlıklar pozitiftir; dolayısıyla negative-cycle detection gerekmez.

**Ortak kurallar.**

- Erişilemeyen vertex'ler için `math.inf` kullanın.
- Bir algoritma girdi gösterimlerini **asla değiştirmez**.
- Zaman ölçülen bir çağrı **girdi doğrulaması veya gösterim oluşturma yapmaz**.

### Bağımsız doğruluk stratejisi

NetworkX, notebook'ta herhangi bir ölçümden önce kullanılan bağımsız referanstır.

- Referans `DiGraph`'ı özel adjacency list, matrix veya edge list'ten değil, **doğrudan ham vertex kimlikleri ve ağırlıklı edge'lerden** oluşturun. Önce tüm vertex'leri ekleyin.
- BFS referansı: `networkx.single_source_shortest_path_length`.
- Ağırlıklı referans: edge ağırlıklarıyla `networkx.single_source_dijkstra_path_length`.
- Referansı aynı mesafe vektörüne normalize edin: `0` ile `V − 1` arasındaki her vertex yer alır ve erişilemeyen bir vertex `math.inf` alır.
- Altı senaryonun tümünde dört uygulamanın **tam mesafe vektörlerini** karşılaştırın.
- **Doğruluk kriteri mesafe eşitliğidir.** Notebook, birden fazla yol eşit derecede kısa olduğunda aynı predecessor tree'leri gerektirmez.
- Doğrulamasında başarısız olmuş bir uygulamayı benchmark'a **dahil etmeyin** ve NetworkX runtime'ını rakip olarak kullanmayın.

**Elle doğrulanmış fixture'lar** kısadır ve şunları kapsar:

- Tek bir vertex.
- Erişilemeyen vertex'ler.
- Directed cycle.
- Eşit derecede kısa birkaç yol.
- Bir **stale Dijkstra heap kaydı**: bir vertex uzun bir mesafeyle eklenir ve daha sonra iyileştirilir; böylece eski kayıt çıkarılıp atlanır.
- **Bellman-Ford early termination**: mesafeler `V − 1` geçişten önce yakınsar. Notebook bu fixture'ın mesafelerini assertion ile kontrol eder. Erken durmanın kendisi, zaman ölçülen fonksiyona instrumentation eklemeyen harici bir kontrolle önceki bir aşamada doğrulanmıştır. Notebook geçiş sayısını assertion ile kontrol etmez veya saklamaz; zaman ölçülen fonksiyonlar sayaç veya başka bir instrumentation içermez.

### Runtime ölçüm protokolü

Runtime aşaması, çalıştırma süresini `time.perf_counter_ns()` ile ölçer.

| Öğe | Sözleşme |
|---|---|
| Zamanlayıcı | `time.perf_counter_ns()`; **gerçekte geçen nanosaniyeler** tamsayı olarak kaydedilir |
| Warm-up | Senaryo başına **2** warm-up turu. Warm-up çağrıları runtime ölçüm yardımcısını kullanır; ancak geçen süreleri **atılır** ve raporlanan tüm istatistiklerin dışında tutulur |
| Ölçülen çalıştırmalar | Her senaryo ve uygulama için **7** zaman ölçümlü çalıştırma |
| İstatistikler | Yedi örneğin **minimum**, **medyan** ve **maksimumu**, aralıkları ve göreli aralıkları; tek turların medyanının çift turların medyanına oranı. Nanosaniyeler yalnızca sunum için milisaniyeye çevrilir |
| Sıralama politikası | Senaryolar sabit sırada: artan `V`, dense'den önce sparse. Bir senaryoda, sıfır tabanlı indeksi çift olan tur `BFS list, BFS matrix, Dijkstra, Bellman-Ford` sırasını, tek olan tur ise `BFS matrix, BFS list, Bellman-Ford, Dijkstra` sırasını çalıştırır. İki warm-up turu her iki sırayı da kullanır; ölçülen yedi turda çift sıra dört, tek sıra üç kez kullanılır |
| Garbage collection | Varsayılan durumunda bırakılır; notebook devre dışı bırakmaz |
| Ortam | Notebook Python uygulamasını ve sürümünü, platformu, makineyi, platform sağlıyorsa işlemci açıklamasını, garbage-collection durumunu, zamanlayıcı açıklamasını ve tracing durumunu kaydeder. Kurulu NetworkX ve Matplotlib sürümlerini sonuçlarla birlikte raporlar |

**Zaman ölçülen bölge yalnızca algoritma çağrısını ve sonucunun normal oluşturulmasını içerir.**
Zamanlayıcı çağrıdan hemen önce başlar ve çağrı döndükten hemen sonra durur. Hazırlanmış argüman tuple'ının açılması (`algorithm(*args)`) bölgenin parçasıdır ve dört fonksiyon için de aynı biçimdedir. Zamanlayıcı overhead'i çıkarılmaz. Şunlar zaman ölçülen bölgenin **dışındadır**: graph üretimi, gösterim oluşturma, argüman hazırlama, bağımsız referans, doğruluk karşılaştırması (zamanlayıcı durduktan sonra çalışır), örnek saklama ve çağrı sayaçları, yazdırma, çizim, memory profiling ve sonuçların birleştirilmesi. Warm-up çağrıları aynı yardımcı üzerinden çalışır ve süreleri atılır.

Dönüşümlü sıra, **sistematik sıra yanlılığını** azaltır ancak ortadan kaldırmaz: yedi turun dördü çift, üçü tek sırada çalışır. Protokol tüm zaman ölçümü yanlılıklarını ortadan kaldırmaz.

**Zaman ölçümü gürültüsünün kaynakları.** Makinedeki diğer süreçler, değişen işlemci saat hızı, işlemci cache'lerinin durumu, garbage collector, interpreter overhead'i ve zamanlayıcı çözünürlüğü ölçümü değiştirir. Lab hiçbir işletim sistemi ayarını değiştirmez ve donanım izolasyonu iddiasında bulunmaz. Ölçülen değerleri raporlar; bir sıralama öngörmez.

### Bellek ölçüm protokolü

Bellek aşaması, `tracemalloc` ile **peak traced allocation** ölçer ve runtime aşamasından **ayrıdır**.

| Öğe | Sözleşme |
|---|---|
| Modül | `tracemalloc` |
| Profiling çalıştırmaları | Her senaryo ve uygulama için warm-up olmadan **3** ayrı çalıştırma |
| Sıra | Runtime aşamasının dönüşümlü sıralama politikası: bir çift, bir tek ve bir çift tur |
| Ayrım | Tracing çalıştırmayı yavaşlattığı için tracing etkin olduğunda runtime örnekleri **asla** toplanmaz |
| Başlangıç | Tracing, girdi gösterimleri oluşturulduktan **sonra** başlar |
| Baseline | Çalıştırmanın başlangıcındaki izlenen boyut; peak, **bu baseline'a göre** ölçülür |
| Sonucun ömrü | Döndürülen sonuç, peak değeri okunana kadar canlı kalır |
| Durdurma | Tracing, hata sonrasında da dahil her çalıştırmadan sonra güvenilir biçimde durdurulur ve notebook tracing'in etkin olmadığını kontrol eder |
| İstatistik | Üç peak değerinin **medyanı** |

Ölçümün anlamı:

- `tracemalloc` tarafından tek bir çağrı sırasında gözlemlenen **Python tahsislerini** sayar: algoritmanın yardımcı yapıları (queue, heap ve geçici nesneler) ile **döndürülen sonuç**.
- **Önceden oluşturulmuş graph saklama alanını** saymaz ve **süreç düzeyindeki RAM değildir**.
- Girdi hariç tutulduğu için sonuç, adjacency matrix, adjacency list veya edge list'in bellek tüketimini çıkarmak amacıyla **kullanılmamalıdır**.

### Beklenen benchmark iş yükü

| Nicelik | Hesaplama | Sayı |
|---|---|---:|
| Graph senaryoları | 3 boyut × 2 yoğunluk | 6 |
| Algoritma uygulamaları | 2 grup × 2 uygulama | 4 |
| Senaryo-uygulama birleşimleri | 6 × 4 | 24 |
| Warm-up çağrıları | 24 × 2 | 48 |
| Ölçülen runtime çağrıları | 24 × 7 | 168 |
| Memory profiling çağrıları | 24 × 3 | 72 |
| **Toplam benchmark çağrıları** | 48 + 168 + 72 | **288** |

Bağımsız doğruluk çalıştırmaları ve fixture çalıştırmaları bu sayılara **dahil değildir**. Notebook çalışırken gerçek çağrı sayılarını kaydeder ve bu planla karşılaştırır. Bu README ölçülmüş sonuç içermez.

### Sabit doğrulama sayıları

Notebook bu yapısal sayıları assertion ile kontrol eder. Bunlar her tam çalıştırmada aynıdır.

| Nicelik | Sayı |
|---|---:|
| Graph senaryoları, algoritma fixture'ları | 6, 6 |
| Doğrulanan mesafe vektörleri, karşılaştırılan mesafe kayıtları | 24, 3,584 (4 × 896 vertices) |
| Referans mesafe vektörleri | 12 |
| Benchmark birleşimleri | 24 |
| Warm-up, runtime ve bellek çağrıları ile toplamları | 48, 168, 72 ve 288 |
| Runtime örnekleri, bellek örnekleri | 168 (birleşim başına 7), 72 (birleşim başına 3) |
| İstatistiksel özet kayıtları, medyan bellek değerleri | 24, 24 |
| Karşılaştırma kayıtları, grup içi oranlar | 6, 12 |
| Ölçeklenme oranları | 16 |
| Şekiller, paneller | 1, 4 |

### Karmaşıklık sözleşmesi

Gösterim: `V` vertex sayısı, `E` directed edge sayısı, `P` ise Bellman-Ford'un çalıştırdığı relaxation geçişi sayısıdır. Graph bir simple directed graph'tır; dolayısıyla `E ≤ V(V − 1)`.

| Uygulama | Zaman | Yardımcı alan | Girdi saklama alanı (ölçümden önce hazırlanır) |
|---|---|---|---|
| BFS, adjacency list | O(V + E) | O(V): mesafe vektörü ve queue | O(V + E) |
| BFS, adjacency matrix | O(V + R V); R erişilebilir vertex sayısıdır: her erişilebilir vertex için V kayıt içeren tam bir satır taraması; dolayısıyla altı benchmark graph'ında olduğu gibi tüm vertex'ler erişilebilirse O(V²) | O(V) | O(V²) |
| Dijkstra, binary heap | O((V + E) log V) | Mesafeler için O(V), ayrıca en fazla E + 1 kayıt içeren heap | O(V + E) |
| Bellman-Ford, early termination | P ≤ V − 1 ile O(V + P E): O(V) başlatma ve O(P E) döngü işi. En kötü durum O(V + V E)'dir; genellikle O(V E) olarak yazılır | O(V) | O(E) |

Notlar:

- **Adjacency matrix üzerinde BFS.** Keşfedilen her vertex'in satırındaki her kaydı okuduğundan tarama maliyeti `E`'ye bağlı değildir. `E` değeri `V²/4`'e yakın olan dense bir graph'ta list ve matrix varyantları aynı mertebededir: `O(V²)`; yalnızca sabit çarpan ve bellek erişim örüntüleri bakımından farklılaşırlar.
- **Dijkstra.** Yalnızca kesin bir iyileşmeden sonra kayıt eklendiğinden heap'e en fazla `E + 1` ekleme yapılır ve **stale kayıtlar** çıkarılana kadar heap'te kalır. Her push ve pop, `O(log(E + 1))` maliyetlidir; `E < V²` olduğu için bu `O(log V)`'dir. Edge relaxation işlemleri `O(E)` maliyetlidir. Ağırlıklar pozitiftir; dolayısıyla her vertex stale olmayan kaydıyla bir kez işlenir. **Gerçek heap saklama alanı**, `V` kayıttan fazla olan `E + 1` kayda ulaşabilir.
- **Bellman-Ford.** Early termination, değişiklik olmayan ilk geçişten sonra durur; bu nedenle `P`, `V − 1`'den çok daha küçük olabilir. En kötü durum `O(V E)` olarak kalır. Geçiş sayısı graph'a ve edge list sırasına bağlıdır; dolayısıyla notebook bir geçiş sayısı varsaymaz.
- **Sonuç boyutu**, her uygulama için `O(V)`'dir.
- **Ayrı maliyetler.** Algoritma çalıştırma karmaşıklığı; girdi gösterimlerinin saklama alanı, yardımcı alan, döndürülen sonuç, benchmark altyapısı ve referans doğrulamasından ayrıdır. Graph üretimi aday listesi için `O(V²)` zaman ve alan, sıralama için `O(E log E)`, ağırlıklar için `O(E)` gerektirir. Üretim, NetworkX referansı ve benchmark altyapısı algoritma sınırlarına dahil değildir.
- **Ölçümlerin gösterebildikleri ve gösteremedikleri.** Üç graph boyutu ve her boyut-yoğunluk birleşimi için bir deterministic graph, ampirik olarak **asimptotik karmaşıklığı ortaya koyamaz**. Ölçülen süreler bir Big-O sınırının kanıtı değildir ve notebook beklenen bir hızlanma oranı belirtmez. Teorik formüller bir farkın **neden** var olabileceğini açıklar; ölçümler ise tek bir makinede ne olduğunu gösterir.

### Canlı tutulan nesneler ve ölçülen tahsisler

Notebook aynı anda birkaç koleksiyonu canlı tutar. Dört nicelik ayrı tutulmalıdır: **teorik saklama karmaşıklığı** (örneğin bir matrix için `O(V²)`), canlı tutulan nesnelerin **yaklaşık Python deep-size tahminleri**, tek bir çağrı sırasında `tracemalloc` tarafından ölçülen **incremental peak traced allocations** ve **toplam süreç RAM'i**. Bunlar farklı niceliklerdir ve hiçbiri diğerine eşit değildir:

- **Canlı tutulan senaryo gösterimleri:** altı senaryonun ham edge'leri, adjacency list'i ve matrix'i (`scenarios`). Matrislerin her biri V² Boolean referansı içerir. Ölçülen sentetik senaryolarda, sparse graph'larda gösterim saklama alanına adjacency matrix'ler hâkimdir; dense graph'larda ise weighted adjacency list'ler ve edge list'ler daha büyüktür. Bu gözlemler graph yoğunluğuna ve somut Python nesne gösterimlerine bağlıdır.
- **Mutation koruma snapshot'ları:** `original_scenarios` (senaryoların deep copy'si), `baseline_results`, `fixtures_snapshot`, `raw_before` ve `runtime_snapshot`. Mutation koruma snapshot'ı, canlı tutulan ek saklama alanı oluşturur. Orijinal ve kopyalanmış koleksiyonlar için ayrı hesaplanan deep-size tahminleri benzerdir; ancak paylaşılan nesne referansları örtüşen sayımlara neden olabilir. Bu nedenle birleşik canlı bellek ayak izini belirlemek için bu tahminler doğrudan toplanamaz.
- **Algoritmanın yardımcı yapıları:** queue, heap (en fazla `E + 1` kayıt) ve döngü değişkenleri. Yalnızca tek bir çağrı sırasında var olurlar.
- **Döndürülen mesafe vektörleri:** her çağrı için `O(V)`; sonuç karşılaştırılana kadar canlıdır.
- **Ham ölçüm koleksiyonları:** `runtime_samples_ns`, `memory_samples_bytes` ve `benchmark_counts`.
- **Sonuç analizi koleksiyonları:** `benchmark_summary`, `comparison_results` ve `scaling_ratios`.
- **Görselleştirme nesneleri:** Matplotlib şekli ve eksenleri.

Bir `tracemalloc` örneği, yalnızca tek bir çağrı **sırasında** yapılan tahsisleri, çağrı öncesindeki izlenen boyuta göre sayar. Yardımcı yapıları ve döndürülen vektörü içerir; ancak yukarıdaki koleksiyonların hiçbirini içermez. Ne canlı tutulan nesnelerin deep-size tahminidir ne de tüm sürecin belleğidir.

## 8. Notebook Yapısı

| Bölüm | Konu | Hücreler |
|---|---|---|
| 00 | Öğrenme Hedefleri ve İş Problemi | 0 |
| 01 | Sentetik Benchmark Veri Kümesi | 1–3 |
| 02 | Graph Gösterimi Modelleme | 4–8 |
| 03 | Algoritma Uygulamaları ve Bağımsız Doğruluk | 9–14 |
| 04 | Runtime Benchmark Metodolojisi | 15–17 |
| 05 | Memory Profiling | 18–20 |
| 06 | Benchmark Sonuçları ve Görselleştirme | 21–24 |
| 07 | Karmaşıklık ve Performans Yorumu | 25 |
| 08 | Mühendislik Kararı | 26–29 |

Hücre numaraları sıfır tabanlıdır ve hücre kimlikleriyle eşleşir.

Notebook yolu: `labs/lab11/lab11_graph_algorithm_performance_benchmark.ipynb`.

Notebook 30 hücre içerir: 15 Markdown hücresi ve 15 kod hücresi (planlanan maksimum 35 idi). Yalnızca Markdown içeren üç kısa öğrenci alıştırması ve **dört eşgüdümlü panelli tek bir statik şekil** içerir:

| Panel | İçerik |
|---|---|
| A | BFS, adjacency list ile adjacency matrix karşılaştırması, sparse graph'lar |
| B | BFS, adjacency list ile adjacency matrix karşılaştırması, dense graph'lar |
| C | Dijkstra ile Bellman-Ford karşılaştırması, sparse graph'lar |
| D | Dijkstra ile Bellman-Ford karşılaştırması, dense graph'lar |

Her panelde yatay eksen 64, 128 ve 256 vertex sayılarını **eşit aralıklı kategoriler** olarak gösterir; dikey eksen ise milisaniye cinsinden **ölçülen medyan çalıştırma süresidir**, doğrusaldır ve sıfırdan başlar. Her panel, kendi rengi (renk görme eksikliği için tasarlanmış bir paletten), işaretçisi ve çizgi stili olan iki seri ile bir açıklama kutusu gösterir. Minimumdan maksimuma hata çubukları **gözlenen örnek aralıklarıdır, confidence interval değildir**. Aynı karşılaştırmanın panelleri (A ve B, C ve D) ortak dikey ölçek kullanır; bu nedenle sparse weighted-shortest-path paneli gibi küçük değerli bir panel, grubundaki diğer panel çok daha büyük olduğunda az ayrıntı gösterebilir. Dört panel tek bir görselleştirme sayılır ve şekil yalnızca mevcut çalıştırmanın **ölçülmüş** verilerini gösterir. Bellek sonuçları tek bir kısa tabloda yer alır; notebook başka şekil içermez. Sonuçlar yalnızca deneyler çalıştırıldıktan sonra tartışılır. Notebook tamamlanmış bir sınıf materyali olarak sunulur ve geliştirme aşaması ifadeleri içermez.

**Kod bütçesi.** Satırlar fiziksel kaynak satırlarıdır; yorumlar ve boş satırlar sayılır. Aşağıdaki sayılar, son notebook'un **ölçülmüş** sayımlarıdır.

| Aşama | İçerik | Yeni hücreler | İlk plan | Onaylı sınır | Gerçekleşen |
|---|---|---:|---:|---:|---:|
| 02 | Bölüm 00–02: veri kümesi, üreteç, gösterimler | 9 | 165 | 165 | 160 |
| 03 | Bölüm 03: algoritmalar, referans, fixture'lar | 6 | 145 | 145 | 145 |
| 04 | Bölüm 04 ve 05: runtime ve bellek çalıştırmaları | 6 | 155 | 155 | 136 |
| 05 | Bölüm 06 ve 07: sonuçlar, şekil, yorumlama | 5 | 125 | 147 | 147 |
| 06 | Bölüm 08: mühendislik kararı ve son kontrol noktası | 4 | 35 | 35 | 33 |
| **Toplam** | | **30** | **625** | | **621** |

- Son notebook **621** fiziksel kod satırı içerir; bu, ilk öngörü olan 625'ten **4 daha azdır**. Aşama 02'de 5, Aşama 04'te 19, Aşama 06'da 2 satır tasarruf edildi. Aşama 05, ayrılmamış kapasiteden **22 ek satırlık** onaylı istisna kullandı.
- İlk kod hedefi olan 550–650 satıra **ulaşıldı**. Genel planlama üst sınırı 750 satırdır; dolayısıyla **129 satırlık** kapasite ayrılmamış durumdadır.
- **Yaklaşık kategori dağılımı.** İki algoritma hücresi (import'larıyla birlikte 10 ve 12. hücreler) 69 satır, bağımsız referans (13. hücredeki import ve `build_reference_distances`) yaklaşık 18 satır içerir; dolayısıyla çekirdek ve oracle yaklaşık **87** satırdır (plan: 85). Kalan **534** satır benchmark altyapısı ve destek kodudur. Bu kategori sayıları, bir hücreyi satır aralıklarına böldükleri için yaklaşıktır. Aşamaların ve notebook'un toplamları kesindir.
- 60 satırın üzerindeki kod hücreleri: hücre 7 (66 satır, gösterim kontrolleri ve fixture'lar), hücre 13 (76 satır, referans, doğrulama ve fixture'lar), hücre 16 (66 satır, benchmark yapılandırması ve yardımcılar) ve hücre 22 (65 satır, özet istatistikler ve tablolar). **Hiçbir kod hücresi 80 satırı aşmaz.**
- Her aşama kodunu depo dışında hazırladı ve notebook değiştirilmeden önce saydı. Üreteç, referans doğrulaması, tekrarlı benchmark çalıştırması ve görselleştirme, hazırlanmış sınıf gösterimleridir. Okunabilirliğe satır sınırından daha yüksek öncelik verildi; satır tasarrufu için doğrulama zayıflatılmadı.

**Rehberli kodlama odağı.** Sınıf süresi **deney tasarımına** ayrılır: karşılaştırma grupları, ölçüm sınırı, warm-up ve tekrar protokolü, ayrı bellek aşaması ve sayıların yorumlanması. Katılımcılar her algoritmayı canlı olarak yeniden yazmaz.

**Alıştırmalar.** Yalnızca Markdown içeren üç kısa alıştırmanın yanıtları notebook'ta bulunmaz. Katılımcılardan şunlar istenir:
(1) En az hop'lu rotanın minimum ağırlıklı rotadan farklı olduğu, pozitif ağırlıklı küçük bir graph'ın hop mesafelerini ve weighted shortest-path mesafelerini hesaplamak; BFS ile Dijkstra'nın neden farklı sonuç verebileceğini açıklamak ve adil biçimde karşılaştırılabilecek uygulama çiftlerini belirtmek (Bölüm 03);
(2) Matrix'i zaman ölçülen bölge içinde oluşturan, bir kez çalışan, zaman ölçümü sırasında `tracemalloc` etkinleştiren, zamanlayıcı içinde assertion yapan ve hop mesafelerini ağırlıklı mesafelerle karşılaştıran önerilmiş bir benchmark'ın metodolojik sorunlarını bulmak ve düzeltilmiş bir ölçüm sınırı önermek (Bölüm 04);
(3) Mevcut çalıştırmanın gerçek bir senaryosunu yorumlamak: geçerli bir grup içindeki daha hızlı uygulama, medyan runtime oranı, değişkenlik, bellek sonuçları, sonuçların neden evrensel üstünlük kanıtlamadığı ve hangi bellek maliyetlerinin hariç tutulduğu (Bölüm 07).

### Notebook'u çalıştırma

Notebook'u depo kökünden, `pyproject.toml` ve `uv.lock` tarafından tanımlanan **kilitli** proje ortamıyla çalıştırın (örneğin `uv sync --locked` ile kurulmuş ortam). Komutlar bu dosyaların hiçbirini değiştirmez:

```text
uv lock --check
uv run --locked --no-sync jupyter nbconvert --to notebook --execute labs/lab11/lab11_graph_algorithm_performance_benchmark.ipynb --output lab11_verified.ipynb --output-dir <a temporary directory outside the repository>
```

Etkileşimli kullanım için notebook'u
`uv run --locked jupyter lab labs/lab11/lab11_graph_algorithm_performance_benchmark.ipynb` ile açın.

Hücreleri yukarıdan aşağıya çalıştırın ("Restart & Run All"). Benchmark, keyfi hücre sırası için değil, temiz bir çalıştırma için tasarlanmıştır. Commit edilmiş notebook'un çıktıları temiz tutulur; çalıştırılmış kopyalar depo dışında olmalıdır. Ölçülen değerler makineye ve çalıştırma anına bağlıdır; dolayısıyla her çalıştırma yeni örnekler, tablolar ve yeni bir şekil verir. README beklenen zaman veya bellek çıktısı listelemez. Notebook kontrolleri belirli süreleri değil, doğruluğu, protokolü ve sayıları assertion ile kontrol eder.

## 9. Kapsam Kısıtları

- Eğitmen eşliğinde ~30 dakikalık uygulama; planlama üst sınırı 40 dakikadır (yalnızca hedef sürelerdir; doğrulanmamıştır).
- Katılımcıların tüm kodu sıfırdan yazması beklenmez.
- Altı küçük sentetik graph (64–256 vertex) ve doğruluk için küçük fixture'lar.
- Her birinde iki eşdeğer uygulama bulunan iki benchmark grubu.
- Yalnızca Markdown içeren üç kısa öğrenci alıştırması ve dört eşgüdümlü panelli tek statik şekil.
- Her ölçümden önce assertion tabanlı doğruluk doğrulaması ve kısa karmaşıklık analizi.
- Temiz bir kernel'den bağımsız çalıştırma; önceki LAB'lara bağımlılık yok.
- Yeni bağımlılık, yeni mimari, design pattern veya sınıf hiyerarşisi yok.
- Tek bir makinede, hazırlanmış girdilerle ve istatistiksel anlamlılık iddiası olmadan ölçümler.

### Metodolojik sınırlamalar

- Benchmark altı deterministic graph kullanır: üç boyut, her boyut ve yoğunluk için bir graph ve tek çalıştırma ortamı.
- Her birleşim yedi runtime örneği ve üç bellek örneği içerir. Runtime örnekleri dört çift tur ve üç tek tur örneğine ayrılır.
- Warm-up ve dönüşümlü sıra, zaman ölçümü yanlılığını azaltır ancak ortadan kaldırmaz. Zaman ölçümü gürültüsü, interpreter overhead'i ve zamanlayıcı çözünürlüğü etkileri sürer.
- Canonical edge sırası, benchmark'ın toplamadığı Bellman-Ford geçiş sayısını etkiler.
- Hazırlanmış girdinin saklama alanı, graph üretimi, gösterim oluşturma ve referans doğrulaması ölçümlerin dışındadır. `tracemalloc` toplam süreç belleğini değil, tek bir çağrı sırasındaki Python tahsislerini sayar.
- Tekrarlanabilir girdi verileri, ölçülen performansın aynı olmasını sağlamaz.
- Production ölçeğinde yük testi, distributed veya GPU çalıştırması, service-level veya kapasite sonucu yoktur.
- 30 dakikalık (en fazla 40 dakika) sınıf süresi bir planlama hedefidir ve **doğrulanmamıştır**.

## 10. Kapsam Dışı

- Gerçek bankacılık verileri
- Production service-level garantileri
- Distributed graph processing
- GPU benchmarking
- Multiprocessing benchmark'ları
- Harici performans kütüphaneleri
- Ek benchmark algoritmaları
- Hyperparameter tuning
- İstatistiksel anlamlılık iddiaları
- Production yük testi
- İşletim sistemi optimizasyonu
- Eşdeğer olmayan algoritma amaçlarının karşılaştırılması
- Mutation testing veya fault injection
- Ek bağımlılıklar

## 11. Kabul Kriterleri

Sonlu yapısal değerler ve mesafe vektörleri tam eşitlikle karşılaştırılır. **Hiçbir kabul kriteri performans üstünlüğü, runtime eşiği veya beklenen hızlanma oranı tanımlamaz.** Aşağıdaki kriterler değiştirilmemiştir. Son notebook'a göre incelemeleri tablodan sonra yer alır.

| # | Kriter | Doğrulama yöntemi |
|---|---|---|
| AC-1 | Sentetik graph üretimi deterministic'tir | Belgelenmiş seed politikasıyla (`42000640`–`42002561`) her senaryoyu iki kez üretin; aynı ağırlıklara sahip aynı canonical edge list'leri assertion ile doğrulayın; üretecin yerel bir `random.Random` örneği kullandığını ve `hash()` kullanmadığını doğrulayın |
| AC-2 | Vertex ve edge sayıları kesindir | Altı çifti `(64, 256)`, `(64, 1008)`, `(128, 512)`, `(128, 4064)`, `(256, 1024)`, `(256, 16320)`, `4V` ve `⌊V(V − 1) / 4⌋` formüllerini ve edge list'te yinelenen çift olmadığını assertion ile doğrulayın |
| AC-3 | Graph gösterimleri eşdeğerdir | Her senaryo için edge kümesini ve ağırlıkları adjacency list, matrix (yalnızca edge kümesi) ve edge list'ten türetin; ham graph'la ve birbirleriyle eşit olduklarını assertion ile doğrulayın |
| AC-4 | Kaynak erişilebilirliği ve graph sözleşmesi korunur | Vertex kimliklerinin `0`–`V − 1` olduğunu, self-loop ve yinelenen edge olmadığını, ağırlıkların 1–20 arasında tamsayı olduğunu, `i → i + 1` backbone edge'lerini ve her vertex'in kaynak `0`'dan erişilebilir olduğunu assertion ile doğrulayın |
| AC-5 | Adjacency list üzerinde BFS doğru hop mesafelerini döndürür | Altı senaryonun tümünde ve fixture'larda tam mesafe vektörünü bağımsız referansla karşılaştırın |
| AC-6 | Adjacency matrix üzerinde BFS doğru hop mesafelerini döndürür | Altı senaryonun tümünde ve fixture'larda tam mesafe vektörünü bağımsız referansla karşılaştırın ve adjacency-list sonucuyla eşitliğini assertion ile doğrulayın |
| AC-7 | Dijkstra doğru ağırlıklı mesafeleri döndürür | Stale-entry fixture'ı dahil altı senaryonun tümünde ve fixture'larda tam mesafe vektörünü bağımsız referansla karşılaştırın |
| AC-8 | Bellman-Ford doğru ağırlıklı mesafeleri döndürür | Early-termination fixture'ı dahil altı senaryonun tümünde ve fixture'larda tam mesafe vektörünü bağımsız referansla karşılaştırın ve Dijkstra sonucuyla eşitliğini assertion ile doğrulayın |
| AC-9 | Bağımsız referansla uyum sağlanır ve odaklı fixture'lar geçer | Erişilemeyen vertex'ler için `math.inf` kullanarak ham girdilerden oluşturulmuş NetworkX ile uyumu assertion ile doğrulayın; elle doğrulanmış fixture'ları kontrol edin: tek vertex, erişilemeyen vertex'ler, directed cycle, eşit derecede kısa birkaç yol, stale Dijkstra kaydı ve Bellman-Ford early termination |
| AC-10 | Runtime protokolü izlenir ve gerçek çağrı sayıları kaydedilir | 24 birleşimin her biri için 2 warm-up ve 7 ölçülen çağrıyı, dolayısıyla toplam 48 ve 168 çağrıyı assertion ile doğrulayın; her örneğin tamsayı nanosaniye olduğunu, sıralama politikasının uygulandığını ve zaman ölçülen bölgenin yalnızca algoritma çağrısını içerdiğini doğrulayın; minimum, medyan ve maksimumu raporlayın |
| AC-11 | Memory profiling ayrıdır ve gerçek çağrı sayıları kaydedilir | 24 birleşimin her biri için 3 profiling çalıştırmasını, dolayısıyla toplam 72 çalıştırmayı assertion ile doğrulayın; tracing etkinken runtime örneği toplanmadığını, tracing'in gösterimler oluşturulduktan sonra başladığını, peak okunana kadar sonucun canlı kaldığını ve her çalıştırmadan sonra tracing'in durdurulduğunu doğrulayın |
| AC-12 | Girdiler ve saklanan gösterimler değiştirilmez | Ham graph'ın ve her gösterimin algoritma çağrılarından önce ve sonra, zaman ölçülen bölgenin dışında alınan deep copy'lerini karşılaştırın |
| AC-13 | Gerçek benchmark istatistikleri, görselleştirme ve savunulabilir bir yorum vardır | 24 birleşimin tümü için minimum, medyan ve maksimumu, kısa bellek tablosunu, dört panelli tek şekli (PNG olarak doğrulanmış) ve yalnızca ölçülen değerlere dayanan, karmaşıklık kanıtı iddiasında bulunmayan, eşdeğer olmayan algoritmaları sıralamayan ve ölçüm sınırlarını belirten bir yorumu doğrulayın |
| AC-14 | Notebook temiz bir kernel'den bağımsız çalışır | Önceki notebook'ları içe aktarmadan `jupyter nbconvert --execute` ile temiz kernel'de çalıştırma |
| AC-15 | Notebook onaylı öğretim kapsamını, hücre sayısını ve kod bütçesini karşılar | Hücre sayıları Bölüm 8 hedefleri içinde; üç alıştırma, dört panelli tek şekil; kod satırları Bölüm 8'deki onaylı bütçe içinde; Bölüm 10 öğeleri mevcut değil |

### Kabul incelemesi

Son notebook'un yukarıdaki kriterlere göre incelemesi. Hücre numaraları sıfır tabanlıdır.

| # | Durum | Kanıt |
|---|---|---|
| AC-1 | PASS | Hücre 2, 3 ve 7: seed formülü ve altı seed assertion ile doğrulanır; her graph yeniden üretilip karşılaştırılır ve global random state değişmez. `hash()` çağrısının olmadığı, kaynak syntax tree taramasından belirlenir |
| AC-2 | PASS | Hücre 2, 7 ve 29: altı vertex ve edge sayısı, formüller ve yinelenen çiftlerin olmaması |
| AC-3 | PASS | Hücre 5 ve 7: altı senaryo ve fixture'lar için adjacency list'ten yeniden oluşturulan edge'ler ve matrix'ten okunan çiftler ham graph'a eşittir |
| AC-4 | PASS | Hücre 7 ve 13: vertex kimlikleri, self-loop olmaması, yinelenen edge olmaması, 1–20 arasında tamsayı ağırlıklar, backbone ve her vertex için sonlu mesafe |
| AC-5 | PASS | Hücre 10 ve 13: tam hop vektörleri, altı senaryo ve altı fixture'da NetworkX referansına eşittir |
| AC-6 | PASS | Hücre 10 ve 13: aynı kontroller ve adjacency-list sonucuyla eşitlik |
| AC-7 | PASS | Hücre 12 ve 13: stale-entry fixture'ı dahil tam ağırlıklı vektörler referansa eşittir |
| AC-8 | PASS | Hücre 12 ve 13: early-termination fixture'ı dahil aynı kontroller ve Dijkstra sonucuyla eşitlik |
| AC-9 | PASS | Hücre 13: erişilemeyen vertex'ler için `math.inf` kullanan, ham girdilerden oluşturulmuş referans ve elle yazılmış altı fixture. Bellman-Ford erken durması, önceki bir aşamada notebook dışında doğrulanmıştır |
| AC-10 | PASS | Hücre 16, 17, 22 ve 29: sayılmış 48 ve 168 çağrı; minimum, medyan ve maksimum. Örnekler, türlerine ilişkin assertion olmaksızın, oluşturulma biçimleri gereği tamsayı nanosaniyedir (`perf_counter_ns` farkları). Sıralama politikası ve zaman ölçülen bölgenin sınırı, harici bir aynı-kernel testi ve kaynağın syntax-tree kontrolüyle doğrulanmıştır; notebook bunları assertion ile kontrol etmez |
| AC-11 | PASS | Hücre 16, 19 ve 29: sayılmış 72 çağrı; her zaman ölçümlü çağrıdan önce ve aşamadan sonra tracing'in etkin olmadığı assertion ile doğrulanır; bellek aşamasında runtime örnekleri değişmez. Argümanlar oluşturulduktan sonraki başlangıç, canlı sonuç ve `try`/`finally` ile durdurma kaynak koddan belirlenir |
| AC-12 | PASS | Hücre 7, 13, 17, 19, 24 ve 29: algoritma çağrılarından sonra karşılaştırılan deep-copy snapshot'ları |
| AC-13 | PASS | Hücre 22–25: 24 özet, bellek tablosu, dört panelli tek şekil (notebook dışında PNG olarak doğrulanmış) ve sabit bir değere atıf yapmadan sınırları belirten yorum |
| AC-14 | PASS | `uv lock --check` sonrasında `uv run --locked --no-sync` altında temiz kernel'de `jupyter nbconvert --execute` ve harici doğrulama hücresiyle bir aynı-kernel çalıştırması. Notebook yalnızca standart kütüphane modülleri, NetworkX ve Matplotlib'i içe aktarır |
| AC-15 | Onaylı istisnayla PASS | 30 hücre (15 Markdown, 15 kod), üç alıştırma, dört panelli tek şekil ve hiçbir Bölüm 10 öğesi yok. 621 kod satırı, 125 yerine 147 satırlık onaylı Aşama 05 istisnası dahil aşama bütçelerine uyar ve ilk 550–650 hedefi içindedir |

**Doğrulanmayanlar:** palet doğrulayıcısı (Node.js mevcut değil), JupyterLab ve HTML'de render (formüller dahil), tam erişilebilirlik uyumu ve sınıf süresi.

## 12. Geliştirme Yol Haritası

| Aşama | Açıklama | Durum |
|---|---|---|
| Aşama 01 | İş Problemi ve Kapsam | Tamamlandı |
| Aşama 02 | Sentetik Veri Kümesi ve Graph Gösterimleri | Tamamlandı |
| Aşama 03 | Algoritma Uygulamaları ve Bağımsız Doğruluk | Tamamlandı |
| Aşama 04 | Runtime ve Bellek Benchmark Çalıştırması | Tamamlandı |
| Aşama 05 | Sonuçlar, Görselleştirme ve Karmaşıklık Yorumu | Tamamlandı |
| Aşama 06 | Mühendislik Kararı ve Son Doğrulama | Tamamlandı |

Bir sonraki aşama başlamadan önce her aşama onaylandı. Aşama 05 kod bütçesi istisnası (125 yerine 147 satır) açıkça onaylandı.

## 13. Beklenen Öğrenme Çıktıları

Katılımcılar:

- Yerel bir rastgele sayı üreteci ve belgelenmiş seed politikasıyla deterministic sentetik benchmark veri kümesi üretebilir; seed'ler için neden `hash()` kullanılmadığını açıklayabilir.
- Sparse ve dense graph yapılarını gerçek edge sayılarıyla karşılaştırabilir.
- Tek bir ham graph'tan adjacency list, adjacency matrix ve edge list oluşturabilir; saklama karmaşıklıklarını belirtebilir.
- BFS, binary heap ve stale-entry atlama ile Dijkstra, early termination ile Bellman-Ford uygulayabilir; her birinin ne döndürdüğünü açıklayabilir.
- Tam mesafe vektörlerini bağımsız bir referansa karşı doğrulayabilir ve herhangi bir ölçümden önce doğruluğu ortaya koyabilir.
- Adil karşılaştırma grupları tanımlayabilir: dört algoritmanın sıralaması yerine iki eşdeğer uygulama çifti.
- Kontrollü ölçüm sınırları tasarlayabilir; üretim, oluşturma, doğrulama, yazdırma ve çizimin neden zaman ölçülen bölgenin dışında kaldığını açıklayabilir.
- Warm-up turları ve dönüşümlü sırayla tekrarlı runtime örnekleri toplayabilir; zaman ölçümü gürültüsünün kaynaklarını açıklayabilir.
- Ayrı bir aşamada incremental peak traced allocations için profiling yapabilir; bunların neden süreç belleği veya girdi saklama alanı olmadığını açıklayabilir.
- Minimum, medyan, maksimum ve göreli aralığı yorumlayabilir; grup içi runtime oranlarını ve gözlenen ölçeklenme oranlarını hesaplayabilir.
- Dijkstra'nın stale heap kayıtları ve Bellman-Ford'un geçiş sayısı dahil teorik karmaşıklığı ölçülmüş performanstan ayırabilir; üç boyutun ve birleşim başına tek graph'ın neden bir karmaşıklık sınıfını kanıtlayamayacağını açıklayabilir.
- Tek bir deneyi sıralamaya veya hızlanma vaadine dönüştürmeden kanıta dayalı mühendislik kararları verebilir.

