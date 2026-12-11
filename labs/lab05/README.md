# LAB 05 — Hiyerarşik Risk Toplulaştırma

## 1. Genel Bakış

| Öğe | Değer |
|---|---|
| Lab | 05 |
| Başlık | Hiyerarşik Risk Toplulaştırma |
| Oturum | Gün 02 — Oturum 05 |
| Konu | Tree Dynamic Programming |
| Dil | Python 3.12 |
| Biçim | Jupyter Notebook, eğitmen eşliğinde |
| Notebook | `labs/lab05/lab05_tree_dynamic_programming.ipynb` |
| Hedef Uygulama Süresi | ~30 dakika (90 dakikalık bir oturum içinde); gerçek bir sınıfta henüz doğrulanmadı |
| Veri | Tamamen sentetik |

Bu lab, kredi portföyü risk verilerini hiyerarşik bir organizasyon ağacı (banka, iş
birimleri, bölge müdürlükleri ve şubeler) üzerinde toplulaştırır. Katılımcılar bir rooted tree'yi
doğrular, post-order sırasıyla dolaşır ve Tree Dynamic Programming kullanarak her organizasyon
alt ağacı için kesin bir state hesaplar.

Lab, LAB 01–LAB 04'ten bağımsızdır. Hiyerarşik state toplulaştırma üzerine bir eğitim
alıştırmasıdır; kombinatoryal optimizasyon problemi veya düzenleyici risk hesaplama motoru değildir.

## 2. İş Problemi

Bir banka, kredi portföylerini şube düzeyinde tutar. Şubeler bölge müdürlüklerine, bölge
müdürlükleri iş birimlerine, iş birimleri ise bankaya bağlıdır. Yaprak portföylere bağlı risk
verilerinin bu hiyerarşi boyunca yukarıya doğru toplulaştırılması gerekir.

Lab şu soruları yanıtlar:

- Her organizasyon alt ağacının toplam exposure değeri nedir?
- Her alt ağacın toplam expected loss değeri nedir?
- Exposure ağırlıklı probability of default nedir?
- Her toplama kaç yaprak portföy katkıda bulunur?
- Yaprak düzeyindeki risk parametrelerinin değişmesi ata state'lerini nasıl etkiler?
- Hiyerarşik toplulaştırmada double counting nasıl önlenir?

Bu bir **hiyerarşik state toplulaştırma** problemidir: her alt ağaç, yaprak portföylerini
küçük ve kesin biçimde birleştirilebilir bir state ile özetler.

## 3. Öğrenme Hedefleri

Bu lab sonrasında katılımcılar:

- Bir hiyerarşiyi rooted tree olarak modelleyip yapısını doğrulayabilir.
- Yerel şema doğrulaması, genel ağaç geçerliliği ve düğüm rolüne göre risk alanı doğrulamasını ayırt edebilir.
- Açık bir stack ile iterative depth-first post-order traversal uygulayabilir.
- Tree DP için çok bileşenli bir subtree state, base case ve transition tanımlayabilir.
- Exposure, expected loss ve yaprak sayısını double counting olmadan bottom-up toplulaştırabilir.
- Kesin integer state'lerden exposure ağırlıklı PD ve expected loss rate türetebilir.
- Alt düğümlerin PD değerlerinin ağırlıksız ortalamasını almanın neden yanlış olduğunu açıklayabilir.
- Veri kümesinin bir kopyası üzerinde kontrollü risk duyarlılık deneyi yapabilir.
- Her aşamanın zaman ve alan karmaşıklığını belirtebilir.
- İş yüküne dayalı mühendislik kararı verebilir.

## 4. Ön Koşullar

- Python temelleri: fonksiyonlar, listeler, sözlükler, kümeler, tuple'lar.
- LAB 02'deki graph terminolojisi (vertex, directed edge, adjacency list, DFS ve stack).
- LAB 03 ve LAB 04'teki Dynamic Programming terminolojisi (state, base case, transition,
  işleme sırası).
- Ortam: `pyproject.toml` içinde zaten tanımlı Python 3.12, JupyterLab, NetworkX ve Matplotlib.
- Bağımlılık değişikliği gerekmez.

## 5. Sentetik Veri Kümesi Sözleşmesi

| Düğüm Kimliği | Düğüm Adı | Üst Düğüm Kimliği | EAD (TRY) | PD (bps) | LGD (bps) |
|---|---|---|---:|---:|---:|
| BANK | Bank Headquarters | None | None | None | None |
| RETAIL | Retail Banking | BANK | None | None | None |
| CORP | Corporate Banking | BANK | None | None | None |
| REGION | Corporate Region | CORP | None | None | None |
| BR-A | Branch A | RETAIL | 1000000 | 100 | 4000 |
| BR-B | Branch B | RETAIL | 2000000 | 300 | 5000 |
| BR-C | Branch C | REGION | 3000000 | 200 | 4000 |
| BR-D | Branch D | REGION | 4000000 | 400 | 5000 |

Düğüm kaydı alanları: `node_id`, `node_name`, `parent_id`, `exposure_try`, `pd_bps`, `lgd_bps`.
Gösterim: `list[dict]`. Tüm veriler sentetiktir; gerçek banka veya müşteri verisi kullanılmaz.

Birimler: EAD (exposure at default), TRY cinsindendir. PD (probability of default) ve LGD (loss given
default), basis point cinsindendir; 10000 bps = 100%.

### Yapısal girdi sözleşmesi

- Üst düzey girdi bir listedir; her kayıt, gerekli tüm alanları içeren bir sözlüktür.
- Düğüm kimlikleri benzersiz, boş olmayan, büyük/küçük harfe duyarlı string'lerdir. Düğüm adları boş olmayan string'lerdir.
  Yalnızca boşluk içeren kimlikler ve adlar reddedilir. Kimlikler sessizce normalize edilmez.
- `parent_id`, `None` veya mevcut bir düğümün kimliğidir. Bir düğümün kendisini üst düğüm
  göstermesi reddedilir. İleri üst düğüm referansları (üst düğümün alt düğümden sonra listelenmesi) kabul edilir.
- Boolean değerler integer olarak kabul edilmez.
- Exposure, verildiğinde negatif olmayan bir integer'dır. PD ve LGD, verildiğinde 0 ile 10000
  arasında (sınırlar dahil) integer değerlerdir.
- İç düğümlerin üç risk girdi alanı da `None` olur. Yaprak düğümler bu üç alanın tamamında geçerli
  değerlere sahiptir. Sıfır exposure değerli yaprak portföyler geçerlidir.
- Geçersiz girdi `ValueError` üretir. Özgün girdi verisi hiçbir zaman değiştirilmez.

Düğüm tipi, risk alanlarının varlığından değil, gerçek alt düğüm ilişkilerinden çıkarılır.
İç düğümlerin risk değerleri, doğrudan portföy girdileri değil, türetilmiş state'lerdir.

Üç sorumluluk birbirinden ayrı tutulur:

| Sorumluluk | Örnekler |
|---|---|
| Yerel şema doğrulaması | Kayıt tipi, zorunlu alanlar, kimlik ve ad kuralları, integer ve aralık kontrolleri, geçerli üst düğüm referansı |
| Genel ağaç geçerliliği | Tam olarak bir kök, cycle olmaması, tüm düğümlere kökten erişilebilmesi |
| Düğüm rolüne göre risk alanı doğrulaması | İç düğümler risk girdisi taşımaz; yaprak düğümler üçünü de taşır |

Rol doğrulaması üst-alt düğüm ilişkilerine bağlı olduğundan ağaç oluşturma adımından sonra yapılır.

### Risk varsayımları

- Yaprak portföyler birbirinden ayrıdır; exposure tanımları ve risk parametrelerinin zaman
  ufukları uyumludur.
- Expected loss için basitleştirilmiş eğitim formülü `EL = EAD × PD × LGD` kullanılır; PD ve LGD,
  basis point'ten orana dönüştürülür. Bu bir yaklaşımdır; IFRS 9 veya düzenleyici
  hesaplama değildir.

### Bağımsız ground truth (onaylı veri kümesi)

| Düğüm | Exposure (TRY) | Expected Loss (TRY) | Ağırlıklı PD (%) | Yaprak Sayısı |
|---|---:|---:|---:|---:|
| BR-A | 1000000 | 4000 | 1.00 | 1 |
| BR-B | 2000000 | 30000 | 3.00 | 1 |
| RETAIL | 3000000 | 34000 | 2.333333... | 2 |
| BR-C | 3000000 | 24000 | 2.00 | 1 |
| BR-D | 4000000 | 80000 | 4.00 | 1 |
| REGION | 7000000 | 104000 | 3.142857... | 2 |
| CORP | 7000000 | 104000 | 3.142857... | 2 |
| BANK | 10000000 | 138000 | 2.90 | 4 |

Kökün (`BANK`) kesin integer state'i:

| Bileşen | Değer |
|---|---:|
| `total_exposure` | 10000000 |
| `weighted_pd_numerator` | 2900000000 |
| `expected_loss_numerator` | 13800000000000 |
| `leaf_count` | 4 |

Banka düzeyinde beklenen loss rate: 1.38%. Bu değerler, ölçülmüş düzenleyici risk metrikleri değil,
sentetik hesaplama sonuçlarıdır.

### Risk duyarlılık deneyi (Alıştırma 3)

Öğrenciler önce sonucu tahmin eder (Alıştırma 3). Ardından notebook, veri kümesinin deep copy'si üzerinde
`BR-D` PD değerini 400 bps'ten 600 bps'e çıkarır; exposure ve LGD'yi değiştirmez, ağacı yeniden
oluşturur ve aynı fonksiyonlarla tüm state'leri yeniden hesaplar.

| Düğüm | Önceki Expected Loss (TRY) | Sonraki Expected Loss (TRY) |
|---|---:|---:|
| BR-D | 80000 | 120000 |
| REGION | 104000 | 144000 |
| CORP | 104000 | 144000 |
| BANK | 138000 | 178000 |

- Bankanın expected loss değeri 40000 TRY artar. Bankanın ağırlıklı PD değeri 3.70%, expected
  loss rate değeri ise 1.78% olur.
- Duyarlılık deneyindeki `BANK` state'i `(10000000, 3700000000, 17800000000000, 4)` olur.
- Yalnızca `BR-D`, `REGION`, `CORP` ve `BANK` state'leri değişir. `RETAIL` alt ağacı (`BR-A`,
  `BR-B`, `RETAIL`) ve `BR-C` değişmez; her düğüm için toplam exposure ve yaprak sayısı da
  değişmez.
- Özgün veri kümesi, ağaç, düğüm kayıtları, post-order ve başlangıç state'leri değişmeden kalır.

Bu, tam yeniden hesaplamayla yapılan bir duyarlılık analizidir; incremental update motoru değildir.

## 6. Graph Modelleme Sözleşmesi

Hiyerarşi, üst düğümden alt düğüme edge'ler içeren directed rooted tree'dir.

- Ana gösterim: `dict[str, list[str]]` (üst düğüm kimliğinden alt düğümlerine eşleme). İkinci
  eşleme olan `node_records`, her düğüm kaydının bağımsız kopyasını tutar. Bir vertex'in üst düğümü,
  kaydındaki `parent_id` alanından bulunabildiği için ayrı bir üst düğüm eşlemesi döndürülmez.
- Yapraklar da (boş alt düğüm listesiyle) dahil olmak üzere her vertex adjacency list'te yer alır.
- Alt düğümler kimliklerine göre leksikografik sıralanır; eşleme anahtarları deterministiktir.

Ağaç gereksinimleri:

- Tam olarak bir kök vardır ve kök dışındaki her düğümün tam olarak bir üst düğümü vardır.
- Kökten tüm vertex'lere erişilebilir; directed cycle yoktur.
- Birden fazla kök ve bağlantısız bileşenler reddedilir.
- Geçerli bir kökün yanında bulunan bağlantısız cycle dahil, döngüsel üst düğüm ilişkileri reddedilir.
- Boş veri kümeleri reddedilir. Tek bir geçerli yaprak düğüm, geçerli bir rooted tree'dir.

V vertex içeren geçerli bir ağacın tam olarak V − 1 edge'i vardır. Bu koşul **gerekli ancak yeterli değildir**:
V − 1 edge içeren bir graph, örneğin geçerli bir alt ağacın yanında bağlantısız bir cycle bulunuyorsa,
yine geçersiz olabilir. Tek kökten erişilebilirlik ve cycle bulunmaması ayrıca gösterilmelidir.

Beklenen ana hiyerarşi:

```text
BANK → CORP, RETAIL
CORP → REGION
REGION → BR-C, BR-D
RETAIL → BR-A, BR-B
```

Beklenen istatistikler: 8 vertex, 7 edge, kök `BANK`, 4 iç vertex, 4 yaprak vertex,
maksimum derinlik 3 (kök derinliği 0). Yaprak vertex'ler farklı derinliklerde bulunur (`BR-A` ve `BR-B`
derinlik 2'de, `BR-C` ve `BR-D` derinlik 3'te).

## 7. Algoritma Seçimi

### Fonksiyon sözleşmeleri

| Fonksiyon | Sözleşme |
|---|---|
| `validate_node_inputs(nodes) -> None` | İki geçişte yerel yapısal doğrulama yapar; geçersiz kayıtlar, risk değerleri veya üst düğüm referansları için `ValueError` üretir; girdiyi değiştirmez |
| `build_rooted_tree(nodes) -> (root_id, tree, node_records)` | Girdiyi bir kez doğrular; kök kimliğini, sıralı alt düğüm eşlemesini ve bağımsız düğüm kayıtları eşlemesini döndürür. Geçersiz ağaç (genel doğrulama) veya geçersiz düğüm-rolü risk alanlarında `ValueError` üretir. Üst düğüm bilgisi `node_records` üzerinden bulunur |
| `post_order_traversal(root_id, tree) -> list[str]` | Doğrulanmış ağacın, her alt düğümün üst düğümden önce geldiği deterministik iterative post-order sırası |
| `compute_subtree_states(tree, node_records, post_order) -> dict[str, SubtreeState]` | Post-order sırasıyla her vertex için bir state üretir. Geçerli eşlemeler ve eksiksiz, geçerli bir post-order gerektirir. Traversal doğrulayıcısı değildir: üst düğümün alt düğümden önce gelmesi `KeyError` üretebilir; ancak eksik veya yinelenen vertex'ler istisnasız geçebilir |
| `derive_risk_metrics(state) -> dict[str, int \| float \| None]` | `total_exposure`, `expected_loss`, `weighted_pd`, `loss_rate` ve `leaf_count` döndürür; state'i değiştirmez |
| `reference_subtree_states(nodes) -> dict[str, SubtreeState]` | Ham kayıtlardan aynı state eşlemesini döndüren bağımsız NetworkX oracle'ı |

`SubtreeState`, `total_exposure`, `weighted_pd_numerator`, `expected_loss_numerator` ve
`leaf_count` adlı dört integer alanı içeren immutable `collections.namedtuple`'dır.
Aynı değerleri içeren sıradan bir tuple ile eşit karşılaştırılır.

Traversal ve toplulaştırma, önceden doğrulanmış bir rooted tree üzerinde çalışır.

### Iterative post-order traversal

- Açık bir stack kullanın; böylece traversal recursion derinliği sınırına takılmaz.
- Her alt düğümü üst düğümünden önce işleyin ve sıralı alt düğüm düzenine uyun.
- Geçerli bir ağaçta, ağacı değiştirmeden her vertex'i tam olarak bir kez ziyaret edin.

Onaylı veri kümesi için beklenen deterministik post-order:

`BR-C, BR-D, REGION, CORP, BR-A, BR-B, RETAIL, BANK`

### Tree Dynamic Programming

`v` vertex'inin state'i (kesin integer'lar):

| Bileşen | Anlamı |
|---|---|
| `total_exposure` | `v` alt ağacındaki yaprak exposure değerlerinin toplamı |
| `weighted_pd_numerator` | Yapraklar üzerindeki `exposure × pd_bps` toplamı |
| `expected_loss_numerator` | Yapraklar üzerindeki `exposure × pd_bps × lgd_bps` toplamı |
| `leaf_count` | Alt ağaçtaki yaprak portföy sayısı |

Yaprak base case:

- `total_exposure = exposure_try`
- `weighted_pd_numerator = exposure_try × pd_bps`
- `expected_loss_numerator = exposure_try × pd_bps × lgd_bps`
- `leaf_count = 1`

İç düğüm transition'ı: her bileşen, doğrudan alt düğümlerin state'lerindeki aynı bileşenin
toplamına eşittir.

Gereksinimler:

- Vertex'leri geçerli post-order ile işleyin ve her vertex state'ini tam olarak bir kez hesaplayın.
- State'leri düğüm kimliğiyle indekslenmiş bir eşlemede tutun ve üst düğümler için alt düğüm state'lerini yeniden kullanın.
- İç state'i, alt düğüm state'lerinin geçici listelerini oluşturmadan, dört integer accumulator ile
  doğrudan alt düğümler üzerinde tek geçişte hesaplayın.
- Her iç vertex için tüm descendants'ı ayrı ayrı listelemeyin.
- Hiyerarşi derinliğini sabit kodlamayın.
- İç düğümleri ek portföy olarak saymayın.
- DP state'lerini kesin integer olarak koruyun; erken floating-point bölme veya yuvarlama yapmayın.

Türetilmiş metrikler (kesin state'lerden hesaplanır):

| Metrik | Formül |
|---|---|
| Ağırlıklı PD (ondalık oran) | `weighted_pd_numerator / (total_exposure × 10000)` |
| Expected Loss (TRY) | `expected_loss_numerator / 100000000` |
| Expected Loss Rate | `Expected Loss / total_exposure` |

Sıfır exposure için ağırlıklı PD ve expected loss rate `None`, expected loss ise sıfırdır.
Oranlar kodda ondalık oran olarak kalır (örneğin `0.029`) ve `math.isclose` ile karşılaştırılır.
Yalnızca sunum için yüzdeye çevrilip yuvarlanır. Expected loss gösterilmeden önce yuvarlanmaz;
böylece kesirli TRY tutarı (örneğin 83.32875) korunur.

**Ağırlıksız ortalama neden yanlıştır?** Alt düğümlerin PD yüzdelerinin ortalaması portföy büyüklüğünü yok sayar.
`RETAIL` alt düğümlerinin PD değerleri 1% (1000000 TRY) ve 3%'tür (2000000 TRY): ağırlıksız ortalama
2.00%, exposure ağırlıklı PD ise 2.3333...%'tir. Banka düzeyinde dört yaprak
PD'sinin ortalaması 2.50%, exposure ağırlıklı PD ise 2.90%'dır.

**Saklanan tüm state'leri toplamak neden double counting oluşturur?** Her state, ilgili vertex'in altındaki
tüm yaprak portföyleri zaten içerir. Saklanan sekiz state'in exposure değerlerini toplamak 10000000 TRY
yerine 37000000 TRY, expected loss değerlerini toplamak ise 138000 TRY yerine 518000 TRY verir.
Her yaprağı tam olarak bir kez temsil eden, yalnızca kök state'i (veya ayrık alt ağaçların state'leri) olur.

Bu bir Tree DP toplulaştırma problemidir, optimizasyon problemi değildir: hiçbir vertex'te
yapılması gereken bir seçim yoktur.

### Bağımsız referans doğrulama stratejisi

NetworkX yalnızca bağımsız referans olarak kullanılır; özel uygulamanın yerini almaz.

- Özgün düğüm kayıtlarından doğrudan ayrı bir `nx.DiGraph` oluşturun; her düğümü (tek düğümlü
  ağaç dahil) ve üst düğümden alt düğüme edge'leri ekleyin.
- Directed tree'yi `nx.is_arborescence` ile, kökten erişilebilirliği ve üst-alt düğüm ilişkilerini
  doğrulayın. Boş veri kümeleri, geçersiz hiyerarşiler ve geçersiz düğüm-rolü risk alanları
  `ValueError` üretir.
- Her düğümün descendants'ını `nx.descendants` ile listeleyin (önbelleğe almadan, bir seferde bir
  düğüm), düğümün kendisini ekleyin, out-degree değeri 0 olan vertex'leri tutun ve exposure,
  ağırlıklı PD payı, expected loss payı ve yaprak sayısını doğrudan özgün yaprak
  kayıtlarından hesaplayın. Sıfır exposure değerli yapraklar yaprak sayısına dahildir.
- Tüm subtree state'lerini vertex kimliğine göre özel Tree DP sonuçlarıyla karşılaştırın. Türetilmiş metrikler
  kesin `Fraction` aritmetiği ve floating-point toleransıyla karşılaştırılır.

Referans; özel tree builder, post-order traversal, Tree DP toplulaştırması veya
türetilmiş metrik fonksiyonunu çağırmaz. Özel uygulamayla **yerel şema doğrulayıcısı
`validate_node_inputs` ve `SubtreeState` gösterimini paylaşır**; dolayısıyla bu ortak
bileşenleri bağımsız doğrulamaz. Descendant enumeration, küçük veri kümeleri için doğruluk oracle'ıdır;
seçilen toplulaştırma algoritması değildir.

Notebook, referansı özel pipeline ile ana veri kümesinde, on odaklı fixture'da
(duyarlılık veri kümesi dahil) ve her iki builder'ın reddetmesi gereken altı geçersiz durumda karşılaştırır.

### Karmaşıklık sözleşmesi

`V` vertex sayısı, `E` directed edge sayısı ve `d(v)`, `v` vertex'inin alt düğüm
sayısıdır. Geçerli bir ağaçta `E = V − 1` olur. Sınırlar; dictionary ve set işlemlerinin beklenen
sabit zamanda, kimlik karşılaştırmalarının ve integer aritmetiğinin sabit maliyetle çalıştığını varsayar.

| Bileşen | Zaman | Yardımcı / ek alan |
|---|---|---|
| Yapısal girdi doğrulaması | Beklenen O(V) | O(V) |
| Oluşturma (sıralamadan önce) | Beklenen O(V + E) | O(V + E) = O(V) depolama |
| Kökten erişilebilirlik doğrulaması | O(V + E) | O(V) |
| Düğüm rolü doğrulaması | O(V) | O(1) |
| Vertex kimliklerini sıralama | O(V log V) | — |
| Alt düğüm listelerini sıralama | O(Σ d(v) log d(v)) | — |
| Post-order traversal | O(V + E) = O(V) | En kötü durumda O(V) stack (O(H) değil), O(V) çıktı |
| Bottom-up Tree DP (geçerli post-order verildiğinde) | O(V + E) = O(V) | Döndürülen state'ler hariç O(1) yardımcı alan, O(V) döndürülen state |
| Türetilmiş metrikler | State başına O(1), tüm state'ler için O(V) | Tüm metrikler tutulursa O(V) |
| Referans: graph oluşturma | Beklenen O(V + E) | O(V + E) |
| Referans: descendant enumeration | En kötü durumda O(V²) | Çıktı state'leri dahil tepe O(V) |

Deterministik sıralama dahil tüm özel pipeline, V ≥ 2 için en kötü durumda O(V log V)
zaman ve toplam O(V) algoritmik depolama kullanır. Tek düğümlü ağaç sabit iş gerektirir. Duyarlılık
deneyi bu pipeline'ın bir kez tam yeniden hesaplanmasıdır; incremental update değildir.
Bağımsız descendant enumeration, zincir biçimli bir ağacın tüm alt ağaçlarında quadratic zaman
gerektirebilir; çünkü subtree büyüklükleri toplamı Θ(V²)'dir. Yalnızca küçük doğrulama veri kümelerinde kullanılır.
Görselleştirme, referans doğrulaması ve notebook assertion'ları pipeline
sınırına dahil değildir. Ampirik performans veya bellek benchmark'ı yapılmaz.

## 8. Notebook Yapısı

| Bölüm | Konu |
|---|---|
| 00 | Öğrenme Hedefleri ve İş Problemi |
| 01 | Sentetik Risk Veri Kümesi |
| 02 | Rooted Tree Modelleme ve Doğrulama |
| 03 | Post-Order Traversal |
| 04 | Bottom-Up Tree Dynamic Programming |
| 05 | Risk Toplulaştırma ve Görselleştirme |
| 06 | Risk Duyarlılık Analizi |
| 07 | Doğruluk ve Karmaşıklık Analizi |
| 08 | Mühendislik Kararı |

Notebook yolu: `labs/lab05/lab05_tree_dynamic_programming.ipynb`.
Hedef boyut: yaklaşık 15–20'si çalıştırılabilir kod hücresi olmak üzere toplam 25–35 hücre ve üç kısa
öğrenci alıştırması. Son notebook 34 hücre (17 Markdown, 17 kod), üç öğrenci alıştırması
(Bölüm 03, 04 ve 06'da) ve bir statik Matplotlib görselleştirmesi (dört
yaprak portföyün expected loss değeri) içerir. Bölüm 08, tam bir
"Restart & Run All" işleminin yerini almayan kısa bir son kontrolle biter. Notebook tamamlanmış bir sınıf
materyali olarak sunulur ve geliştirme aşaması ifadeleri içermez.

### Notebook'u çalıştırma

Proje ortamı kurulduktan sonra (`uv sync`) depo kökünden:

```text
uv run jupyter lab labs/lab05/lab05_tree_dynamic_programming.ipynb
```

Hücreleri yukarıdan aşağıya çalıştırın ("Restart & Run All"); sonraki hücreler önceki değişkenleri yeniden kullanır.
Headless çalıştırma için:

```text
uv run jupyter nbconvert --to notebook --execute labs/lab05/lab05_tree_dynamic_programming.ipynb --output-dir <directory outside the repository>
```

Commit edilen notebook'un çıktıları temizlenmiş olarak tutulur.

## 9. Kapsam Kısıtları

- Eğitmen eşliğinde ~30 dakikalık yönlendirmeli uygulama (yalnızca hedef süre).
- Katılımcıların tüm kodu sıfırdan yazması beklenmez.
- Küçük, statik, sentetik veri kümesi (8 düğüm) ve edge case'ler için küçük fixture'lar.
- İki veya üç kısa öğrenci alıştırması.
- Assertion tabanlı temel doğruluk doğrulaması ve kısa karmaşıklık analizi.
- Temiz kernel'den bağımsız çalıştırma; önceki LAB'lara bağımlılık yoktur.
- Yeni bağımlılık, mimari, design pattern veya sınıf hiyerarşisi yoktur.

## 10. Kapsam Dışı

- Gerçek müşteri veya banka verileri
- Production kredi riski modelleme
- Düzenleyici sermaye hesaplama
- IFRS 9 Expected Credit Loss uygulaması
- İleriye dönük makroekonomik senaryolar
- İskonto ve vade modelleme
- Portföy korelasyonu ve yoğunlaşma riski modelleme
- Value at Risk ve stress testing motorları
- Model kalibrasyonu
- Örtüşen portföyler ve ortak yaprak sahipliği
- DAG tabanlı organizasyon hiyerarşileri
- İkinci tam algoritma olarak recursive uygulama
- Rerooting Dynamic Programming
- Tree Knapsack
- Subtree optimizasyon problemleri
- Incremental state update motorları
- Gerçek zamanlı risk hesaplama
- Büyük ölçekli benchmark'lar
- Production ölçeğinde çalışma zamanı veya bellek doğrulaması
- API veya veritabanı entegrasyonu
- Yeni bağımlılıklar veya altyapı değişiklikleri

## 11. Kabul Kriterleri

Floating-point türetilmiş metrikler uygun toleranslarla karşılaştırılır. Kesin integer DP state'leri
tam eşitlikle karşılaştırılır.

| # | Kriter | Doğrulama yöntemi |
|---|---|---|
| AC-1 | Geçersiz düğüm kayıtları ve risk girdi değerleri `ValueError` üretir | Liste olmayan girdi, sözlük olmayan kayıt, eksik alan, yinelenen, boş veya yalnızca boşluk içeren kimlik ve ad, boolean veya aralık dışı değer ve yanlış düğüm-rolü risk alanları için `ValueError` assertion'ı |
| AC-2 | Birden fazla kök ve bağlantısız cycle dahil geçersiz rooted tree'ler reddedilir | Birden fazla kök, kendi kendinin üst düğümü olma, bilinmeyen üst düğüm, cycle, geçerli kökün yanında cycle ve boş girdi için `ValueError` assertion'ı |
| AC-3 | Ana ağaç 8 vertex, 7 edge, beklenen kök ve dört yaprak vertex içerir | Sayılar, `BANK` kökü ve beklenen sıralı alt düğüm eşlemesi için assertion |
| AC-4 | Post-order traversal, deterministik beklenen sırayla eşleşir ve her vertex'i tam bir kez işler | Beklenen sıra listesi ve uzunluğunun tekrar içermeden vertex sayısına eşit olması için assertion |
| AC-5 | Post-order'da her alt düğüm üst düğümünden önce gelir | Her alt düğüm konumunun üst düğüm konumundan küçük olması için assertion |
| AC-6 | Tüm yaprak DP state'leri bağımsız ground truth ile eşleşir | Ground truth'un yaprak satırlarıyla kesin integer karşılaştırması |
| AC-7 | Tüm iç DP state'leri bağımsız ground truth ile eşleşir | Ground truth'un iç düğüm satırlarıyla kesin integer karşılaştırması |
| AC-8 | Banka düzeyinde exposure 10000000 TRY, expected loss 138000 TRY olur | Kesin kök state değerleri için assertion |
| AC-9 | Banka düzeyinde ağırlıklı PD 2.90%, expected loss rate 1.38%, yaprak sayısı dört olur | Oranlar için floating-point toleransıyla, sayı için tam eşitlikle assertion |
| AC-10 | Duyarlılık deneyi, ilgisiz alt ağacı değiştirmeden beklenen ata state değişikliklerini üretir | `BR-D`, `REGION`, `CORP` ve `BANK` değerlerini duyarlılık ground truth'uyla karşılaştırma; `RETAIL` state'lerinin değişmediğine assertion |
| AC-11 | Tek düğümlü ağaçlar, sıfır exposure portföyler, dengesiz ağaçlar, ileri referanslar ve geçersiz hiyerarşi edge case'leri doğru ele alınır | Elle hesaplanmış küçük fixture'lar |
| AC-12 | Bağımsız NetworkX tabanlı referans doğrulaması tüm subtree state'lerini doğrular | Her düğüm state'ini ayrı oluşturulmuş graph'ın descendant-enumeration sonuçlarıyla karşılaştırma |
| AC-13 | Özgün veri kümeleri, ağaç eşlemeleri ve hesaplanmış girdi state'leri sonraki işlemlerle değişmez | Öncesi ve sonrası deep copy'leri karşılaştırma |
| AC-14 | Notebook, önceki LAB'lar olmadan temiz kernel'den başarıyla çalışır | `jupyter nbconvert --execute` ile temiz kernel çalıştırması |
| AC-15 | Notebook onaylı sınıf kapsamı içinde kalır | Hücre sayıları Bölüm 8 hedefleri içinde; Bölüm 10 öğeleri yok |

## 12. Geliştirme Yol Haritası

| Aşama | Açıklama | Durum |
|---|---|---|
| Aşama 01 | İş Problemi ve Kapsam | Tamamlandı |
| Aşama 02 | Sentetik Veri Kümesi ve Rooted Tree Modelleme | Tamamlandı |
| Aşama 03 | Post-Order Traversal | Tamamlandı |
| Aşama 04 | Bottom-Up Tree DP ve Risk Duyarlılığı | Tamamlandı |
| Aşama 05 | Doğruluk Testleri ve Karmaşıklık | Tamamlandı |
| Aşama 06 | Mühendislik Kararı ve Doğrulama | Tamamlandı |

Her aşama, bir sonraki başlamadan önce onay gerektirir.

## 13. Beklenen Öğrenme Kazanımları

Katılımcılar:

- Organizasyon hiyerarşisini rooted tree olarak modelleyip doğrulayabilir.
- Yalnızca V − 1 edge'in neden ağaç geçerliliğini kanıtlamadığını açıklayabilir.
- Açık stack ile iterative post-order traversal uygulayıp izleyebilir.
- Tree DP state, base case ve transition tanımlayıp her subtree state'ini tam bir kez hesaplayabilir.
- Double counting'i önleyerek exposure, expected loss ve yaprak sayısını toplulaştırabilir.
- Exposure ağırlıklı PD'nin alt düğüm PD değerlerinin ağırlıksız ortalamasından neden farklı olduğunu açıklayabilir.
- Yaprak düzeyindeki değişikliğin ata state'lerine nasıl yayıldığını tahmin edip doğrulayabilir.
- Sıralamanın ayrı maliyeti dahil her aşamanın karmaşıklığını belirtebilir.
- Sonuçları düzenleyici risk metrikleri olarak değil, sentetik eğitim değerleri olarak değerlendirebilir.

