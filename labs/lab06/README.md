# LAB 06 — Payment Routing Optimizasyonu

## 1. Genel Bakış

| Öğe | Değer |
|---|---|
| Lab | 06 |
| Başlık | Payment Routing Optimizasyonu |
| Oturum | Gün 02 — Oturum 06 |
| Konu | Single-Source Shortest Paths: Dijkstra, Bellman-Ford ve Negative Cycle'lar |
| Dil | Python 3.12 |
| Biçim | Jupyter Notebook, eğitmen eşliğinde |
| Notebook | `labs/lab06/lab06_payment_routing_optimization.ipynb` |
| Hedef Uygulama Süresi | ~30 dakika (90 dakikalık bir oturum içinde); doğrulanmamış planlama hedefidir, gerçek bir sınıfta henüz doğrulanmadı |
| Veri | Tamamen sentetik |

Bu lab, weighted directed graph olarak modellenmiş küçük bir bankalar arası ödeme ağında
toplam maliyeti en düşük rotaları bulur. Katılımcılar Dijkstra's Algorithm ve Bellman-Ford'u uygular,
predecessor eşlemelerinden rotaları yeniden oluşturur; negative edge weight ve negative cycle'ların
kullanılabilecek algoritmayı hangi durumlarda değiştirdiğini öğrenir.

Lab, LAB 01–LAB 05'ten bağımsızdır. Matematiksel bir shortest path alıştırmasıdır;
production payment routing motoru değildir.

## 2. İş Problemi

Gönderen banka; muhabir bankalar, ödeme merkezleri, takas bankaları ve mutabakat sağlayıcılarından
oluşan ağ üzerinden alıcı bankaya ödeme göndermelidir. Her directed hop'un sentetik
integer routing maliyeti vardır. Amaç, gönderen bankadan alıcı bankaya
**toplam maliyeti en düşük rotayı** bulmaktır.

Lab şu soruları yanıtlar:

- Minimum maliyetli ödeme rotası nedir?
- Minimum hop içeren rota her zaman minimum maliyetli rota mıdır?
- Edge maliyetindeki değişiklikler seçilen rotayı nasıl etkiler?
- Hangi shortest path algoritması negative edge weight destekler?
- Erişilemeyen hedefler nasıl temsil edilmelidir?
- Erişilebilir negative cycle'lar sonlu bir shortest-walk çözümünü neden geçersiz kılar?

### Maliyet modeli

Net routing maliyeti = normalize edilmiş temel maliyet − sentetik teşvik.

Tüm ağırlıklar **sentetik integer maliyet skorlarıdır**. Gerçek transfer ücretlerini veya
para tutarlarını temsil etmez. Negatif ağırlık, sentetik teşvikin o hop'un normalize edilmiş
temel maliyetini aştığı anlamına gelir.

### Varsayımlar

- Edge maliyetleri toplanabilirdir.
- Edge maliyetleri seçilen path'ten bağımsızdır.
- Edge maliyetleri her algoritma çalıştırması boyunca sabittir.
- Kapasite, maksimum hop veya likidite kısıtları yoktur.
- Ödeme gerçekleştirilmez.

Bu, **matematiksel bir shortest path problemidir**; production payment routing motoru değildir.

## 3. Öğrenme Hedefleri

Bu lab sonrasında katılımcılar:

- Ödeme ağını adjacency ve edge-list gösterimleriyle weighted directed graph olarak modelleyebilir.
- Yapısal girdi doğrulamasını algoritmaya özgü ağırlık doğrulamasından ayırabilir.
- Edge relaxation, distance ve predecessor state ile strict improvement kavramlarını açıklayabilir.
- Lazy deletion kullanan heap tabanlı Dijkstra uygulayıp neden negatif olmayan ağırlıklar gerektirdiğini açıklayabilir.
- Early termination ve son negative-cycle detection geçişi içeren iterative Bellman-Ford uygulayabilir.
- Minimum hop sayısıyla minimum weighted path maliyetini ayırt edebilir.
- Erişilemeyen vertex'leri tutarlı biçimde `math.inf` ile temsil edebilir.
- Predecessor eşlemesinden rota oluşturup doğrulayabilir.
- Erişilebilir negative cycle'ın sonlu shortest distance değerlerini neden tanımsız yaptığını açıklayabilir.
- Her aşamanın zaman ve alan karmaşıklığını belirtebilir.
- İki algoritma arasında iş yüküne dayalı mühendislik kararı verebilir.

## 4. Ön Koşullar

- Python temelleri: fonksiyonlar, listeler, sözlükler, kümeler, tuple'lar.
- LAB 02'deki graph terminolojisi (vertex, directed edge, adjacency list, erişilebilirlik ve
  breadth-first minimum hop sayısı).
- LAB 04'teki directed graph, cycle ve DAG terminolojisi.
- LAB 03–LAB 05'teki Dynamic Programming ve state-transition terminolojisi (state, base case,
  transition, işleme sırası).
- Ortam: `pyproject.toml` içinde zaten tanımlı Python 3.12, JupyterLab, NetworkX ve Matplotlib.
- Bağımlılık değişikliği gerekmez.

LAB 02 ve LAB 04; Dijkstra, Bellman-Ford ve weighted shortest path konularını özellikle bu lab'a bırakmıştır.

## 5. Sentetik Veri Kümesi Sözleşmesi

### Vertex kayıtları

| Düğüm Kimliği | Düğüm Adı |
|---|---|
| A | Originating Bank |
| B | Correspondent Bank |
| C | Regional Payment Hub |
| D | Clearing Bank |
| E | Settlement Provider |
| F | Beneficiary Bank |
| G | Unreachable Payment Provider |

### Directed edge kayıtları

| Kaynak | Hedef | Ağırlık |
|---|---|---:|
| A | B | 8 |
| A | C | 2 |
| B | D | 2 |
| B | E | 8 |
| C | B | 3 |
| C | D | 9 |
| C | F | 15 |
| D | C | 6 |
| D | E | 1 |
| D | F | 6 |
| E | F | 2 |
| G | F | 1 |

Kayıt gösterimleri:

- Zorunlu `node_id` ve `node_name` alanlarıyla `nodes: list[dict]`.
- Zorunlu `source`, `destination` ve `weight` alanlarıyla `edges: list[dict]`.

Tüm kayıtlar sentetiktir.

### Beklenen ana graph

| Özellik | Değer |
|---|---|
| Vertex'ler | 7 |
| Directed edge'ler | 12 |
| Kaynak | `A` |
| Hedef | `F` |
| `A`'dan erişilebilen vertex'ler | 6 (`A`, `B`, `C`, `D`, `E`, `F`) |
| `A`'dan erişilemeyen vertex | `G` |

**Graph bir DAG değildir.** `C → D → C` (maliyet 6 + 9 = 15) ve
`B → D → C → B` (maliyet 2 + 6 + 3 = 11) directed cycle'larını içerir. `C` ve `D` arasında
izin verilen ters yönlü edge'ler de vardır. Dolayısıyla topological order yoktur ve LAB 04'teki
DAG dynamic programming uygulanamaz.

**Dışarı çıkan `G → F` edge'ine rağmen `A`'dan `G`'ye erişilemez.** Erişilebilirlik,
kaynaktan itibaren edge yönlerini izler. `G`'ye giren edge olmadığından `A`'dan başlayan hiçbir rota
oraya ulaşamaz. Dışarı çıkan edge, `G`'yi `A`'dan erişilebilir yapmaz; `F`'yi `G`'den erişilebilir yapar.

### Girdi doğrulama sözleşmesi

Yapısal doğrulama (`validate_graph_inputs`):

| Girdi | Kural |
|---|---|
| Düğüm kayıtları | Liste olmalıdır; boş düğüm veri kümesi reddedilir |
| Her düğüm kaydı | Zorunlu `node_id` ve `node_name` alanlarını içeren sözlük olmalıdır |
| Kimlikler ve adlar | Boş olmayan string'ler; yalnızca boşluk içeren değerler reddedilir |
| Düğüm kimlikleri | Benzersiz ve büyük/küçük harfe duyarlı; sessizce normalize edilmez |
| Edge kayıtları | Liste olmalıdır; boş edge listesi geçerlidir |
| Her edge kaydı | Zorunlu `source`, `destination` ve `weight` alanlarını içeren sözlük olmalıdır |
| Uçlar | Mevcut düğümlere referans veren boş olmayan string'ler |
| Ağırlıklar | Integer; boolean ve floating-point ağırlıklar reddedilir |
| Ağırlık işareti | Pozitif, sıfır ve negatif ağırlıkların tümü yapısal olarak geçerlidir |
| Yinelenen directed edge'ler | Reddedilir (yinelenen `(source, destination)` çifti) |
| Self-loop'lar | Reddedilir; dolayısıyla her cycle en az iki vertex içerir |
| Ters yönlü edge'ler | İzin verilir |
| Bilinmeyen ek alanlar | Yok sayılabilir |

Geçersiz girdiler `ValueError` üretir; özgün veri kümeleri değişmeden kalır.

**Yapısal doğrulama algoritmaya özgü ağırlık doğrulamasından ayrıdır.** Negatif ağırlık yapısal
girdi hatası değildir: geçerli bir edge'dir. Yalnızca Dijkstra, kendi negatif olmayan ağırlık
sözleşmesi gereği bunu reddeder. Bellman-Ford kabul eder; yalnızca erişilebilir negative cycle'ı reddeder.

### Bağımsız ground truth (başlangıç veri kümesi)

Uygulamalardan bağımsız olarak, `A`'dan `F`'ye tüm simple route'ların exhaustive enumeration'ı
ve ayrı bir çalışma notundaki Bellman-Ford hesabıyla türetilmiştir.

| Düğüm | Distance | Predecessor |
|---|---:|---|
| A | 0 | None |
| B | 5 | C |
| C | 2 | A |
| D | 7 | B |
| E | 8 | D |
| F | 10 | E |
| G | Infinity | None |

`A`'dan `F`'ye tek minimum maliyetli rota `A → C → B → D → E → F` olur;
maliyeti 2 + 3 + 2 + 1 + 2 = 10 ve hop sayısı 5'tir. Diğer dokuz simple `A → F` rotasının maliyeti 13–31 arasındadır.

**Minimum hop sayısı ile minimum weighted maliyet karşılaştırması.** `A → C → F` rotası yalnızca
2 hop içerir (minimum); ancak maliyeti 2 + 15 = 17'dir. Breadth-first search gibi hop saymak,
ağırlıkları yok sayar. En ucuz rota 5 hop kullanır.

### Routing maliyeti duyarlılık senaryoları

Her senaryo başlangıç edge veri kümesinin deep copy'sinden başlar ve yalnızca
`C → D` ağırlığını değiştirir. Her senaryo tam yeniden hesaplamadır; dynamic shortest path bakımı değildir.

| Senaryo | `C → D` ağırlığı | Edge geçerliliği | Dijkstra | Bellman-Ford |
|---|---:|---|---|---|
| A: Başlangıç | 9 | Tüm ağırlıklar negatif olmayan | Distance değerlerini hesaplar | Distance değerlerini hesaplar; ikisi uyuşur |
| B: Negatif edge, negative cycle yok | −4 | Bir negatif edge | Graph'ı reddeder | Geçerli distance değerlerini hesaplar |
| C: Erişilebilir negative cycle | −7 | Bir negatif edge | Negatif edge'i reddeder | Erişilebilir negative cycle'ı reddeder |

**Senaryo B** (`C → D → C` cycle'ının maliyeti −4 + 6 = 2'dir; negatif değildir):

| Düğüm | A | B | C | D | E | F | G |
|---|---:|---:|---:|---:|---:|---:|---|
| Distance | 0 | 5 | 2 | −2 | −1 | 1 | Infinity |

Beklenen rota `A → C → D → E → F` olur; maliyet 2 − 4 + 1 + 2 = 1, hop sayısı 4'tür. Diğer cycle
`B → D → C → B`, değişen edge'i kullanmaz ve maliyeti 11 kalır; dolayısıyla graph'ta negative cycle yoktur.

**Senaryo C** (`C → D → C` cycle'ının maliyeti −7 + 6 = −1'dir; negatiftir): doğrudan
`A → C → D → E → F` walk'ının maliyeti 2 − 7 + 1 + 2 = −2 olur; cycle çevresindeki her ek tur,
`F`'ye giden walk maliyetini 1 azaltır (−3, −4, −5, ...); dolayısıyla sonlu minimum-walk sonucu yoktur. Cycle,
`B`, `C`, `D`, `E` ve `F`'ye ulaşır; `A` veya `G`'ye ulaşamaz. Özel Dijkstra negatif
ağırlığı reddeder, özel Bellman-Ford `ValueError`, NetworkX Bellman-Ford ise
`NetworkXUnbounded` üretir. API kısmi sonuç döndürmez.

Her senaryoda özgün veri kümeleri ve graph eşlemeleri değişmeden kalmalıdır.

## 6. Graph Modelleme Sözleşmesi

Simple weighted directed graph: self-loop, yinelenen directed edge ve parallel edge yoktur.

| Gösterim | Tip | Amaç |
|---|---|---|
| Adjacency eşlemesi | `dict[str, list[tuple[str, int]]]` | Dijkstra; her tuple `(destination, weight)` biçimindedir |
| Canonical edge list | `list[tuple[str, str, int]]` | Bellman-Ford; her tuple `(source, destination, weight)` biçimindedir |

Gereksinimler:

- Adjacency eşlemesi, isolated vertex'ler ve dışarı çıkan edge'i olmayan vertex'ler dahil
  **her** vertex'i içerir.
- Directed edge semantiği korunur.
- Eşleme anahtarları leksikografik, adjacency girdileri hedefe göre sıralanır.
- Canonical edge kayıtları önce kaynağa, sonra hedefe göre sıralanır.
- Özgün düğüm ve edge kayıtları değiştirilmez.

**Adjacency list neden Dijkstra'ya uygundur?** Vertex heap'ten çıkarıldıktan sonra algoritma yalnızca
o vertex'in dışarı çıkan edge'lerine ihtiyaç duyar. Adjacency list bunları doğrudan verir;
dolayısıyla her edge toplamda bir kez okunur.

**Edge list neden Bellman-Ford'a uygundur?** Her geçiş, vertex sırasından bağımsız olarak *tüm*
edge'lerde relaxation yapar. Düz ve sıralı edge listesi bunun doğal yapısıdır ve işleme sırasını
açık hale getirir.

## 7. Algoritma Seçimi

### Shortest path state sözleşmesi

İki algoritma da **her** vertex için single-source shortest distance hesaplar.

| State | Tip |
|---|---|
| `distances` | `dict[str, int \| float]` |
| `predecessors` | `dict[str, str \| None]` |

Fonksiyon sözleşmeleri:

| Fonksiyon | İmza | Döndürdüğü |
|---|---|---|
| Yapısal doğrulama | `validate_graph_inputs(nodes, edges)` | `None`; `ValueError` üretir |
| Graph oluşturma | `build_weighted_graph(nodes, edges)` | `(graph, canonical_edges)` |
| Dijkstra | `dijkstra(graph, source)` | `(distances, predecessors)` |
| Bellman-Ford | `bellman_ford(graph, canonical_edges, source)` | `(distances, predecessors)` |
| Path reconstruction | `reconstruct_path(source, target, distances, predecessors)` | `list[str]` |
| Rota maliyeti | `calculate_path_cost(graph, path)` | `int \| None` |
| Referans graph | `build_reference_graph(nodes, edges)` | `nx.DiGraph` |

Başlatma: kaynak distance değeri 0, diğer tüm distance değerleri `math.inf`, tüm predecessor'lar
`None` olur. Sonlu distance değerleri kesin integer olarak kalır.

**Relaxation.** `distance[u]` sonluysa ve `distance[u] + weight(u, v) < distance[v]` ise
`distance[v]` güncellenir ve `predecessor[v] = u` atanır. **Yalnızca strict improvement** kullanın:
eşit distance veren aday predecessor'ı değiştirmez.

Determinizm, deterministik graph sıralamasından ve algoritmaya özgü işleme kurallarından gelir.
Birden fazla eşit maliyetli shortest path varsa algoritmalar farklı predecessor'lar **seçebilir**;
yalnızca shortest distance değerleri aynı olmalıdır. Bilinmeyen veya string olmayan kaynak kimliği
`ValueError` üretir; tip aramadan önce kontrol edilir.

### Dijkstra's Algorithm

Seçilen: `heapq` min-heap kullanan iterative Dijkstra.

- Heap girdileri `(distance, node_id)` biçimindedir; eşit distance değerlerinde kimliğe göre sıralanır.
- İşlemeden önce, kaynaktan erişilemeyen bileşendeki edge dahil, verilen graph'taki
  **herhangi bir** negatif edge reddedilir.
- Sıfır ağırlıklı edge'ler desteklenir.
- Dışarı çıkan adjacency girdileri sıralı düzenlerinde strict relaxation ile işlenir.
- Yinelenen heap girdilerine izin verilir. Çıkarılan girdinin distance değeri vertex'in güncel
  distance değerinden büyükse girdi stale'dir ve atlanır.
- Girdi graph eşlemeleri korunur.
- Arama, hedef ilk keşfedildiğinde **durmaz**: tüm erişilebilir vertex'lerin distance değerlerini
  hesaplar; erişilemeyen distance değerleri `math.inf` kalır.

**Neden negatif olmayan ağırlık gerekir?** Dijkstra, vertex heap'ten çıkarıldığında onu kesinleştirir;
çünkü her edge negatif olmayan değer ekliyorsa kalan hiçbir path daha ucuz olamaz. Negatif
edge bu gerekçeyi bozar: daha sonra işlenen vertex üzerinden geçen path, önceden kesinleştirilmiş
vertex'in distance değerini azaltabilir. Belirli veri kümesi tesadüfen doğru sonuç verse bile
sözleşme negatif edge'leri baştan reddeder.

### Bellman-Ford Algorithm

Seçilen: canonical edge list üzerinde iterative Bellman-Ford.

- Tüm distance ve predecessor değerlerini başlatın.
- Edge'leri canonical sırada işleyerek en fazla V − 1 tam geçiş yapın.
- Kaynak distance değeri sonsuz olan edge'i atlayın.
- Strict relaxation uygulayın.
- Tam geçişte değişiklik olmazsa erken sonlandırın. Bu geçiş, hiçbir edge'de relaxation
  yapılamayacağını zaten kanıtlar; erken çıkıştan sonra son detection geçişi gerekmez.
- Aksi halde son detection geçişini yapın: herhangi bir edge'de hâlâ relaxation mümkünse
  kaynaktan erişilebilir negative cycle vardır.
- Seçilen kaynaktan erişilebilir negative cycle `ValueError` üretir. Kısmi sonuç
  döndürülmez.
- Kaynaktan erişilemeyen bileşendeki negative cycle **reddedilmez**;
  çünkü kaynak distance değeri sonsuz olan edge'ler atlanır.
- Girdi graph eşlemeleri korunur.
- **Gösterim tutarlılığı ön koşulu.** `graph` vertex kümesini, `canonical_edges`
  edge'leri sağlar. İkisi aynı `build_weighted_graph` çağrısından gelmelidir. Fonksiyon
  tutarlılıklarını yeniden doğrulamaz; bağımsız değiştirilmiş gösterimler uyuşmayabilir.

API, herhangi bir erişilebilir negative cycle varsa ihtiyatlı biçimde single-source sonucun
**tamamını** reddeder. Erişilebilir negative cycle her hedefi etkilemek zorunda değildir (Senaryo C'de
`B`–`F` etkilenir, `A` etkilenmez). Hedef bazında negative-cycle yayılımı bu lab'ın kapsamı dışındadır.

### Path reconstruction

Seçilen algoritmanın predecessor eşlemesinden rotayı yeniden oluşturun.

- Kaynak hedefe eşitse `[source]`, hedef erişilemezse `[]` döner.
- Bilinmeyen veya string olmayan kaynak ya da hedef `ValueError` üretir.
- Predecessor referanslarını hedeften geriye izleyin, sonra toplanan rotayı bir kez ters çevirin.
- Hatalı predecessor zincirini (eksik, bilinmeyen veya erişilemeyen predecessor ya da cycle)
  sonsuz döngü yerine `ValueError` ile reddedin. Bu savunmacı kontroller rotanın
  optimal olduğunu kanıtlamaz.
- Rota maliyeti ayrı fonksiyondur. `calculate_path_cost`, ardışık rota vertex'lerinin mevcut
  directed edge'ler oluşturduğunu doğrular (aksi halde `ValueError`) ve ağırlıkların kesin integer
  toplamını döndürür. Boş rotanın maliyeti `None`, tek vertex'li rotanın maliyeti 0'dır. Çağıran,
  maliyeti hesaplanan sonlu distance ile karşılaştırır.
- Girdi eşlemeleri korunur.

Tüm shortest path'leri listelemeyin. Eşit derecede optimal farklı rotalar geçerli olabilir.

### Edge case stratejisi

Küçük deterministik fixture'lar şunları kapsar:

- Tek vertex, boş edge listesi ve isolated vertex.
- Erişilemeyen hedef ve kaynağın hedefe eşit olması.
- Sıfır ağırlıklı edge'ler ve sıfır ağırlıklı cycle.
- Eşit maliyetli shortest path'ler.
- Stale heap girdileri.
- Negative cycle olmayan negatif edge ve erişilebilir negative cycle.
- **Erişilemeyen negative cycle**: Bellman-Ford kabul eder; Dijkstra genel negatif olmayan
  ağırlık sözleşmesi gereği reddeder.
- Geçersiz kaynak ve hedef kimlikleri.
- Girdi değişikliğine karşı koruma.

### Bağımsız referans doğrulama stratejisi

Mevcut NetworkX bağımlılığı sonuçları doğrular.

- Tüm vertex'leri dahil ederek ham kayıtlardan doğrudan ayrı `nx.DiGraph` oluşturun. Özel
  graph builder'ı yeniden kullanmayın.
- Negatif olmayan graph'larda Dijkstra distance değerlerini
  `nx.single_source_dijkstra_path_length` ile karşılaştırın.
- Bellman-Ford distance değerlerini `nx.single_source_bellman_ford_path_length` ile karşılaştırın.
- NetworkX'in erişilemez olduğu için dahil etmediği vertex'leri `math.inf` olarak normalize edin.
- Özel yeniden oluşturulmuş rotaları edge uygunluğu ve toplam maliyetle doğrulayın. Eşit maliyetli
  alternatiflerde aynı rotanın seçilmesi **gerekmez**.
- Erişilebilir negative cycle, NetworkX bunun için `NetworkXUnbounded` ürettiğinden bağımsız
  doğrulanır. Erişilemeyen negative cycle NetworkX'i durdurmaz; böylece bu cycle'ın
  Bellman-Ford sonucunu geçersiz kılmadığı doğrulanır. `nx.negative_edge_cycle` geneldir;
  erişilebilirlik kararlarında kullanılmaz.
- Referans fonksiyonları özel shortest path algoritmalarını çağırmamalıdır.
- NetworkX yinelenen edge'in üzerine sessizce yazar; bu nedenle referans builder, yinelenen directed
  edge'i açıkça reddeder.
- Referans Dijkstra yalnızca tüm ağırlıkları negatif olmayan graph'larda çalışır. NetworkX genel
  negatif ağırlık reddetme sözleşmesini uygulamaz; bu sözleşme özel algoritmada
  doğrulanır.

Her iki graph builder da `validate_graph_inputs` çağırır; bu nedenle referans ortak yapısal
doğrulayıcıyı bağımsız doğrulamaz. Notebook hangi bileşenlerin ortak olduğunu belirtir.

### Karmaşıklık sözleşmesi

Gösterim: V vertex sayısı, E directed edge sayısıdır. Sınırlar; hashing'in beklenen sabit
zamanda, kimlik karşılaştırmaları ve integer aritmetiğinin sabit maliyetle çalıştığını varsayar.

| Bileşen | Zaman | Alan |
|---|---|---|
| Graph oluşturma (sıralamadan önce) | Beklenen O(V + E) | O(V + E) |
| Vertex sıralama | O(V log V) | — |
| Adjacency list sıralama | O(Σ d(v) log d(v)) | — |
| Canonical edge sıralama | O(E log E) | — |
| Dijkstra (tamamı) | Simple graph'lar için O((V + E) log V), V ≥ 2 | O(V) state, en kötü durumda O(E + 1) heap, toplam O(V + E) |
| Bellman-Ford (relaxation) | En kötü durumda O(VE) | O(V) ek state |
| Bellman-Ford (tamamı) | O(V + E + VE) | Girdi hariç O(V) ek state |
| Path reconstruction | En kötü durumda O(V) | O(V) çıktı ve savunmacı doğrulama |

Notlar:

- Dijkstra en fazla E + 1 heap eklemesi yapar; kaynak bir kez, her başarılı relaxation için
  bir girdi eklenir. Lazy heap bu nedenle V'den fazla girdi tutabilir; V varsaymayın.
  Tam sınır, başlatmayı ve O(V + E) negatif olmayan edge
  doğrulamasını içerir.
- Bellman-Ford en fazla V − 1 relaxation geçişi ve bir detection geçişi yapar; en kötü durumda
  O(VE) olur. Early termination birçok girdide yararlıdır ancak en kötü durum sınırını iyileştirmez.
- Simple graph'ta adjacency sıralaması için d(v) ≤ V − 1 olduğundan toplam O(E log V)'dir. E ≥ 1 için,
  V ≥ 2 olduğunda E edge'i sıralamak O(E log E) = O(E log V) sürer.
- Path reconstruction en fazla V − 1 predecessor izler. `calculate_path_cost` adjacency
  list'leri tarar; simple route için sınırı O(V + E)'dir. Bu sınır, yinelenen vertex'ler
  içeren keyfi walk'lara uygulanmaz.
- Bellman-Ford'un O(V) ek state'i döndürülen distance ve predecessor eşlemeleridir.
  Bunların dışında O(1) çalışma alanı gerekir.
- Arbitrary-precision integer'lar çok büyük değerlerde sabit maliyetli değildir. 10^400
  yakınındaki ağırlıklara sahip fixture yalnızca doğruluğu kontrol eder.
- Boş edge ve tek vertex durumları yalnızca O(V) başlatma veya V = 1 ise sabit iş gerektirir;
  logaritmik sınırlar V ≥ 2 için verilmiştir.
- Referans doğrulaması ve notebook assertion'ları algoritma sınırlarına dahil değildir.
  Ampirik performans veya bellek benchmark'ı yapılmaz.

## 8. Notebook Yapısı

| Bölüm | Konu |
|---|---|
| 00 | Öğrenme Hedefleri ve İş Problemi |
| 01 | Sentetik Ödeme Ağı Veri Kümesi |
| 02 | Weighted Directed Graph Modelleme |
| 03 | Dijkstra's Algorithm |
| 04 | Bellman-Ford Algorithm ve Negative Cycle'lar |
| 05 | Path Reconstruction ve Routing Görselleştirmesi |
| 06 | Routing Maliyeti Duyarlılık Analizi |
| 07 | Doğruluk ve Karmaşıklık Analizi |
| 08 | Mühendislik Kararı |

Notebook yolu: `labs/lab06/lab06_payment_routing_optimization.ipynb`.
Hedef boyut: 15–20'si çalıştırılabilir kod hücresi olmak üzere toplam 25–35 hücre, üç kısa öğrenci
alıştırması ve bir statik routing graph görselleştirmesi. Tamamlanan notebook 34 hücre (17
Markdown, 17 kod), üç öğrenci alıştırması ve bir statik routing görselleştirmesi içerir. Tamamlanmış
bir sınıf materyali olarak sunulmalı, geliştirme aşaması ifadeleri **içermemelidir**.

Bölüm 08 ana sonuçları özetleyen son kontrol hücresiyle biter. Bu hücre
**Restart & Run All** işleminin yerini almaz.

### Notebook'u çalıştırma

Proje ortamı kurulduktan sonra (`uv sync`) notebook'u depo kökünden çalıştırın:

```text
uv run jupyter lab labs/lab06/lab06_payment_routing_optimization.ipynb
```

Hücreleri yukarıdan aşağıya çalıştırın ("Restart & Run All"); sonraki hücreler önceki değişkenleri yeniden kullanır.
Headless çalıştırma için:

```text
uv run jupyter nbconvert --to notebook --execute labs/lab06/lab06_payment_routing_optimization.ipynb --output-dir <directory outside the repository>
```

Commit edilen notebook'un çıktıları temizlenmiş olarak tutulur.

## 9. Kapsam Kısıtları

- Eğitmen eşliğinde ~30 dakikalık yönlendirmeli uygulama (yalnızca hedef süre; doğrulanmadı).
- Katılımcıların tüm kodu sıfırdan yazması beklenmez.
- Küçük, statik, sentetik veri kümesi (7 düğüm, 12 edge) ve edge case'ler için küçük fixture'lar.
- Üç kısa öğrenci alıştırması ve bir statik görselleştirme.
- Assertion tabanlı temel doğruluk doğrulaması ve kısa karmaşıklık analizi.
- Temiz kernel'den bağımsız çalıştırma; önceki LAB'lara bağımlılık yoktur.
- Yeni bağımlılık, mimari, design pattern veya sınıf hiyerarşisi yoktur.
- Constrained routing LAB 07'ye, multi-constraint routing LAB 08'e ayrılmıştır.

## 10. Kapsam Dışı

- Gerçek müşteri veya banka işlem verileri
- Gerçek ödeme gerçekleştirme
- Gerçek ödeme ücretleri ve para birimi dönüştürme
- Düzenleyici payment routing gereksinimleri
- Likidite yönetimi
- Capacity-constrained routing
- Maximum-hop-constrained routing
- Multi-objective optimization
- Multi-constraint optimization
- Minimum-cost flow
- Maximum flow
- K-shortest paths
- All-pairs shortest paths
- Floyd-Warshall
- Johnson's Algorithm
- A* search
- Dynamic shortest path güncellemeleri
- Hedef bazında negative-cycle etkisi yayılımı
- Tüm shortest route'ları listeleme
- Multigraph ve parallel-edge modelleme
- Production ölçeğinde performans veya bellek doğrulaması
- API veya veritabanı entegrasyonu
- Yeni bağımlılıklar

## 11. Kabul Kriterleri

Sonlu integer distance değerleri tam eşitlikle karşılaştırılır. Erişilemeyen distance değerleri tutarlı biçimde `math.inf` kullanır.

| # | Kriter | Doğrulama yöntemi |
|---|---|---|
| AC-1 | Geçersiz düğüm ve edge kayıtları `ValueError` üretir | Liste olmayan girdi, sözlük olmayan kayıt, eksik alan, yinelenen, boş veya yalnızca boşluk içeren kimlik/ad, bilinmeyen uç, boolean veya floating-point ağırlık, yinelenen directed edge, self-loop ve boş düğüm veri kümesi için `ValueError` assertion'ı |
| AC-2 | Weighted directed graph bağımsız yapısal ground truth ile eşleşir | 7 vertex, 12 directed edge, kaynak `A`, 6 erişilebilir vertex ve erişilemeyen `G` vertex'i için assertion |
| AC-3 | Deterministik adjacency ve edge gösterimleri tüm vertex'leri korur | Sıralı anahtar, adjacency girdisi ve canonical edge ile isolated ve sink vertex'lerin eşlemede yer alması için assertion |
| AC-4 | Dijkstra beklenen başlangıç shortest distance değerlerini hesaplar | Başlangıç ground truth tablosuyla tam eşitlik karşılaştırması |
| AC-5 | Bellman-Ford beklenen başlangıç shortest distance değerlerini hesaplar | Başlangıç ground truth tablosuyla tam eşitlik karşılaştırması |
| AC-6 | İki algoritma uygulanabilir negatif olmayan graph'larda uyuşur | Başlangıç ve küçük negatif olmayan fixture'lardaki distance değerlerini karşılaştırma |
| AC-7 | Path reconstruction uygulanabilir minimum maliyetli rotalar döndürür | `A → C → B → D → E → F`, edge varlığı ve rota ağırlığının distance'a eşitliği için assertion |
| AC-8 | Erişilemeyen hedefler ve kaynak-hedef eşitliği doğru ele alınır | `G` için `[]`, kaynak için `[source]`, erişilemeyen distance için `math.inf` assertion'ı |
| AC-9 | Dijkstra negative edge weight değerlerini reddeder | Senaryo B ve C ile erişilemeyen bileşendeki negatif edge için `ValueError` assertion'ı |
| AC-10 | Bellman-Ford negative cycle içermeyen negatif edge'leri doğru ele alır | Senaryo B'yi ground truth distance değerleri ve `A → C → D → E → F` rotasıyla karşılaştırma |
| AC-11 | Erişilebilir negative cycle'lar reddedilir; erişilemeyenler algoritma sözleşmelerine göre ele alınır | Senaryo C'de Bellman-Ford için `ValueError`; erişilemeyen negative cycle'ı Bellman-Ford'un kabul edip Dijkstra'nın reddetmesi için assertion |
| AC-12 | Bağımsız NetworkX doğrulaması shortest distance ve rota uygunluğunu doğrular | Ayrı oluşturulmuş `nx.DiGraph` üzerinden NetworkX single-source sonuçlarıyla karşılaştırma; rota edge ve maliyetlerini doğrulama |
| AC-13 | Özgün veri kümeleri ve graph eşlemeleri değişmeden kalır | Her işlem öncesi ve sonrası deep copy'leri karşılaştırma |
| AC-14 | Notebook, önceki LAB'lardan bağımsız olarak temiz kernel'den başarıyla çalışır | `jupyter nbconvert --execute` ile temiz kernel çalıştırması |
| AC-15 | Notebook onaylı sınıf kapsamı içinde kalır | Hücre sayıları Bölüm 8 hedefleri içinde; Bölüm 10 öğeleri yok |

## 12. Geliştirme Yol Haritası

| Aşama | Açıklama | Durum |
|---|---|---|
| Aşama 01 | İş Problemi ve Kapsam | Tamamlandı |
| Aşama 02 | Sentetik Veri Kümesi ve Weighted Graph Modelleme | Tamamlandı |
| Aşama 03 | Dijkstra's Algorithm | Tamamlandı |
| Aşama 04 | Bellman-Ford, Path Reconstruction ve Routing Duyarlılığı | Tamamlandı |
| Aşama 05 | Doğruluk Testleri ve Karmaşıklık | Tamamlandı |
| Aşama 06 | Mühendislik Kararı ve Doğrulama | Tamamlandı |

Her aşama, bir sonraki başlamadan önce onay gerektirir.

## 13. Beklenen Öğrenme Kazanımları

Katılımcılar:

- Ödeme ağını weighted directed graph olarak modelleyip doğrulayabilir.
- En ucuz rotanın neden her zaman en az hop içeren rota olmadığını açıklayabilir.
- Distance ve predecessor state ile edge relaxation uygulayıp izleyebilir.
- Min-heap ve stale girdi atlama ile Dijkstra uygulayıp neden negatif olmayan ağırlık
  gerektirdiğini açıklayabilir.
- Early termination ve negative-cycle detection ile Bellman-Ford uygulayabilir.
- Erişilemeyen hedefleri `math.inf` ve boş rotayla temsil edebilir.
- Predecessor'lardan rota oluşturup doğrulayabilir.
- Erişilebilir negative cycle'ın neden sonlu shortest-walk yanıtı bırakmadığını açıklayabilir.
- Edge maliyetindeki değişikliğin distance ve rotaları nasıl etkilediğini tahmin edip doğrulayabilir.
- Sıralamanın ayrı maliyeti dahil her aşamanın karmaşıklığını belirtebilir.
- Sonuçları gerçek transfer ücretleri olarak değil, sentetik eğitim değerleri olarak değerlendirebilir.

