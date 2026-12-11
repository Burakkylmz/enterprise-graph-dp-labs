# LAB 08 — Çok Kısıtlı Ödeme Yönlendirme Motoru

## 1. Genel Bakış

| Öğe | Değer |
|---|---|
| Laboratuvar | 08 |
| Başlık | Çok Kısıtlı Ödeme Yönlendirme Motoru |
| Oturum | Gün 02 — Oturum 08 |
| Konu | Multi-Dimensional Dynamic Programming ile Hop ve Risk Kısıtlı Shortest Path Problemleri |
| Dil | Python 3.12 |
| Biçim | Jupyter Notebook, eğitmen eşliğinde |
| Notebook | `labs/lab08/lab08_multi_constraint_payment_routing.ipynb` |
| Hedef Uygulama Süresi | ~30 dakika, planlanan üst sınır 40 dakika; doğrulanmamış planlama hedefidir, gerçek bir sınıfta henüz doğrulanmamıştır |
| Veri | Tamamen sentetik |

Bu laboratuvar **en fazla K hop** kullanan ve **en fazla R risk birimi** tüketen en ucuz bankalar arası ödeme rotasını bulur. LAB 07, hop bütçesi altında vertex başına tek distance değerinin yeterli olmadığını gösterdi. Bu laboratuvar ikinci bir kaynak ekler; state `(hops used, vertex)` biçiminden `(hops used, risk consumed, vertex)` biçimine büyür. Katılımcılar dense, üç boyutlu dynamic programming tablosunu katman katman doldurur, her iki bütçe içinde en iyi state'i seçer, predecessor state'leri üzerinden rotayı yeniden kurar ve iki bütçenin optimal maliyeti nasıl değiştirdiğini ve state space'in nasıl büyüdüğünü inceler.

Laboratuvar, LAB 07'nin graph topolojisini ve edge ağırlıklarını kopya olarak yeniden kullanır ve her edge'e risk puanı ekler. LAB 01–LAB 07'den **bağımsızdır**: notebook önceki notebook'lardan hiçbir şey import etmez. Üretim ortamında bir ödeme yönlendirme motoru değil, matematiksel optimizasyon alıştırmasıdır.

## 2. İş Problemi

Gönderen banka, muhabir bankalar, ödeme merkezleri, takas bankaları ve mutabakat sağlayıcıları üzerinden alıcı bankaya ödeme göndermelidir. Her directed hop'un sentetik tamsayı **yönlendirme maliyeti** ve sentetik tamsayı **risk puanı** vardır. Amaç, iki hard constraint'i sağlayan **minimum toplam maliyetli** rotayı bulmaktır:

- **Maksimum hop bütçesi `K`:** rota en fazla `K` hop kullanır.
- **Maksimum birikimli risk bütçesi `R`:** rota boyunca risk puanlarının toplamı en fazla `R` olur.

**Hop, bir directed edge geçişidir; aracı kurum değildir.** `k` hop içeren rota `k` edge içerir ve `k − 1` aracı kurumdan geçer.

İki kısıt da **hard** niteliğindedir. Herhangi birini ihlal eden rota, ne kadar ucuz olursa olsun uygun değildir. **Risk, maliyet fonksiyonunun ağırlıklı bir bileşeni değildir.** Notebook maliyet ile risk arasında ödünleşim yapmaz ve birleşik puan hesaplamaz.

Laboratuvar şu soruları yanıtlar:

- Hop ve risk bütçeleri altında en ucuz uygun rota hangisidir?
- Kısıtsız minimum maliyetli rota neden uygun olmayabilir?
- Yalnızca hop bütçesi neden yeterli değildir?
- State neden hem kullanılan hop'u hem tüketilen riski içermelidir?
- İki bütçe uygunluğu ve optimal maliyeti nasıl değiştirir?
- Kaynak boyutu eklendiğinde state space nasıl büyür?

### Maliyet ve risk modeli

Tüm maliyet ve riskler **sentetik, toplamsal, negatif olmayan tamsayı puanlarıdır**. Gerçek ödeme ücretleri, parasal tutarlar veya gerçek bankacılık riski ölçümleri değildir. Graph ve edge özellikleri her optimizasyon çalışması sırasında sabit kalır.

### Kısıtlar neden önemlidir?

Baseline ağda source `A`, target `F`, `K = 3` ve `R = 4` için:

| Soru | En iyi rota | Maliyet | Hop | Risk | `K = 3`, `R = 4` için uygun mu? |
|---|---|---:|---:|---:|---|
| Kısıtsız minimum maliyet | `A → C → B → D → E → F` | 10 | 5 | 10 | Hayır: 5 hop ve 10 risk |
| Yalnızca hop bütçesi, `K = 3` | `A → B → D → F` | 16 | 3 | 5 | Hayır: 5 risk, 4'ü aşar |
| Yalnızca risk bütçesi, `R = 4` | `A → C → D → E → F` | 14 | 4 | 4 | Hayır: 4 hop, 3'ü aşar |
| İki bütçe | `A → C → D → F` | 17 | 3 | 4 | Evet |

- **Feasibility.** Her tek kısıtlı problemin en ucuz rotası diğer kısıtı ihlal eder. Bir bütçe çifti hiçbir uygun rota da bırakmayabilir. `K = 2`, `R = 4` için rota yoktur.
- **Optimality.** Eklenen her kısıt uygun rota kümesini daraltır; optimal maliyet yalnızca aynı kalabilir veya artabilir. İki bütçe altında 17 olan maliyet, tek bütçe altındaki 16 ve 14 maliyetlerinden küçük değildir.
- **Tek kısıt neden yeterli değildir?** Hop bütçesi rota uzunluğunu sınırlar; edge riskleri hakkında bilgi vermez. `K = 3` altındaki en ucuz rotanın riski 5'tir; risk bütçesini aşar.
- **State neden ikisini de içermelidir?** Kısmi rotanın maliyeti, hâlâ neler yapabileceğini belirtmez. Kalan hop ve risk, hangi edge'lerin izlenebileceğini birlikte belirler. Bunları içermeyen state, devamına izin verilip verilmediğini belirleyemez.
- **State büyümesi.** Eklenen her kaynak boyutu, state sayısını bütçe aralığının boyutuyla çarpar. LAB 07'nin dense tablosu `(K + 1)V` state tutar. Bu laboratuvar `(K + 1)(R + 1)V` state tutar.

### Varsayımlar

- Edge maliyet ve riskleri toplamsaldır; seçilen rotadan bağımsızdır.
- Graph, edge özellikleri ve iki bütçe her optimizasyon çalışması sırasında sabittir.
- Tek kısıtlar hop ve risk bütçeleridir. Kapasite veya likidite kısıtları yoktur.
- Hiçbir ödeme gerçekleştirilmez.

Bu bir **matematiksel optimizasyon problemidir**; üretim ortamında ödeme yönlendirme motoru değildir.

## 3. Öğrenme Hedefleri

Bu laboratuvardan sonra katılımcılar:

- Hop ve risk bütçeleri altında vertex başına veya `(hops used, vertex)` başına tek değerin neden yeterli olmadığını açıklayabilir.
- Genişletilmiş `(k, r, v)` state'ini tanımlayıp multi-dimensional recurrence bağıntısını yazabilir.
- Yalnızca önceki hop katmanını ve doğru önceki risk state'ini okuyarak base case'ten dense dynamic programming tablosu doldurabilir.
- Predecessor state'lerini `(previous vertex, previous risk)` olarak saklayabilir ve her adımda hop katmanını tam bir azaltan rota kurabilir.
- Açık tie-breaking sırasıyla tüm hop katmanları ve risk değerleri arasından en iyi hedef state'i seçebilir.
- Uygun çözümü olmayan bütçeleri, sıfır bütçeleri ve source ile target'ın eşitliğini tutarlı biçimde işleyebilir.
- Exact-state walk'larda vertex'ler tekrarlanabilirken seçilen optimal rotada neden gerekmediğini açıklayabilir.
- Aynı graph üzerinde tek kısıtlı optimumu çok kısıtlı optimumdan ayırabilir.
- Dense tabloyu bağımsız bounded walk enumeration ile doğrulayabilir.
- Her aşamanın zaman ve alan karmaşıklığını belirtip sınırların neden pseudo-polynomial olduğunu açıklayabilir.
- Optimal maliyetin hop ve risk bütçeleriyle nasıl değiştiğini, state space'in her kaynak boyutuyla nasıl büyüdüğünü açıklayabilir.

## 4. Ön Koşullar

- Python temelleri: functions, lists, dictionaries, sets, tuples.
- LAB 07'den exact-hop dynamic programming: `(k, v)` state'i, base case, önceki katmandan transition'lar, katmana duyarlı predecessor'lar ve route reconstruction.
- LAB 06'dan shortest path terimleri (weighted directed graph, edge relaxation, predecessor mapping, `math.inf` ile gösterilen ulaşılamayan vertex'ler).
- LAB 02 ve LAB 04'ten graph terimleri (directed edge, cycle, DAG, reachability).
- LAB 03–LAB 05'ten Dynamic Programming terimleri (state, base case, transition, processing order).
- Ortam: `pyproject.toml` içinde zaten tanımlı Python 3.12, JupyterLab, NetworkX ve Matplotlib. Heatmap ayrıca Matplotlib'in kendi bağımlılığı olarak kurduğu NumPy'ı import eder.
- Bağımlılık değişikliği gerekmez.

LAB 08 Dijkstra veya Bellman-Ford kullanmaz; önceki notebook'ları import etmez.

## 5. Sentetik Veri Kümesi Sözleşmesi

### Vertex kayıtları

| Node ID | Node Adı |
|---|---|
| A | Gönderen Banka |
| B | Muhabir Banka |
| C | Bölgesel Ödeme Merkezi |
| D | Takas Bankası |
| E | Mutabakat Sağlayıcısı |
| F | Alıcı Banka |
| G | Ulaşılamayan Ödeme Sağlayıcısı |

### Directed edge kayıtları

Topoloji ve ağırlıklar LAB 07'dekiyle aynıdır. Risk sütunu yenidir.

| Source | Destination | Weight | Risk |
|---|---|---:|---:|
| A | B | 8 | 1 |
| A | C | 2 | 3 |
| B | D | 2 | 3 |
| B | E | 8 | 1 |
| C | B | 3 | 3 |
| C | D | 9 | 0 |
| C | F | 15 | 4 |
| D | C | 6 | 1 |
| D | E | 1 | 0 |
| D | F | 6 | 1 |
| E | F | 2 | 1 |
| G | F | 1 | 1 |

Ham veri gösterimleri:

- Gerekli `node_id` ve `node_name` alanlarıyla `nodes: list[dict]`.
- Gerekli `source`, `destination`, `weight` ve `risk` alanlarıyla `edges: list[dict]`.

Tüm kayıtlar sentetiktir. Veri kümesi LAB 08 notebook'u içinde tanımlanır.

### Beklenen ana graph

| Özellik | Değer |
|---|---|
| Vertex'ler | 7 |
| Directed edge'ler | 12 |
| Toplam edge ağırlığı | 63 |
| Toplam edge riski | 19 |
| Source | `A` |
| Target | `F` |
| Varsayılan maksimum hop bütçesi | `K = 3` |
| Varsayılan maksimum risk bütçesi | `R = 4` |
| Duyarlılık maksimum hop bütçesi | `K = 5` |
| Duyarlılık maksimum risk bütçesi | `R = 10` |
| `A`'dan ulaşılamayan vertex | `G` |

Graph directed cycle'lar içerir; örneğin `C → D → C` (maliyet 15, risk 1) ve `B → D → C → B` (maliyet 11, risk 7). Cycle'lara izin verilir. `G`'nin outgoing edge'i `G → F` vardır ancak incoming edge'i yoktur; dolayısıyla her hop katmanında ve risk state'inde `A`'dan ulaşılamaz.

### Girdi doğrulama sözleşmesi

| Girdi | Kural |
|---|---|
| Node kayıtları | `node_id` ve `node_name` alanlarını içeren dictionary'lerden oluşan boş olmayan list olmalıdır |
| Node ID'leri | Boş veya yalnızca boşluk içermeyen, benzersiz ve büyük/küçük harfe duyarlı string'ler; sessizce normalize edilmez |
| Node adları | Boş veya yalnızca boşluk içermeyen string'ler |
| Edge kayıtları | `source`, `destination`, `weight` ve `risk` alanlarını içeren dictionary'lerden oluşan list olmalıdır (boş list geçerlidir) |
| Uç noktalar | Mevcut node'lara referans veren, boş veya yalnızca boşluk içermeyen string'ler |
| Ağırlıklar ve riskler | Her biri `type(value) is int` ve `value >= 0` koşullarını sağlar; `bool`, `float`, negatif ve sayısal olmayan değerler reddedilir; sıfır geçerlidir |
| Yinelenen directed edge'ler | Reddedilir (tekrarlanan `(source, destination)` çifti) |
| Self-loop'lar | Reddedilir |
| Ters yönlü edge'ler | İzin verilir |
| Source ve target | Mevcut vertex'leri tanımlayan string'ler olmalıdır; bilinmeyen kimlikler reddedilir |
| Hop bütçesi `K` ve risk bütçesi `R` | Her biri `>= 0` tamsayı; `bool` ve diğer türler reddedilir |
| Özel durumlar | `K = 0`, `R = 0` ve source ile target'ın eşitliği geçerlidir |
| Bilinmeyen ek alanlar | Yok sayılabilir |

Geçersiz girdiler `ValueError` üretir; özgün veri kümeleri değişmeden kalır.

### Bağımsız ground truth (baseline veri kümesi)

Aşağıdaki değerler, `K = 5` ve `R = 10` için baseline'ın **462 dense state'inin tamamında** aynı sonucu veren iki ayrı hesaplamayla türetilmiştir: yalnızca riski `R`'yi aşan walk'ları budayan exhaustive walk enumeration ve bir çalışma betiğindeki katmanlı recurrence.

**`A → F` için referans problemler.**

| Problem | Maliyet | Hop | Risk | Rota |
|---|---:|---:|---:|---|
| Varsayılan, `K = 3`, `R = 4` | 17 | 3 | 4 | `A → C → D → F` |
| Kısıtsız | 10 | 5 | 10 | `A → C → B → D → E → F` |
| Yalnızca hop bütçesi, `K = 3` | 16 | 3 | 5 | `A → B → D → F` |
| Yalnızca risk bütçesi, `R = 4` | 14 | 4 | 4 | `A → C → D → E → F` |

Bounded enumeration, kısıtsız ve yalnızca risk kısıtlı optimumu doğrulamak için yeterlidir. Maliyetler ve riskler negatif olmadığından, bir walk'tan cycle çıkarmak maliyetini veya riskini artırmaz; optimal rota her zaman simple route olabilir. `A` yalnızca altı vertex'e ulaşabildiğinden (`G` ulaşılamaz), bu graph'ta `A`'dan `F`'ye her simple route en fazla beş edge içerir.

**Bütçe çiftleri için seçilen çözümler.** En iyi hedef state, 0'dan `K`'ye hop katmanları ve 0'dan `R`'ye risk değerleri arasından seçilir.

| K | R | Maliyet | Hop | Risk | Rota |
|---:|---:|---:|---:|---:|---|
| 0 | 10 | inf | None | None | `[]` |
| 1 | 10 | inf | None | None | `[]` |
| 2 | 4 | inf | None | None | `[]` |
| 2 | 7 | 17 | 2 | 7 | `A → C → F` |
| 3 | 2 | inf | None | None | `[]` |
| 3 | 3 | 18 | 3 | 3 | `A → B → E → F` |
| 3 | 4 | 17 | 3 | 4 | `A → C → D → F` |
| 3 | 5 | 16 | 3 | 5 | `A → B → D → F` |
| 4 | 4 | 14 | 4 | 4 | `A → C → D → E → F` |
| 4 | 5 | 13 | 4 | 5 | `A → B → D → E → F` |
| 4 | 10 | 13 | 4 | 5 | `A → B → D → E → F` |
| 5 | 4 | 14 | 4 | 4 | `A → C → D → E → F` |
| 5 | 10 | 10 | 5 | 10 | `A → C → B → D → E → F` |

- Daha büyük bütçe yalnızca seçenek eklediğinden, `K` veya `R` büyüdüğünde maliyet artmaz.
- `K = 3` için `(3, 4)` bütçe çiftinin maliyeti 17'dir; kısıtsız optimumdan 7 fazladır. Ona ilk ulaşan çift `(5, 10)`'dur: `(5, 9)` hâlâ 13 maliyete sahiptir.
- **`K = 4`, `R = 10` için maliyeti 13 ve hop sayısı 4 olan iki optimal rota vardır:** riski 5 olan `A → B → D → E → F` ve riski 10 olan `A → C → B → D → F`. Nihai tie-breaking sırası (maliyet, sonra hop, sonra risk), **riski 5** olan rotayı seçer.

**`K = 5`, `R = 10` için dense state space.** Tablo `6 × 11 × 7 = 462` dense state içerir.

| Ölçü | Değer |
|---|---:|
| Dense state'ler | 462 |
| Ulaşılabilir state'ler | 38 |
| Ulaşılamayan state'ler | 424 |
| `k = 0..5` hop katmanı başına ulaşılabilir state'ler | `[1, 2, 5, 9, 11, 10]` |

`G`, her hop katmanında ve her risk state'inde ulaşılamazdır.

**Seçilen exact state'ler.** `dp[k][r][v]`, tam olarak `k` edge ve tam olarak `r` risk içeren, `v`'de biten en ucuz walk'un maliyetidir. Notebook 462 state'in tamamını doğrular. README yalnızca bu on state'i listeler.

| State | Maliyet | Walk |
|---|---:|---|
| `dp[0][0]["A"]` | 0 | `A` |
| `dp[1][1]["B"]` | 8 | `A → B` |
| `dp[1][3]["C"]` | 2 | `A → C` |
| `dp[2][3]["D"]` | 11 | `A → C → D` |
| `dp[2][4]["D"]` | 10 | `A → B → D` |
| `dp[3][4]["F"]` | 17 | `A → C → D → F` |
| `dp[3][5]["F"]` | 16 | `A → B → D → F` |
| `dp[4][5]["F"]` | 13 | `A → B → D → E → F` |
| `dp[4][10]["F"]` | 13 | `A → C → B → D → F` |
| `dp[5][10]["F"]` | 10 | `A → C → B → D → E → F` |

Özgün veri kümeleri ve saklanan baseline state'leri her işlemde değişmeden kalmalıdır.

## 6. Graph Modelleme Sözleşmesi

Negatif olmayan tamsayı ağırlık ve risklere sahip simple weighted directed graph: self-loop ve yinelenen directed edge yoktur.

| Gösterim | Tür | Amaç |
|---|---|---|
| Canonical edge list | `list[tuple[str, str, int, int]]` | Katman transition'ları; her tuple `(source, destination, weight, risk)` biçimindedir |
| Vertex list | `list[str]` | İzole vertex'ler ve sink'ler dahil her vertex sıralı olarak |

Gereksinimler:

- Vertex'ler leksikografik, canonical edge'ler önce source sonra destination'a göre sıralanır.
- Vertex list **her** vertex'i içerir; böylece izole vertex'ler ve outgoing edge'i olmayan vertex'ler her katmanda ve risk satırında state alır.
- Directed edge anlamı korunur.
- Özgün node ve edge kayıtları değiştirilmez.
- Graph oluşturma kısa ve yalın tutulur. Kayıtları bir kez doğrular ve iki yapıyı oluşturur. Önceki laboratuvarların tüm yapısal doğrulama altyapısı yeniden üretilmez.

**Edge list neden dense dynamic program'a uygundur?** Her transition bir `(k, r)` çifti için tüm edge'leri tarar ve bir state satırı yazar; düz, sıralı edge list işleme sırasını açık ve tekrarlanabilir kılar. Adjacency mapping gerekmez.

## 7. Algoritma Seçimi

### State başına tek distance neden yeterli değildir?

İki kısmi rota takas bankası `D`'ye iki hop'ta ulaşır:

| `D`'ye giden rota | Maliyet | Kullanılan hop | Tüketilen risk |
|---|---:|---:|---:|
| `A → B → D` | 10 | 2 | 4 |
| `A → C → D` | 11 | 2 | 3 |

`K = 3` ve `R = 4` olsun. `D → F` edge'inin maliyeti 6'dır, bir hop kullanır ve 1 risk tüketir.

- **Daha ucuz** rota (maliyet 10) risk bütçesinin tamamını tüketmiştir; bu yüzden `D → F` üzerinden devam edemez: riski 5 olurdu.
- **Daha pahalı** rotanın (maliyet 11) kullanılabilir riski kalmıştır. `D → F` üzerinden devam ederek `A → C → D → F` ile alıcıya ulaşır: maliyet 17, 3 hop, risk 4.

`dp[k][v]` tablosu hop katmanı ve vertex başına tek değer tutar. `(2, D)` için 10 maliyetini tutar ve 11 maliyetini **eler**; oysa bütçeler içinde `F`'ye hâlâ ulaşabilen state tam olarak budur. Kullanılan hop ve tüketilen risk, kısmi rotanın hâlâ yapabileceklerini birlikte belirler; dolayısıyla **state her ikisini de içermelidir**.

Bu, her constrained shortest path algoritmasının bu problemde başarısız olduğu anlamına gelmez. Daha az boyutlu state yetersizken **genişletilmiş state** üzerinde bir algoritma çözüm üretebilir. Bu laboratuvar state'i `(k, r, v)` biçimine genişletir ve Dynamic Programming ile çözer.

### Multi-dimensional Dynamic Programming sözleşmesi

`dp[k][r][v]`, source `s`'den `v` vertex'ine **tam olarak** `k` edge kullanarak ve **tam olarak** `r` risk birimi tüketerek ulaşmanın minimum maliyetidir.

- Base case: `dp[0][0][s] = 0`; diğer her state `math.inf` değerindedir.
- `k = 1, ..., K` ve `r = 0, ..., R` için transition:

  ```text
  dp[k][r][v] = min over incoming edges (u, v) with risk(u, v) <= r
                and a finite dp[k - 1][r - risk(u, v)][u]
                of dp[k - 1][r - risk(u, v)][u] + weight(u, v)
  ```

  Böyle bir edge yoksa `dp[k][r][v] = math.inf` olur.

Gereksinimler:

- **Her** vertex için `0`–`K` hop katmanlarını ve `0`–`R` risk değerlerini ayırın: `(K + 1)(R + 1)V` dense state.
- Transition'ları yalnızca `k − 1` katmanından okuyun. Aynı katmanda relaxation yapmayın.
- Önceki katmanın maliyetini veya daha düşük riskin maliyetini ileri **taşımayın**. Tablo exact-hop ve exact-risk'tir; at-most tablo değildir.
- Farklı risk state'lerini **birleştirmeyin**. Daha az risk tüketen state, daha fazla risk tüketen state'e kopyalanmaz.
- Her state satırına kendi bağımsız dictionary'sini verin.
- Kesin tamsayı aritmetiği kullanın. Yalnızca ulaşılamayan state'ler `math.inf` tutar.
- **Strict improvement** kullanın: eşit aday saklanan değerin yerini almaz.
- Hop katmanlarını ve risk değerlerini artan sırayla, canonical edge list'i kendi sırasıyla işleyin; böylece eşit maliyetlerde en iyi değere ulaşan **ilk** predecessor korunur.
- Tam tabloyu saklayın.
- `K`'yi `V − 1` ile sınırlamayın.

Zero-risk ve zero-cost edge'ler geçerlidir. `k` katmanına transition her zaman `k − 1` katmanını okur; böylece risk ilerlemese bile hop boyutu ilerler. Özgün graph cycle içerse bile katmanlı state graph **acyclic**'tir ve exact-state walk vertex tekrarlayabilir.

### Predecessor state sözleşmesi

- Kavramsal state: `predecessors[k][r][v]`. `(k, r, v)` içine her başarılı transition için `(previous_vertex, previous_risk)` çiftini saklayın. Önceki hop katmanı örtük olarak `k − 1` olduğundan predecessor **state** `(k − 1, previous_risk,
  previous_vertex)` olur.
- Ulaşılamayan state'lerin ve base state `(0, 0, source)`'un predecessor'ı `None`'dır.
- Reconstruction, seçilen exact-hop ve exact-risk hedef state'inden başlar ve saklanan predecessor'ı izler. Her adımda hop katmanını **tam bir** azaltır, önceki riski elde eder ve `(0, 0, source)` state'inde durur. Toplanan rota bir kez ters çevrilir.
- Bir vertex'in her `(k, r)` state'inde farklı predecessor'ı olabileceğinden, hop katmanı ve risk içermeyen predecessor mapping kullanılmaz.
- Savunmacı denetimler bozuk zinciri reddeder: eksik, çift olmayan veya bilinmeyen predecessor; state'in aralığı dışındaki önceki risk; ulaşılamayan predecessor state'i; 0 base cost ile `(0, 0, source)` state'inde bitmeyen zincir.
- Birden fazla katmanda görünen vertex hata **değildir**; bu yüzden tekrarlanan vertex'ler reddedilmemelidir. Yalnızca vertex'e dayalı visited set yoktur.
- Yeniden kurulan walk tam olarak seçilen hop sayısına ve riske sahip olmalıdır. Savunmacı denetimler optimality'yi kanıtlamaz. Maliyet, risk ve directed edge uygunluğu bağımsız doğrulanır.

### Nihai çözüm seçimi

İş kısıtları **en fazla** `K` hop ve **en fazla** `R` risktir; dolayısıyla yanıt hedef vertex'in `0 <= k <= K` ve `0 <= r <= R` koşullarını sağlayan tüm state'lerini birleştirir:

1. **En düşük toplam maliyetli** state'i seçin.
2. Eşit maliyetler arasında **en az kullanılan hop'u** seçin.
3. Eşit maliyet ve hop'lar arasında **en düşük tüketilen riski** seçin.
4. Seçilen state içinde predecessor, tablonun sakladığı deterministik predecessor'dır.

Kavramsal çözüm `(cost, used_hops, consumed_risk, route)` biçimindedir.

| Durum | Maliyet | Kullanılan hop | Tüketilen risk | Rota |
|---|---|---|---|---|
| Uygun hedef | İzin verilen state'lerin minimumu | O maliyette en küçük | O maliyet ve hop için en düşük | Yeniden kurulan rota |
| Uygun çözümü olmayan hedef (izin verilen her state'te `math.inf`) | `math.inf` | `None` | `None` | `[]` |
| Source target'a eşit | 0 | 0 | 0 | `[source]` |

Negatif olmayan maliyet ve riskler ve bu tie-breaking sırası altında seçilen optimal rota cycle gerektirmez. Cycle çıkarmak maliyeti veya riski artırmaz ve hop sayısını kesin olarak azaltır; dolayısıyla daha kısa walk iki bütçe içinde kalır ve cycle içeren walk'tan önce sıralanır. Exact-state walk'lar yine de vertex tekrarlayabilir.

### Edge case stratejisi

Kısa, parametreli ve deterministik fixture'lar şunları kapsayacaktır:

- Sıfır hop bütçesi ve uygun zero-risk rota içeren sıfır risk bütçesi.
- Tek vertex, source ile target'ın eşitliği, boş edge list ve ulaşılamayan target.
- Hop ve risk nedeniyle uygun çözüm bulunamaması.
- **Aynı katmanda relaxation'ı algılayan** fixture: `K = 1` ile `A → B → C` zincirinde `C` state'i ulaşılamaz kalmalıdır.
- **Exact-risk state izolasyonu:** daha az riskle ulaşılan maliyet, daha fazla riskli state'te görünmemelidir.
- Zero-cost ve zero-risk edge'ler ve cycle'lar.
- Exact state'lerde tekrarlanan vertex'ler.
- Aynı state'e eşit maliyetli transition'lar; farklı hop sayılı eşit maliyetli rotalar; aynı hop sayılı, farklı riskli eşit maliyetli rotalar.
- Girdi sırasından bağımsızlık.
- Geçersiz bütçeler ve risk değerleri.
- Girdilerin değiştirilmesine karşı koruma.

Temsili fixture verileri yeniden kullanılır. LAB 07'nin tam test paketi yeniden üretilmez.

### Bağımsız referans doğrulama stratejisi

Bounded exhaustive walk enumeration, küçük girdilerde dense tabloyu doğrular.

- Doğrudan ham kayıtlardan ayrı adjacency gösterimi oluşturun. Özel graph builder'ı çağırmayın, canonical edge list'i yeniden kullanmayın veya dynamic programming uygulamasını çağırmayın.
- Mevcut vertex'i, kullanılan hop'u, tüketilen riski ve birikimli maliyeti izleyin. Vertex tekrarına izin vererek tüm sınırlı **walk**'ları enumerate edin; her exact-hop ve exact-risk state'in minimum maliyetini kaydedin. Simple-path enumeration, tekrarlanan vertex state'lerini kaçıracağından exact-state oracle değildir.
- Tüketilen riski `R`'yi aşan walk'u budamak geçerlidir; edge riskleri negatif değildir ve walk'u uzatmak riski düşüremez. Başka walk aynı state'e daha ucuza ulaşıyor diye walk'u budamayın.
- Yalnızca hedef maliyeti değil, ulaşılamayan state'ler dahil **tam** dense tabloyu karşılaştırın.
- Yeniden kurulan her rotayı bağımsız doğrulayın: source'ta başlar, target'ta biter; her ardışık çift mevcut directed edge'dir; edge sayısı seçilen hop sayısına eşittir; bağımsız toplanan maliyet ve risk seçilen değerlere eşittir; iki bütçe sağlanır.
- Nihai hedef seçimini ve tie-breaking sırasını bağımsız enumerate edilmiş maliyetlerle doğrulayın. Birden fazla optimal rota varsa aynı rotalar **gerekmez**.
- Referans fonksiyonları dynamic programming uygulamasını çağırmamalıdır.

Enumeration küçük girdiler için correctness oracle'dır; üretim yönlendirme algoritması değildir. Yapısal olarak geçerli kayıtlar varsayar; girdi doğrulayıcı değildir. İş yükü hop bütçesiyle üstel büyüyebilir. İki uygulama aynı ham kayıtları okuduğundan ortak yapısal doğrulama, referans tarafından bağımsız doğrulanmış olmaz. Notebook hangi bileşenlerin ortak olduğunu belirtir.

### Karmaşıklık sözleşmesi

Gösterim: `V` vertex sayısı, `E` directed edge sayısı, `K` maksimum hop bütçesi, `R` maksimum risk bütçesi, `L` yeniden kurulan walk'un edge sayısı (`L ≤ K`), `Δ` maksimum out-degree'dir. Sınırlar beklenen sabit zamanlı hashing, sabit maliyetli kimlik karşılaştırması ve sabit maliyetli tamsayı aritmetiği varsayar.

| Bileşen | Zaman | Alan |
|---|---|---|
| Girdi doğrulama ve graph oluşturma | Beklenen O(V + E) | O(V + E) |
| Vertex ve canonical edge sıralama | O(V log V + E log E) | — |
| DP başlatma | O((K + 1)(R + 1)V) | O((K + 1)(R + 1)V) |
| State transition'ları | O(K(R + 1)E) | — |
| Predecessor'lar dahil tam DP | O((K + 1)(R + 1)V + K(R + 1)E) | O((K + 1)(R + 1)V) |
| En iyi hedef state seçimi | O((K + 1)(R + 1)) | O(1) |
| Katmana duyarlı path reconstruction | O(L + 1) | O(L + 1) çıktı |
| Bağımsız rota maliyeti ve risk doğrulaması (her çağrıda vertex set ve edge lookup oluşturulur) | O(V + E + L) | O(V + E) |
| En büyük bütçelerin tek tablosundan `P` bütçe çifti için tekrarlanan seçim | O(Σ (Kᵢ + 1)(Rᵢ + 1)) | Seçim başına O(1) |
| Bağımsız reference enumeration (yönlendirme koduna dahil değil) | O(V + E + (K + 1)(R + 1)V) kurulum; i = 0..K için en fazla Σ Δ^i walk prefix'i | Referans tablo ve en fazla KΔ + 1 girdili stack |

Notlar:

- Tablo `K + 1` katman, her katmanda `R + 1` satır, her satırda `V` state tutar; predecessor'lar aynı şekildedir. Depolama `O(V)` değil, `O((K + 1)(R + 1)V)` olur.
- `K` transition katmanının her biri `R + 1` risk değerini ziyaret eder ve her değer için tüm `E` edge'leri bir kez tarar; dolayısıyla transition maliyeti `O(K(R + 1)E)` olur.
- **`R + 1` ifadesini `R` olarak sadeleştirmeyin.** `R = 0` için her katmanda yine bir risk satırı vardır; yalnızca riski 0 olan edge'ler kullanılabilir. `K = 0`: transition çalışmaz; maliyet `O((R + 1)V)` başlatma ve sabit seçim işidir. `E = 0`: hiçbir transition katmanı edge taramaz; maliyet `O((K + 1)(R + 1)V)` olur. Tek vertex için `E = 0` olur.
- En büyük bütçeler için hesaplanan tablo, daha küçük her çiftin tablosunu içerir; çünkü riski `r` olan state yalnızca daha küçük veya eşit riskli state'lere bağlıdır. Daha küçük bütçeler yeni tablo değil, yalnızca yeni seçim gerektirir. Grid'in tüm çiftleri için seçimi tekrarlamak bu laboratuvarın basit taramasıyla `O((K + 1)²(R + 1)²)` maliyetlidir.
- **Pseudo-polynomial.** Sınırlar `K` ve `R`'nin **sayısal değerlerinde** polinomdur. `K` ve `R` için yalnızca `O(log K + log R)` bit olan kodlama uzunluklarında polinom değildir; dolayısıyla iş yükü girdi uzunluğunda üstel olabilir.
- `(K + 1)(R + 1)V` state sayısı teoriktir. Python nesnelerinin boyutu modelde olmadığından ölçülmüş bellek tüketimi **değildir**. Ampirik performans veya bellek benchmark'ı yapılmaz.
- Simple graph için `E ≤ V(V − 1)` olduğundan, `V ≥ 2` için `O(E log E) = O(E log V)` olur.
- Reference enumeration, `Δ > 1` olduğunda `K` ile üstel büyür; risk pruning bunu yalnızca azaltır. `Δ ≤ 1` için `O(K + 1)` prefix, `Δ = 0` için yalnızca source genişletilir. Genişletilen prefix sayısı stack boyutu değildir.
- Reference enumeration, notebook assertion'ları ve grafik yönlendirme sınırlarına dahil değildir.

### State space büyümesi

`K = 5` ve `R = 10` için baseline `6 × 11 × 7 = 462` dense state içerir; bu, LAB 07 tablosunun `K = 5` için 42 state'inin `R + 1 = 11` katıdır. 462 state'in yalnızca 38'i ulaşılabilirdir. Bütçe aralığı dense state sayısını çarpar; dolayısıyla hop bütçesine ek `d` risk benzeri bütçe, `(K + 1)(R₁ + 1)···(R_d + 1)V` state verir.
Bu laboratuvar yalnızca dense tabloyu uygular. İki fikir kavramsal kalır:

- **Sparse representation:** yalnızca ulaşılabilir state'leri saklamak; örneğin 462 yerine 38.
- **Dominance pruning:** aynı vertex'teki başka state'in maliyet, hop ve riskte eşit veya daha iyi olduğu state'i elemek. At-most formülasyonuna uygundur; ancak notebook'un doğruladığı exact tablolardan state'ler çıkarır ve uygulanmamıştır.

## 8. Notebook Yapısı

| Bölüm | Konu |
|---|---|
| 00 | Öğrenme Hedefleri ve İş Problemi |
| 01 | Sentetik Ödeme Ağı Veri Kümesi |
| 02 | Çok Kısıtlı Optimizasyon ve State Modelleme |
| 03 | Multi-Dimensional Dynamic Programming |
| 04 | Multi-Dimensional Path Reconstruction |
| 05 | Hop ve Risk Duyarlılık Analizi |
| 06 | Bağımsız Doğruluk Doğrulaması |
| 07 | Karmaşıklık ve State Space Explosion |
| 08 | Mühendislik Kararı |

Notebook yolu: `labs/lab08/lab08_multi_constraint_payment_routing.ipynb`.

Hedef boyut: toplam 30 hücre, yaklaşık 15 Markdown ve 15 kod hücresi; **maksimum 35 hücre**. Notebook üç kısa öğrenci alıştırması ve hop ile risk bütçelerinin optimal maliyeti nasıl değiştirdiğini gösteren bir statik görselleştirme içerir. Tamamlanmış bir sınıf materyali olarak okunmalı ve geliştirme aşaması ifadeleri **içermemelidir**.

**Kod bütçesi (özgün planlama hedefleri; ölçüm değildir).** Gerçek bütçe geçmişi ve son satır sayısı aşağıdaki "Nihai notebook ve kod bütçesi" bölümünde belgelenmiştir.

- Toplam 550–650 kod satırı; planlanan üst sınır 700 satır. Satırlar fiziksel kaynak satırlarıdır; yorumlar ve boş satırlar sayılır.
- Kod hücrelerini tercihen 60 satır altında tutun; 80 satır üzerindeki hücreleri bildirin.
- Merkezi dynamic programming uygulamasını kısa tutun; fixture yardımcılarını ve doğrulama mantığını yeniden kullanın; doğrulama altyapısını çoğaltmayın.
- Okunabilirlik, satır sınırını tutturmaktan önceliklidir. Bütçeye uymak için sıkıştırılmış biçimlendirme kabul edilmez.
- **Bütçe kontrolü.** Bir aşama notebook'u değiştirmeden önce aday kod repository dışında hazırlanır ve fiziksel satırları sayılır. Aşama bütçesi aşılırsa repository değiştirilmeden durulur ve onay istenir.

### Nihai notebook ve kod bütçesi

Tamamlanmış notebook **30 hücre** içerir: 15 Markdown ve 15 kod hücresi; 35 maksimumunun içindedir. Üç yalnızca Markdown öğrenci alıştırması (Bölüm 03, 04, 05) ve bir statik heatmap (Bölüm 05) içerir.

**Özgün 550–650 satırlık kod hedefine ulaşılamadı.** Notebook yorumlar ve boş satırlar dahil **765 fiziksel kod satırı** içerir. Payını aşan her aşama notebook'u değiştirmeden önce durdu, gereken istisnayı bildirdi ve yalnızca onaydan sonra devam etti. Onaylı istisnalar aşağıdadır. Özgün hedefi karşılamazlar; gerçek bütçeyi belgelerler.

| Öğe | Özgün plan | Onaylı nihai değer |
|---|---:|---:|
| Kod hedefi | 550–650 | ulaşılamadı |
| Planlanan üst sınır | 700 | 750, ardından 765 |
| Öngörülen dağılım | 645 | 765 |
| Aşama 02 payı (veri kümesi ve state modelleme) | 240 | 286 |
| Aşama 03 payı (multi-dimensional DP) | 115 | 139 |
| Aşama 04 payı (reconstruction ve duyarlılık) | 140 | 177 |
| Aşama 05 payı (bağımsız doğrulama) | 110 | 125 |
| Aşama 06 payı (son kontrol noktası) | 40 | 38 |

Revize üst sınırlar 700 → 750 (Aşama 03 onayı) → 765 (Aşama 05 onayı) oldu. Notebook sırasıyla kod hücresi başına gerçek fiziksel kod satırı sayıları 34, 59, 25, 63, 105, 34, 50, 55, 77, 65, 35, 29, 75, 21 ve 38'dir. Yalnızca 105 satırlık fixture hücresi 80 satırı aşar (onaylı istisna). 63, 77, 65 ve 75 satırlık hücreler tercih edilen 60 satırı aşar.

### Notebook'u çalıştırma

Proje ortamı kuruluyken (`uv sync`) notebook'u repository kökünden çalıştırın:

```text
uv run jupyter lab labs/lab08/lab08_multi_constraint_payment_routing.ipynb
```

Hücreleri yukarıdan aşağıya çalıştırın ("Restart & Run All"); sonraki hücreler önceki değişkenleri yeniden kullanır. Commit edilmiş notebook'un çıktıları temiz tutulur.

## 9. Kapsam Sınırları

- Eğitmen eşliğinde ~30 dakikalık uygulama; planlanan üst sınır 40 dakika (yalnızca hedef sürelerdir; doğrulanmamıştır).
- Katılımcılardan tüm kodu sıfırdan yazmaları beklenmez.
- Küçük statik sentetik veri kümesi (7 node, 12 edge) ve edge case'ler için küçük fixture'lar.
- Üç kısa öğrenci alıştırması ve bir statik görselleştirme.
- Temel assertion tabanlı doğruluk doğrulaması ve kısa karmaşıklık analizi.
- Temiz kernel'den bağımsız çalışma; önceki LAB'lara bağımlılık yoktur.
- Yeni bağımlılık, mimari, design pattern veya class hiyerarşisi yoktur.
- Yalnızca iki kısıt: hop ve risk bütçesi; ikisi de hard constraint'tir.

## 10. Kapsam Dışı

- Gerçek bankacılık veya müşteri verileri
- Gerçek ödeme gerçekleştirme
- Gerçek kredi veya operasyonel risk modelleme
- Negatif maliyet veya risk değerleri
- Dijkstra's Algorithm veya Bellman-Ford'un yeniden uygulanması
- İkiden fazla kaynak kısıtı
- Weighted multi-objective optimization
- Pareto-frontier algoritmaları
- Dominance pruning uygulaması
- Sparse DP uygulaması
- Rolling array optimizasyonu
- Minimum-cost flow
- Likidite ve kapasite kısıtları
- Dinamik yönlendirme güncellemeleri
- Üretim ölçeğinde benchmarking
- API veya veritabanı entegrasyonu
- Yeni bağımlılıklar

## 11. Kabul Kriterleri

Sonlu tamsayı maliyet ve riskler kesin olarak karşılaştırılır. Ulaşılamayan state'ler tutarlı biçimde `math.inf` kullanır. Kriterler tamamlanmış notebook üzerinden değerlendirildi. Sonuçlar tablonun ardından listelenmiştir.

| # | Kriter | Doğrulama yöntemi |
|---|---|---|
| AC-1 | Geçersiz graph kayıtları, edge özellikleri ve yönlendirme bütçeleri `ValueError` üretir | List olmayan girdi, dictionary olmayan kayıt, `risk` dahil eksik alanlar, yinelenen/boş/string olmayan ID ve adlar, bilinmeyen uç noktalar, boolean/floating-point/negatif/sayısal olmayan ağırlık ve riskler, yinelenen directed edge'ler, self-loop'lar, boş node veri kümesi, bilinmeyen source veya target ve negatif/boolean/tamsayı olmayan `K` veya `R` için `ValueError` assertion'ı |
| AC-2 | Yapısal graph ground truth'u onaylı veri kümesiyle eşleşir | 7 vertex, 12 directed edge, toplam ağırlık 63, toplam risk 19, source `A`, target `F`, varsayılan `K = 3` ve `R = 4`, duyarlılık maksimumları `K = 5` ve `R = 10` ve ulaşılamayan `G` vertex'i için assertion |
| AC-3 | Canonical graph gösterimi deterministiktir | Sıralı vertex'ler, source ve destination'a göre sıralı 4-tuple edge'ler, yedi vertex ve on iki edge'in tamamı ve yeniden sıralanan kayıtlarda aynı sonuç için assertion |
| AC-4 | Dense DP base state'i ve katman bağımsızlığı doğrudur | `dp[0][0][A] = 0`, diğer her state için `math.inf`, `R + 1` risk satırlı `K + 1` katman, her satırda her vertex ve satırlar arasında paylaşılmayan dictionary için assertion |
| AC-5 | Transition'lar yalnızca önceki hop katmanını ve doğru önceki risk state'ini okur | Zincir fixture'ı (`K = 1` ile `A → B → C` için `C` ulaşılamaz), exact-risk isolation fixture'ı ve saklanan `(previous vertex, previous risk)` predecessor'ları için assertion |
| AC-6 | Baseline exact-state maliyetleri bağımsız ground truth ile eşleşir | Listelenen on state dahil `K = 5`, `R = 10` için 462 dense state'in tamamının kesin karşılaştırılması (38 ulaşılabilir, 424 ulaşılamayan, katman başına `[1, 2, 5, 9, 11, 10]`) |
| AC-7 | Varsayılan çözüm ve seçilen bütçe çifti çözümleri beklenen sonuçlarla eşleşir | Varsayılan çift, Bölüm 5'in 13 çifti ve kısıtsız/yalnızca hop/yalnızca risk referansları için maliyet, hop, risk ve rotanın kesin karşılaştırılması |
| AC-8 | Yeniden kurulan walk'lar directed edge uygunluğunu, exact maliyeti, exact riski ve iki bütçeyi sağlar | Başlangıç ve bitiş vertex'leri, mevcut directed edge'ler, seçilen hop'a eşit edge sayısı, tablo değerlerine eşit bağımsız toplanmış maliyet ve risk, en fazla `K` hop ve en fazla `R` risk için assertion |
| AC-9 | Uygun çözümü olmayan, sıfır bütçeli ve source ile target'ın eşit olduğu durumlarda davranış doğrudur | Uygun çözümü olmayan çiftler ve ulaşılamayan hedef için `(math.inf, None, None, [])`, zero-risk edge'lerle `R = 0` için uygun rota, sıfır hop bütçesi ve `(0, 0, 0, [source])` için assertion |
| AC-10 | Strict state improvement ve nihai maliyet-hop-risk tie-breaking deterministiktir | İlk eşit maliyetli predecessor'ın korunması, `K = 4`, `R = 10` için risk 5'in seçilmesi ve eşit maliyetli alternatif fixture'larda en az hop/en düşük risk seçimleri için assertion |
| AC-11 | Zero-cost edge'ler, zero-risk edge'ler, cycle'lar ve tekrarlanan vertex state'leri doğru işlenir | Zero-cost ve zero-risk edge/cycle fixture'ları ile tekrarlanan vertex içeren exact state'in enumeration ile eşleşmesi ve vertex tekrarlamayan seçilmiş rota için assertion |
| AC-12 | Bağımsız bounded walk enumeration her DP state'ini ve yeniden kurulan rotayı doğrular | Baseline ve fixture'larda ulaşılamayan state'ler dahil tam dense tabloyu enumeration ile karşılaştırma; her yeniden kurulan rotayı ve nihai seçimi bağımsız doğrulama |
| AC-13 | Özgün girdiler ve saklanan baseline state'leri değişmez | Her işlemden önceki ve sonraki deep copy'leri karşılaştırma |
| AC-14 | Notebook temiz kernel'den bağımsız çalışır | Önceki notebook'lardan import olmadan `jupyter nbconvert --execute` ile temiz kernel'de çalıştırma |
| AC-15 | Notebook onaylı öğretim kapsamına, hücre bütçesine ve belgelenmiş kod bütçesine uyar | Bölüm 8 hedefleri içinde hücre sayısı, üç alıştırma, bir görselleştirme, Bölüm 8 bütçesi içinde kod satırları ve Bölüm 10 öğelerinin bulunmaması |

### Nihai doğrulama sonuçları

Her kriter tamamlanmış notebook üzerinden Restart & Run All eşdeğerleriyle (temiz namespace ve temiz kernel) değerlendirildi. Kanıt, bunu sağlayan notebook hücresini belirtir.

| # | Durum | Kanıt |
|---|---|---|
| AC-1 | PASS | Hücre 8: 26 geçersiz graph girdisi ve 12 geçersiz yönlendirme isteği `ValueError` üretti |
| AC-2 | PASS | Hücre 7 ve 29: 7 vertex, 12 edge, toplam ağırlık 63, toplam risk 19, source, target, bütçeler ve `G` |
| AC-3 | PASS | Hücre 7, 8 ve 13: sıralı vertex ve edge'ler; yeniden sıralanan kayıtlarda aynı tablolar |
| AC-4 | PASS | Hücre 12: base state, 4 ve 6 katman, `R + 1` satır, tüm vertex'ler ve paylaşılmayan dictionary |
| AC-5 | PASS | Hücre 12 ve 13: zincir fixture'ı, exact-risk izolasyonu ve saklanan dört predecessor |
| AC-6 | PASS | Hücre 23: 462 state'in tamamı enumeration'a eşit (38 ulaşılabilir, 424 ulaşılamayan, katman başına `[1, 2, 5, 9, 11, 10]`) |
| AC-7 | PASS | Hücre 17, 19, 23 ve 29: varsayılan çift, 13 çift, yalnızca hop çifti `(3, 10)` ve 66 çiftin tamamının enumeration ile karşılaştırılması |
| AC-8 | PASS | Hücre 17, 19 ve 23: uç noktalar, hop sayısı, directed edge'ler ve bağımsız toplanmış maliyet ve risk |
| AC-9 | PASS | Hücre 13 ve 17: uygun çözümü olmayan çiftler, ulaşılamayan hedef, sıfır bütçeler ve `(0, 0, 0, [source])` |
| AC-10 | PASS | Hücre 13 ve 17: ilk eşit maliyetli predecessor, `K = 4`, `R = 10` için risk 5 ve en düşük riskten önce en az hop |
| AC-11 | PASS | Hücre 13, 17, 23 ve 29: zero-cost ve zero-risk fixture'lar, exact state `(4, 8, B)` ve vertex tekrarlamayan seçilmiş rotalar |
| AC-12 | PASS | Hücre 23 ve 24: 15 enumeration çalışması, 961 exact state, rota denetimleri ve seçimlerin enumeration ile karşılaştırılması |
| AC-13 | PASS | Hücre 12, 17, 23 ve 29: kayıtların, graph'ın ve saklanan tabloların deep-copy snapshot'ları |
| AC-14 | PASS | Önceki notebook'lardan import olmadan, temiz kernel'den doğrudan ve `uv run --locked --no-sync` üzerinden `jupyter nbconvert --execute` |
| AC-15 | Onaylı istisnalarla PASS | 30 hücre (15 Markdown, 15 kod), üç alıştırma, bir heatmap, Bölüm 10 öğeleri yok. Kod bütçesi 765 satır. Özgün 550–650 hedefine ulaşılamadı |

AC-15 ayrıca belgelenmiştir: kod bütçesi, Bölüm 8'de "Nihai notebook ve kod bütçesi" altında listelenen onaylı aşama istisnalarıyla özgün planı aşar. Heatmap'in Matplotlib görüntüsü PNG olarak incelendi. Notebook'un JupyterLab veya dışa aktarılan HTML görünümü **incelenmedi**.

## 12. Geliştirme Yol Haritası

| Aşama | Açıklama | Durum |
|---|---|---|
| Aşama 01 | İş Problemi ve Kapsam | Tamamlandı |
| Aşama 02 | Sentetik Veri Kümesi ve State Modelleme | Tamamlandı |
| Aşama 03 | Multi-Dimensional Dynamic Programming | Tamamlandı |
| Aşama 04 | Path Reconstruction ve Kısıt Duyarlılığı | Tamamlandı |
| Aşama 05 | Bağımsız Doğruluk ve Karmaşıklık | Tamamlandı |
| Aşama 06 | Mühendislik Kararı ve Nihai Doğrulama | Tamamlandı |

Sonraki aşama başlamadan önce her aşama onay gerektirir.

## 13. Beklenen Öğrenme Çıktıları

Katılımcılar:

- Hop ve risk bütçelerinin vertex başına tek distance yerine neden genişletilmiş state gerektirdiğini açıklayabilir.
- Base case, önceki risk state'i ve strict improvement dahil `dp[k][r][v]` recurrence bağıntısını yazıp izleyebilir.
- Tablonun neden yalnızca önceki hop katmanını okuduğunu, maliyetleri ileri taşımadığını ve risk state'lerini birleştirmediğini açıklayabilir.
- `(previous vertex, previous risk)` predecessor'ları üzerinden rota kurup edge sayısını, maliyetini ve riskini doğrulayabilir.
- Maliyet, hop, risk sırasıyla hop katmanları ve risk değerleri arasından en iyi hedef state'i seçebilir; uygun çözümü olmayan hedefi `math.inf`, `None`, `None` ve boş rota ile gösterebilir.
- Dört referans problemi kullanarak her kısıtın feasibility ve optimality'yi nasıl değiştirdiğini açıklayabilir.
- Exact-state walk'larda vertex tekrarı olabilirken seçilen optimal rotada neden gerekmediğini açıklayabilir.
- Ulaşılamayan state'ler dahil dense tabloyu bağımsız bounded walk enumeration ile doğrulayabilir.
- `O((K + 1)(R + 1)V)` depolaması dahil her aşamanın karmaşıklığını belirtip neden pseudo-polynomial olduğunu açıklayabilir.
- Eklenen her kaynak boyutuyla state space'in nasıl büyüdüğünü açıklayabilir; sparse representation ve dominance pruning'i bu laboratuvarın ötesindeki fikirler olarak adlandırabilir.
- Sonuçları gerçek transfer ücreti veya risk ölçümü olarak değil, sentetik eğitim değerleri olarak ele alabilir.

