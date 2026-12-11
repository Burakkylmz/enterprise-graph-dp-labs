# LAB 07 — Constrained Payment Routing

## 1. Genel Bakış

| Öğe | Değer |
|---|---|
| Lab | 07 |
| Başlık | Constrained Payment Routing |
| Oturum | Gün 02 — Oturum 07 |
| Konu | Exact-Hop Dynamic Programming ile Hop-Constrained Shortest Paths |
| Dil | Python 3.12 |
| Biçim | Jupyter Notebook, eğitmen eşliğinde |
| Notebook | `labs/lab07/lab07_constrained_payment_routing.ipynb` |
| Hedef Uygulama Süresi | ~30 dakika, planlanan üst sınır 40 dakika; doğrulanmamış planlama hedefidir, gerçek bir sınıfta henüz doğrulanmadı |
| Veri | Tamamen sentetik |

Bu lab **en fazla K hop** kullanan en ucuz bankalar arası ödeme rotasını bulur. Katılımcılar,
hop bütçesi altında vertex başına tek shortest distance değerinin neden yetmediğini görür,
state'i `(hops used, vertex)` biçiminde genişletir ve exact-hop dynamic programming tablosunu katman
katman doldurur. Ardından hedef için en iyi katmanı seçer, katman bilgisi taşıyan predecessor'larla
uygulanabilir rota oluşturur ve hop bütçesinin optimal maliyeti nasıl değiştirdiğini inceler.

Lab, LAB 06 başlangıç veri kümesini kopya olarak kullanır; ancak LAB 01–LAB 06'dan
**bağımsızdır**: notebook önceki notebook'lardan hiçbir şey import etmez. Matematiksel optimizasyon
alıştırmasıdır; production payment routing motoru değildir.

## 2. İş Problemi

Gönderen banka; muhabir bankalar, ödeme merkezleri, takas bankaları ve mutabakat sağlayıcıları
üzerinden alıcı bankaya ödeme göndermelidir. Her directed hop'un sentetik integer routing
maliyeti vardır. Amaç **en fazla K hop** kullanan **minimum toplam maliyetli** rotayı bulmaktır.

**Hop, ara kurum değil, bir directed edge geçişidir.** `k` hop'lu rota
`k` edge içerir ve `k − 1` ara kurumdan geçer.

Lab şu soruları yanıtlar:

- Verilen hop bütçesi altında en ucuz uygulanabilir rota nedir?
- Hop bütçesi routing maliyetini nasıl etkiler?
- Vertex başına tek distance neden yetersizdir?
- Uygulanabilir rota yoksa ne olur?
- Dynamic Programming gerekli state bilgisini nasıl korur?
- Uygulanabilir optimal rota nasıl yeniden oluşturulur?

### Maliyet modeli

Tüm ağırlıklar **sentetik integer maliyet skorlarıdır**. Gerçek transfer ücretlerini veya
para tutarlarını temsil etmez.

### Varsayımlar

- Edge maliyetleri toplanabilirdir ve seçilen rotadan bağımsızdır.
- Graph ve hop bütçesi her optimizasyon çalıştırması boyunca sabittir.
- Tek kısıt maksimum hop bütçesi `K`'dır. Kapasite veya likidite kısıtı yoktur.
- Ödeme gerçekleştirilmez.

Bu **matematiksel bir optimizasyon problemidir**; production payment routing motoru değildir.

## 3. Öğrenme Hedefleri

Bu lab sonrasında katılımcılar:

- Hop bütçesinin vertex başına tek shortest distance değerini neden yetersiz kıldığını açıklayabilir.
- Genişletilmiş `(k, v)` state'ini tanımlayıp exact-hop recurrence yazabilir.
- Yalnızca önceki katmanı okuyarak base case'ten katmanlı dynamic programming tablosu doldurabilir.
- Exact-hop tablosunu at-most-hop yanıttan ayırabilir.
- Katman bilgisi taşıyan predecessor'ları saklayıp her adımda katmanı tam bir azaltan rota
  oluşturabilir.
- Açık tie-breaking kuralıyla katmanlar arasından en iyi hedef state'ini seçebilir.
- Uygulanamaz hedefleri ve kaynak-hedef eşitliğini tutarlı ele alabilir.
- Exact-hop walk'larının vertex tekrarlayabilmesine karşın seçilen optimal rotanın neden buna gerek duymadığını açıklayabilir.
- Dynamic programming tablosunu bağımsız bounded enumeration ile doğrulayabilir.
- Tam tablonun maliyeti dahil her aşamanın zaman ve alan karmaşıklığını belirtebilir.
- Hop bütçesi büyüdükçe optimal maliyetin nasıl değiştiğini açıklayabilir.

## 4. Ön Koşullar

- Python temelleri: fonksiyonlar, listeler, sözlükler, kümeler, tuple'lar.
- LAB 06'daki shortest path terminolojisi (weighted directed graph, edge relaxation, predecessor
  eşlemesi, rota oluşturma, `math.inf` ile temsil edilen erişilemeyen vertex'ler).
- LAB 02 ve LAB 04'teki graph terminolojisi (directed edge, cycle, DAG, erişilebilirlik).
- LAB 03–LAB 05'teki Dynamic Programming terminolojisi (state, base case, transition,
  işleme sırası).
- Ortam: `pyproject.toml` içinde zaten tanımlı Python 3.12, JupyterLab, NetworkX ve Matplotlib.
- Bağımlılık değişikliği gerekmez.

LAB 06, constrained routing'i bu lab'a bırakmıştır. LAB 07, Dijkstra veya Bellman-Ford kullanmaz.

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

Ham veri gösterimleri:

- Zorunlu `node_id` ve `node_name` alanlarıyla `nodes: list[dict]`.
- Zorunlu `source`, `destination` ve `weight` alanlarıyla `edges: list[dict]`.

Tüm kayıtlar sentetiktir. Veri kümesi LAB 07 notebook'u içinde tanımlanır.

### Beklenen ana graph

| Özellik | Değer |
|---|---|
| Vertex'ler | 7 |
| Directed edge'ler | 12 |
| Toplam edge ağırlığı | 63 |
| Kaynak | `A` |
| Hedef | `F` |
| Varsayılan maksimum hop bütçesi | `K = 3` |
| `A`'dan erişilemeyen vertex | `G` |

Graph directed cycle'lar içerir; örneğin `C → D → C` (maliyet 15) ve `B → D → C → B` (maliyet 11).
Cycle'lara izin verilir. `G`'nin dışarı çıkan `G → F` edge'i vardır ancak giren edge'i yoktur;
dolayısıyla her hop katmanında `A`'dan erişilemez.

### Girdi doğrulama sözleşmesi

| Girdi | Kural |
|---|---|
| Düğüm kayıtları | `node_id` ve `node_name` alanlarını içeren sözlüklerden oluşan boş olmayan liste olmalıdır |
| Düğüm kimlikleri | Boş veya yalnızca boşluk olmayan string'ler; benzersiz, büyük/küçük harfe duyarlı; sessizce normalize edilmez |
| Düğüm adları | Boş veya yalnızca boşluk olmayan string'ler |
| Edge kayıtları | `source`, `destination` ve `weight` alanlarını içeren sözlükler listesi olmalıdır (boş liste geçerlidir) |
| Uçlar | Mevcut düğümlere referans veren boş veya yalnızca boşluk olmayan string'ler |
| Ağırlıklar | Integer; boolean ve floating-point ağırlıklar reddedilir |
| Ağırlık işareti | Yalnızca negatif olmayan (aşağıya bakın) |
| Yinelenen directed edge'ler | Reddedilir (yinelenen `(source, destination)` çifti) |
| Self-loop'lar | Reddedilir |
| Ters yönlü edge'ler | İzin verilir |
| Kaynak ve hedef | Mevcut vertex'leri tanımlayan string'ler olmalıdır; bilinmeyen kimlikler reddedilir |
| Hop bütçesi `K` | `>= 0` integer; `bool` ve diğer tipler reddedilir |
| Bilinmeyen ek alanlar | Yok sayılabilir |

Geçersiz girdiler `ValueError` üretir; özgün veri kümeleri değişmeden kalır.

**Negatif olmayan alan.** LAB 06'dan farklı olarak bu lab, optimizasyon alanını negatif olmayan
edge ağırlıklarıyla sınırlar. Sıfır ağırlıklı edge ve cycle'lar geçerlidir. Finite-horizon dynamic program,
`K` katmanın ötesine geçmediğinden ve negative-cycle sorunu yaşamadığından matematiksel olarak signed
ağırlıkları destekleyebilir. Signed maliyet senaryoları bu lab'ın **kasıtlı olarak kapsamı dışındadır**;
negatif ağırlık `ValueError` ile reddedilir.

### Bağımsız ground truth (başlangıç veri kümesi)

Tablo, uyuşan iki ayrı hesaplamadan türetilmiştir: çalışma betiğinde katmanlı recurrence
ve `A`'dan en fazla 5 hop'lu tüm walk'ların exhaustive enumeration'ı.

**Exact-hop tablosu.** `dp[k][v]`, `A`'dan `v`'ye **tam olarak** `k`
edge kullanarak ulaşmanın minimum maliyetidir. `inf`, tam `k` edge'li walk bulunmadığını gösterir.

| k | A | B | C | D | E | F | G |
|---:|---:|---:|---:|---:|---:|---:|---:|
| 0 | 0 | inf | inf | inf | inf | inf | inf |
| 1 | inf | 8 | 2 | inf | inf | inf | inf |
| 2 | inf | 5 | inf | 10 | 16 | 17 | inf |
| 3 | inf | inf | 16 | 7 | 11 | 16 | inf |
| 4 | inf | 19 | 13 | 25 | 8 | 13 | inf |
| 5 | inf | 16 | 31 | 21 | 26 | 10 | inf |

Tabloyu okuma:

- `dp[1][A]`, `inf` olur: tablo **exact-hop** olduğundan `dp[0][A] = 0` base değeri
  ileri taşınmaz. `dp[1][D]`, `inf` olur: tek katmanda in-place relaxation, yanlış biçimde
  `A → C → D` üzerinden `D`'ye değer verir.
- `dp[2][D] = 10`, `A → B → D` walk'ıdır (8 + 2). Daha ucuz `A → C → B → D` maliyeti 7'dir;
  ancak 3 hop gerektirdiğinden `dp[3][D] = 7` içinde yer alır.
- Exact-hop walk'ları **vertex tekrarlayabilir**. Örneğin `dp[4][B] = 19`, `B`'yi iki kez ziyaret eden
  `A → B → D → C → B` walk'ıdır (8 + 2 + 6 + 3).

**Katman bilgili predecessor'lar.** `predecessors[k][v]`, `(k − 1, u)` state'indeki `u` vertex'idir.

| k | B | C | D | E | F |
|---:|---|---|---|---|---|
| 1 | A | A | — | — | — |
| 2 | C | — | B | B | C |
| 3 | — | D | B | D | D |
| 4 | C | D | C | D | D |
| 5 | C | D | B | D | E |

Hiçbir katmanda `A` ve `G` için predecessor yoktur; `—` erişilemeyen state'i gösterir.

**`A → F` için at-most-K sonuçları.** En iyi hedef state'i 0–`K` katmanları arasından seçilir.

| K | Maliyet | Kullanılan hop | Seçilen rota |
|---:|---:|---:|---|
| 0 | inf | None | `[]` |
| 1 | inf | None | `[]` |
| 2 | 17 | 2 | `A → C → F` |
| 3 | 16 | 3 | `A → B → D → F` |
| 4 | 13 | 4 | `A → C → B → D → F` |
| 5 | 10 | 5 | `A → C → B → D → E → F` |

- Daha büyük bütçe yalnızca seçenek eklediğinden `K` büyüdükçe maliyet artmaz.
- `K = 3` için en ucuz uygulanabilir rota 16 maliyetlidir; kısıtsız optimumdan 6 fazladır.
  LAB 06'nın kısıtsız optimumu 10'dur ve 5 hop gerektirir; dolayısıyla buna ulaşan ilk bütçe
  `K = 5` olur. Daha büyük bütçeler iyileştiremez.
- **`K = 4` için maliyeti 13 ve hop sayısı 4 olan iki optimal rota vardır:** `A → C → B → D → F` ve
  `A → B → D → E → F`. `dp[4][F]` adayları `C` üzerinden 31, `D` üzerinden 13,
  `E` üzerinden 13'tür. Canonical edge sırasında `D → F`, `E → F`'ten önce gelir; strict
  improvement ilkini korur. Bu nedenle `(4, F)` predecessor'ı `D` olur; beklenen rota
  `A → C → B → D → F`'dir. Diğeri eşit derecede optimaldir ancak seçilmez.

Her işlemde özgün veri kümeleri ve saklanan başlangıç state'leri değişmeden kalmalıdır.

## 6. Graph Modelleme Sözleşmesi

Negatif olmayan integer ağırlıklı simple weighted directed graph: self-loop veya yinelenen
directed edge yoktur.

| Gösterim | Tip | Amaç |
|---|---|---|
| Canonical edge list | `list[tuple[str, str, int]]` | Katman transition'ları; her tuple `(source, destination, weight)` biçimindedir |
| Vertex listesi | `list[str]` | Isolated vertex ve sink'ler dahil sıralı her vertex |

Gereksinimler:

- Vertex'ler leksikografik, canonical edge'ler önce kaynağa sonra hedefe göre sıralanır.
- Vertex listesi **her** vertex'i içerir; böylece isolated ve dışarı çıkan edge'i olmayan vertex'ler
  her katmanda state alır.
- Directed edge semantiği korunur.
- Özgün düğüm ve edge kayıtları değiştirilmez.
- Graph oluşturma kısa tutulur. Kayıtları bir kez doğrular ve iki yapıyı oluşturur. LAB 06'nın
  kapsamlı yapısal doğrulama altyapısı yeniden üretilmez.

**Edge list neden katmanlı dynamic programming'e uygundur?** Her katman tüm edge'leri bir kez tarayıp
sonraki katmanı yazar. Düz, sıralı edge list işleme sırasını açık ve tekrarlanabilir yapar.
Adjacency eşlemesi gerekmez.

## 7. Algoritma Seçimi

### Vertex başına tek distance neden yetmez?

`D`'ye ulaşmanın iki yolunu düşünün:

| `D`'ye rota | Maliyet | Kullanılan hop |
|---|---:|---:|
| `A → B → D` | 10 | 2 |
| `A → C → B → D` | 7 | 3 |

`K = 3` olsun. Daha ucuz rota (maliyet 7) üç hop'u da kullandığından `D → F` ile
devam edemez. Daha pahalı rotanın (maliyet 10) bir hop'u kalmıştır; `F`'ye
`A → B → D → F` üzerinden 16 maliyetle ulaşır. Vertex başına tek değer tutan tablo yalnızca 7'yi korur,
gereken state'i atar ve `D` üzerinden uygulanabilir rota bulamaz.

Tek başına maliyet kısmi rotayı tanımlamaz: kullanılan hop sayısı hâlâ nelerin mümkün olduğunu
belirler. **State hem vertex'i hem kullanılan hop'u içermelidir.** Bu, Dijkstra's Algorithm'in
genel olarak kısıtlı problemleri çözemediği anlamına gelmez. Yalnızca vertex içeren state yetersizdir;
uygun expanded-state algoritması problemi çözebilir. Bu lab, katmanlar hop boyutunu açık kıldığı
için `(k, v)` state'leri üzerinde **Dynamic Programming** kullanır.

Özgün graph cycle içerse de state graph'ı acyclic'tir. Her transition `k − 1` katmanından
`k` katmanına ilerler; katmanlar doğal işleme sırası sağlar.

### Exact-hop Dynamic Programming sözleşmesi

`dp[k][v]`, kaynak `s`'den `v` vertex'ine **tam olarak** `k`
edge kullanarak ulaşmanın minimum maliyetidir.

- Base case: `dp[0][s] = 0`; diğer her vertex için `dp[0][v] = inf`.
- `k = 1, ..., K` için transition:

  Sonlu `dp[k − 1][u]` değerine sahip tüm gelen `(u, v)` edge'leri üzerinden
  `dp[k][v] = min(dp[k − 1][u] + weight(u, v))`.

  Böyle edge yoksa `dp[k][v] = inf`.

Gereksinimler:

- 0–`K` katmanlarını, yani `K + 1` katmanı hesaplayın.
- Transition'ları yalnızca `k − 1` katmanından okuyun. Aynı katmanda relaxation yapmayın.
- Her yeni katmanı bağımsız olarak `math.inf` ile başlatın.
- Kesin integer aritmetiği kullanın. Yalnızca erişilemeyen state'ler `math.inf` tutar.
- **Strict improvement** kullanın: eşit aday saklanan değeri değiştirmez.
- Canonical edge list'i sırayla dolaşın; eşit maliyetli transition'larda en iyi değere ulaşan
  **ilk** predecessor korunsun.
- `dp[k − 1][v]` değerini `dp[k][v]` içine **taşımayın**. Bu exact-hop tablosudur;
  at-most-hop tablosu değildir.
- `K + 1` katmanın tüm tablosunu saklayın.

### Katman bilgili predecessor sözleşmesi

- Kavramsal state: `predecessors[k][v]`. `(k, v)` state'ine her başarılı transition için
  önceki vertex `u` saklanır. Predecessor **state'i** örtük olarak `(k − 1, u)` olur.
- Erişilemeyen state'lerin ve katman 0'daki tüm state'lerin predecessor'ı yoktur (`None`).
- Reconstruction seçilen `(k, target)` state'inden başlar; her adımda katmanı **tam bir** azaltarak
  kaynağı içermesi gereken katman 0'a ulaşır. Toplanan rota bir kez ters çevrilir.
- Her katmanda aynı vertex'in farklı predecessor'ı olabileceğinden yalnızca vertex içeren
  predecessor eşlemesi kullanılmaz.
- Savunmacı kontroller hatalı zinciri reddeder: eksik, string olmayan veya bilinmeyen predecessor;
  state'i erişilemeyen predecessor; kaynak olmayan veya base maliyeti 0 olmayan ilk state.
  Katman her adımda tam bir azaldığından her zincir yapısı gereği
  katman 0'a ulaşır.
- Exact-hop walk vertex tekrarlayabilir. Birden fazla katmanda görünen vertex **hata değildir**;
  yinelenen vertex'ler reddedilmemelidir.
- Savunmacı kontroller optimality kanıtlamaz. Rota maliyeti tablo değeriyle karşılaştırılır.

### Son çözümün seçilmesi

İş kısıtı **en fazla** `K` hop olduğundan yanıt 0–`K` katmanlarını birleştirir:

1. **En düşük toplam maliyete** sahip hedef state'ini seçin.
2. Eşit maliyetlerde **en az kullanılan hop'u** seçin.
3. Seçilen katman içinde predecessor, tabloda saklanan deterministik predecessor'dır.

| Durum | Maliyet | Seçilen hop sayısı | Rota |
|---|---|---|---|
| Uygulanabilir hedef | 0–`K` katmanları üzerindeki minimum | Bu maliyete sahip en küçük katman | Yeniden oluşturulan rota |
| Uygulanamaz hedef (her katmanda `inf`) | `math.inf` | `None` | `[]` |
| Kaynak hedefe eşit | 0 | 0 | `[source]` |

Negatif olmayan ağırlıklar ve en az hop tie-breaking kuralıyla seçilen optimal rotanın cycle
içermesi gerekmez: cycle çıkarmak maliyeti artırmaz, hop sayısını azaltır. Transition'lara ayrı
simple-path kısıtı uygulanmaz.

### Edge case stratejisi

Kısa, parametreli, deterministik fixture'lar şunları kapsayacaktır:

- `K = 0`, tek vertex ve kaynak-hedef eşitliği.
- Erişilemeyen hedef ve küçük hop bütçesinde uygulanabilir rota olmaması.
- Sıfır ağırlıklı edge ve cycle'lar.
- Farklı veya aynı hop sayısına sahip eşit maliyetli alternatifler.
- Exact-hop walk'larında yinelenen vertex'ler.
- Girdi sırasından bağımsızlık.
- Geçersiz hop bütçeleri ve graph girdileri.
- Girdi değişikliğine karşı koruma.
- **Yanlışlıkla aynı katmanda relaxation yapıldığını tespit eden** fixture: `A → B → C` zincirinde
  `K = 1` için `dp[1][C]`, `inf` olmalıdır; in-place relaxation ise 2 verir.

Başlangıç tablosu, ileri taşınan base değerini (`dp[1][A]`) ve aynı katmanda
relaxation'ı (`dp[1][D]`) da tespit eder.

### Bağımsız referans doğrulama stratejisi

Bağımsız bounded enumeration, dynamic programming tablosunu küçük girdilerde doğrular.

- Doğrudan ham kayıtlardan ayrı gösterim oluşturun. Özel canonical edge list'i yeniden
  kullanmayın veya dynamic programming uygulamasını çağırmayın.
- Küçük maksimum hop bütçesine kadar, vertex tekrarına izin vererek tüm **walk'ları** listeleyin.
  Simple-path enumeration, yinelenen vertex state'lerini kaçıracağından kullanılmaz.
- Her exact-hop `(k, v)` state'inin bağımsız hesaplanan minimum maliyetini kaydedin.
- Yalnızca hedef maliyetini değil, tablonun **tüm** state'lerini enumeration ile karşılaştırın.
- Her yeniden oluşturulmuş rotayı bağımsız doğrulayın: kaynakta başlar, hedefte biter, her ardışık
  çift mevcut directed edge'dir, edge sayısı seçilen hop sayısına eşittir, `K`'yı aşmaz
  ve bağımsız toplanan maliyet tablo değerine eşittir.
- Birden fazla optimal rota varsa aynı rotalar **gerekmez**.
- Referans fonksiyonları dynamic programming uygulamasını çağırmamalıdır.

Enumeration, küçük girdi doğruluk oracle'ıdır; production routing algoritması değildir. İşi
hop bütçesiyle üstel büyüyebilir (maksimum out-degree `d` için yaklaşık `d^K` walk'a kadar).
İki uygulama aynı ham kayıtları okuduğundan ortak yapısal doğrulama, referans tarafından
bağımsız doğrulanmaz. Notebook hangi bileşenlerin ortak olduğunu belirtir.

### Karmaşıklık sözleşmesi

Gösterim: `V` vertex sayısı, `E` directed edge sayısı, `K` maksimum hop bütçesi,
`L` yeniden oluşturulmuş walk'ın edge sayısı (`L ≤ K`) ve `Δ` maksimum out-degree'dir.
Sınırlar, hashing'in beklenen sabit zamanda, kimlik karşılaştırması ve integer aritmetiğinin
sabit maliyetle çalıştığını varsayar.

| Bileşen | Zaman | Alan |
|---|---|---|
| Girdi doğrulama ve graph oluşturma | Beklenen O(V + E) | O(V + E) |
| Vertex ve canonical edge sıralama | O(V log V + E log E) | — |
| DP başlatma | O((K + 1)V) | O((K + 1)V) |
| State transition'ları | O(KE) | — |
| Predecessor'lar dahil tüm DP | O((K + 1)V + KE) | O((K + 1)V) |
| En iyi hedef state'ini seçme | O(K + 1) | O(1) |
| Katman bilgili path reconstruction | O(L + 1) | O(L + 1) çıktı |
| Walk maliyeti doğrulaması (her çağrıda vertex kümesi ve edge lookup oluşturulur) | O(V + E + L) | O(V + E) |
| Tek tablodan 0–K bütçelerinin tümü için seçim ve reconstruction | O((K + 1)²) | Rota başına O(K + 1) |
| 0–K bütçelerinin tümü için walk maliyeti doğrulaması | O((K + 1)(V + E) + (K + 1)²) | O(V + E) |
| Bağımsız referans enumeration (routing kodunun parçası değildir) | O(V + E + (K + 1)V) kurulum, i = 0..K için en fazla Σ Δ^i walk prefix'i | Referans tablosu ve en fazla KΔ + 1 girdili açık stack |

Notlar:

- Tablo `V` state içeren `K + 1` katman tutar; predecessor'lar aynı şekildedir. Tüm uygulama
  `O((K + 1)V)` depolama gerektirir. Yalnızca `O(V)` **gerektirmez**. Rolling array
  distance depolamasını azaltır ancak predecessor'ları kaybettirir; bu lab'ın
  kapsamı dışındadır.
- `K` transition katmanının her biri tüm `E` edge'i bir kez tarar; transition maliyeti `O(KE)` olur.
- `K = 0`: transition çalışmaz; maliyet `O(V)` başlatma ve sabit seçim
  işidir. `E = 0`: her transition katmanı boştur; maliyet `O((K + 1)V)` olur. Tek vertex için
  `E = 0` geçerlidir.
- Girdi doğrulama, deterministik sıralama ve bağımsız rota maliyeti doğrulaması tabloda olduğu
  gibi ayrı hesaplanır.
- Simple graph için `E ≤ V(V − 1)`; dolayısıyla `V ≥ 2` için `O(E log E) = O(E log V)` olur.
- Duyarlılık deneyi tek tablo hesaplar ve küçük bütçeler için dynamic program'ı tekrarlamaz;
  ancak `O(K + 1)` hesaplama değildir: her bütçe seçim, reconstruction ve
  walk maliyeti doğrulamasını tekrarlar.
- Referans enumeration `Δ > 1` iken `K` ile üstel büyür. `Δ ≤ 1` için `O(K + 1)`
  prefix, `Δ = 0` için yalnızca kaynağı genişletir. Genişletilen prefix sayısı stack boyutu değildir.
- Notebook assertion'ları ve grafik hiçbir sınıra dahil değildir. Ampirik performans veya
  bellek benchmark'ı yapılmaz.

## 8. Notebook Yapısı

| Bölüm | Konu |
|---|---|
| 00 | Öğrenme Hedefleri ve İş Problemi |
| 01 | Sentetik Ödeme Ağı Veri Kümesi |
| 02 | Constrained Optimization ve State Modelleme |
| 03 | Exact-Hop Dynamic Programming |
| 04 | State Tabanlı Path Reconstruction |
| 05 | Hop Kısıtı Duyarlılığı ve Görselleştirme |
| 06 | Bağımsız Doğruluk Doğrulaması |
| 07 | Karmaşıklık Analizi |
| 08 | Mühendislik Kararı |

Notebook yolu: `labs/lab07/lab07_constrained_payment_routing.ipynb`.

Hedef boyut: yaklaşık 15 Markdown ve 15 kod hücresi olmak üzere toplam 30 hücre; **üst sınır 35 hücre**.
Notebook üç kısa öğrenci alıştırması ve hop bütçesinin optimal maliyeti nasıl değiştirdiğini gösteren
bir statik görselleştirme içerir. Tamamlanmış sınıf materyali olarak sunulmalı; geliştirme aşaması
ifadeleri **içermemelidir**.

**Kod bütçesi.**

- İlk planlama hedefi: toplam 450–550 kod satırı; özgün planlama üst sınırı 600
  satır.
- Onaylı revize planlama üst sınırı: 650 satır.
- Son ölçülen sayı: 15 kod hücresinde **609 fiziksel kod satırı** (yorum ve boş satırlar dahil).
  İlk 450–550 hedefine **ulaşılamadı**; özgün 600 satır sınırı onaylı bütçe
  istisnaları kapsamında aşıldı.
- Onaylı istisnalar: Bölüm 01 ve 02'deki veri kümesi, doğrulama ve fixture hücreleri 263
  satır kullanır; bunlara 80 satırı aşan tek kod hücresi olan 103 satırlık fixture hücresi dahildir.
  Bölüm 04 ve 05'in reconstruction ve duyarlılık hücreleri onaylı 130 satır tahsisini kullanır.
- Kısım başına satırlar: 263 (Bölüm 01–02), 90 (Bölüm 03), 130 (Bölüm 04–05), 93 (Bölüm 06) ve
  33 (Bölüm 08).
- 60 satırın altındaki kod hücrelerini tercih edin; 80 satırı aşanları raporlayın.
- Ana dynamic programming uygulamasını kısa tutun, özlü parametreli fixture'lar kullanın ve
  doğrulama altyapısını tekrarlamayın.
- Okunabilirlik, satır sınırından önceliklidir. Bütçeye ulaşmak için sıkıştırılmış biçimlendirme
  kabul edilmez; gereken bütçe istisnası uygulamadan önce raporlanır.

### Notebook'u çalıştırma

Proje ortamı kurulduktan sonra (`uv sync`) depo kökünden çalıştırın:

```text
uv run jupyter lab labs/lab07/lab07_constrained_payment_routing.ipynb
```

Hücreleri yukarıdan aşağıya çalıştırın ("Restart & Run All"); sonraki hücreler önceki değişkenleri yeniden kullanır.
Commit edilen notebook'un çıktıları temizlenmiş olarak tutulur.

## 9. Kapsam Kısıtları

- Eğitmen eşliğinde ~30 dakikalık yönlendirmeli uygulama; planlama üst sınırı 40 dakika
  (yalnızca hedef süreler; doğrulanmadı).
- Katılımcıların tüm kodu sıfırdan yazması beklenmez.
- Küçük, statik, sentetik veri kümesi (7 düğüm, 12 edge) ve edge case'ler için küçük fixture'lar.
- Üç kısa öğrenci alıştırması ve bir statik görselleştirme.
- Assertion tabanlı temel doğruluk doğrulaması ve kısa karmaşıklık analizi.
- Temiz kernel'den bağımsız çalıştırma; önceki LAB'lara bağımlılık yoktur.
- Yeni bağımlılık, mimari, design pattern veya sınıf hiyerarşisi yoktur.
- Tek kısıt hop bütçesidir. Multi-constraint routing LAB 08'e ayrılmıştır.

## 10. Kapsam Dışı

- Gerçek müşteri veya banka işlem verileri
- Gerçek ödeme gerçekleştirme
- Signed edge-weight senaryoları
- Negative-cycle analizi
- Dijkstra's Algorithm veya Bellman-Ford'u yeniden uygulama
- Multi-constraint routing (LAB 08)
- Likidite ve kapasite kısıtları
- Multi-objective optimization
- Minimum-cost flow
- K-shortest paths
- Rolling array optimizasyonu
- Dynamic shortest path bakımı
- Production ölçeğinde performans veya bellek benchmark'ı
- API veya veritabanı entegrasyonu
- Yeni bağımlılıklar

## 11. Kabul Kriterleri

Sonlu integer maliyetler tam eşitlikle karşılaştırılır. Erişilemeyen state'ler tutarlı biçimde `math.inf` kullanır.
Uygulama ve doğrulaması mevcut olmadan hiçbir kriter başarılı olarak işaretlenmez.

| # | Kriter | Doğrulama yöntemi |
|---|---|---|
| AC-1 | Geçersiz graph girdileri ve hop bütçeleri `ValueError` üretir | Liste olmayan girdi, sözlük olmayan kayıt, eksik alan, yinelenen, boş veya string olmayan kimlik/ad, bilinmeyen uç, boolean, floating-point veya negatif ağırlık, yinelenen directed edge, self-loop, boş düğüm veri kümesi, bilinmeyen kaynak/hedef ve negatif, boolean veya integer olmayan `K` için `ValueError` assertion'ı |
| AC-2 | Sentetik graph bağımsız yapısal ground truth ile eşleşir | 7 vertex, 12 directed edge, toplam ağırlık 63, kaynak `A`, hedef `F`, varsayılan `K = 3` ve erişilemeyen `G` vertex'i için assertion |
| AC-3 | Deterministik canonical gösterim tüm vertex ve edge'leri korur | Sıralı vertex ve canonical edge, yedi vertex'in ve on iki edge'in tümünün bulunması ve yeniden sıralanmış kayıtlarda aynı sonuç için assertion |
| AC-4 | Katman sıfır exact-hop base case ile eşleşir | `dp[0][A] = 0` ve diğer her vertex için `inf` assertion'ı |
| AC-5 | State transition'ları yalnızca önceki katmanı okur | Zincir fixture'ı (`A → B → C` için `dp[1][C] = inf`), `dp[1][A] = inf` ve `dp[1][D] = inf` assertion'ı |
| AC-6 | Tüm başlangıç exact-hop tablosu bağımsız ground truth ile eşleşir | Yedi vertex'in tamamı için 0–5 katmanlarını Bölüm 5 tablosuyla tam eşitlik karşılaştırması |
| AC-7 | At-most-hop hedef çözümleri `K = 0`–`5` için beklenen sonuçlarla eşleşir | Maliyet, kullanılan hop ve rotayı Bölüm 5 tablosuyla tam eşitlik karşılaştırması |
| AC-8 | Yeniden oluşturulan rotalar uygulanabilirdir, hop bütçesine uyar ve optimal maliyetle eşleşir | Başlangıç/bitiş vertex'leri, mevcut directed edge'ler, seçilen hop'a eşit ve en fazla `K` olan edge sayısı, tablo değerine eşit bağımsız toplanmış maliyet için assertion |
| AC-9 | Uygulanamaz hedefler ve kaynak-hedef eşitliği doğru ele alınır | `K = 0, 1` ve `G` için maliyet `math.inf`, hop `None`, rota `[]`; kaynak için maliyet 0, hop 0, rota `[source]` assertion'ı |
| AC-10 | Eşit maliyetli transition'lar ve son seçim onaylı tie-breaking sözleşmesine uyar | `(4, F)` state'i için predecessor `D`, `K = 4` için `A → C → B → D → F` rotası ve eşit maliyetli alternatif fixture'larında en az hop seçimi için assertion |
| AC-11 | Cycle, sıfır ağırlıklı edge ve yinelenen vertex içeren exact-hop state'leri doğru ele alınır | `(4, B)` state'i için `A → B → D → C → B` walk'ı; sıfır ağırlıklı edge ve cycle fixture'larını enumeration'a karşı assertion |
| AC-12 | Bağımsız bounded enumeration, state doğruluğunu ve rota uygunluğunu doğrular | Başlangıçta ve fixture'larda her tablo state'ini bağımsız walk enumeration ile karşılaştırma |
| AC-13 | Özgün girdiler ve saklanan başlangıç state'leri değişmeden kalır | Her işlem öncesi ve sonrası deep copy'leri karşılaştırma |
| AC-14 | Notebook, önceki LAB'lardan bağımsız olarak temiz kernel'den başarıyla çalışır | `jupyter nbconvert --execute` ile temiz kernel çalıştırması |
| AC-15 | Notebook onaylı eğitim kapsamına ve hücre bütçesine uyar | Hücre sayıları Bölüm 8 hedefleri, kod satırları bütçe içinde; Bölüm 10 öğeleri yok |

## 12. Geliştirme Yol Haritası

| Aşama | Açıklama | Durum |
|---|---|---|
| Aşama 01 | İş Problemi ve Kapsam | Tamamlandı |
| Aşama 02 | Sentetik Veri Kümesi ve State Modelleme | Tamamlandı |
| Aşama 03 | Exact-Hop Dynamic Programming | Tamamlandı |
| Aşama 04 | Path Reconstruction ve Hop Duyarlılığı | Tamamlandı |
| Aşama 05 | Doğruluk Testleri ve Karmaşıklık | Tamamlandı |
| Aşama 06 | Mühendislik Kararı ve Doğrulama | Tamamlandı |

Her aşama, bir sonraki başlamadan önce onay gerektirir.

## 13. Beklenen Öğrenme Kazanımları

Katılımcılar:

- Hop bütçesinin vertex başına tek distance yerine neden expanded state gerektirdiğini açıklayabilir.
- Base case ve strict improvement dahil exact-hop recurrence yazıp izleyebilir.
- Tablonun neden yalnızca önceki katmanı okuduğunu ve değerleri ileri taşımadığını açıklayabilir.
- Katman bilgili predecessor'larla rota oluşturup edge sayısı ve maliyetini doğrulayabilir.
- Katmanlar arasından en iyi hedef state'ini seçebilir; uygulanamaz hedefi `math.inf`,
  `None` ve boş rotayla temsil edebilir.
- Exact-hop walk'larının vertex tekrarlayabilmesini ve seçilen optimal rotanın buna neden gerek duymadığını açıklayabilir.
- Hop bütçesi büyüdükçe optimal maliyetin nasıl değiştiğini tahmin edebilir.
- Dynamic programming tablosunu bağımsız bounded enumeration ile doğrulayabilir.
- Tam tablonun `O((K + 1)V)` depolaması dahil her aşamanın karmaşıklığını belirtebilir.
- Sonuçları gerçek transfer ücretleri olarak değil, sentetik eğitim değerleri olarak değerlendirebilir.

