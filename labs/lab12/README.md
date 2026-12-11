# LAB 12 — Kurumsal Bitirme Projesi: Ödeme Yönlendirme

## 1. Genel Bakış

| Öğe | Değer |
|---|---|
| Lab | 12 |
| Başlık | Kurumsal Bitirme Projesi: Ödeme Yönlendirme |
| Oturum | Gün 03 — Oturum 12 |
| Konu | Kural Tabanlı Uygunluk, Algoritma Seçimi, Kısıtlı Optimizasyon ve Açıklanabilir Yönlendirme Kararları |
| Dil | Python 3.12 |
| Biçim | Jupyter Notebook, eğitmen eşliğinde |
| Notebook | `labs/lab12/lab12_enterprise_capstone_payment_routing.ipynb` |
| Hedef Uygulama Süresi | ~30 dakika, planlama üst sınırı 40 dakika; gerçek bir sınıfta henüz doğrulanmamış planlama hedefi |
| Veri | Tamamen sentetik |

Bu, üç günlük eğitimin bitirme projesidir. Bir banka **ödeme istekleri** alır; sistem her istek için ödemenin küçük bir sentetik ödeme ağında yönlendirilip yönlendirilemeyeceğine ve nasıl yönlendirileceğine karar vermelidir. Katılımcılar önceki lab'larda tek tek öğretilen beş fikri birleştirir:

1. **İş kuralı filtrelemesi.** Ödeme kanalı etkin olmalı; işlem başına maksimum tutarı istenen tutarı karşılamalıdır. Kurallar, herhangi bir yönlendirme algoritmasından **önce** çalışır.
2. **Baseline yönlendirme.** Binary-heap Dijkstra varyantı, lexicographic amaç *(toplam maliyet, toplam hop, toplam risk)* altında global olarak en iyi rotayı bulur.
3. **Algoritma seçimi.** Baseline, isteğin hop ve risk bütçelerini zaten karşılıyorsa doğrudan kabul edilir. Motor yalnızca aksi durumda daha pahalı kısıtlı aramayı çalıştırır.
4. **Kısıtlı optimizasyon.** Exact-hop, exact-risk dynamic program, her iki bütçe içinde en ucuz rotayı bulur.
5. **Karar açıklaması ve bağımsız doğrulama.** Her istek, deterministic açıklamayla dört durumdan birinde sonuçlanır; bağımsız exhaustive referans sonuçları doğrular.

Lab, LAB 01–LAB 11'den **bağımsızdır**: notebook önceki notebook'lardan hiçbir şey içe aktarmaz. **Production ödeme yönlendirme motoru değil**, eğitsel bir yönlendirme ve karar alıştırmasıdır.

### LAB 12'nin önceki lab'lardan farkı

| Boyut | LAB 06 | LAB 08 | LAB 11 | **LAB 12** |
|---|---|---|---|---|
| Temel soru | Her vertex için en ucuz rota | Hop ve risk bütçesi içinde en ucuz rota | Uygulamalar ölçüldüğünde nasıl davranır? | Bir ödeme isteği için hangi yönlendirme kararı verilmelidir ve neden? |
| Girdi | Bir graph ve bir kaynak | Bir graph, bir bütçe çifti | Üretilmiş altı graph | Bir ağ ve **altı farklı ödeme isteği** |
| İş kuralları | Yok | Yok | Yok | Her istek için değerlendirilen kanal kullanılabilirliği ve edge başına maksimum tutar |
| Algoritmalar | Dijkstra, Bellman-Ford | Yalnızca exact-state DP | BFS, Dijkstra, Bellman-Ford (benchmark uygulanmış) | **Belgelenmiş politikayla seçilen lexicographic Dijkstra ve exact-state DP** |
| Amaç | Scalar maliyet | DP içinde önce maliyet, sonra hop, sonra risk | Mesafeler (zaman ölçümünden önce doğruluk) | Her iki algoritma için önce maliyet, sonra hop, sonra risk |
| Çıktı | Mesafeler ve bir rota | Bir bütçe çifti için rota | Runtime ve bellek örnekleri | Durum, rota metrikleri, constraint premium ve açıklama içeren **karar kaydı** |
| Ret | Erişilemeyen hedef | Uygulanabilir olmayan bütçe çifti | Uygulanamaz | Farklı anlamları olan iki ayrı ret durumu |
| Doğrulama | NetworkX referansı | Bounded walk enumeration | NetworkX referansı | Ham veriden türetilen bounded walk enumeration ve simple-path enumeration |
| Ölçüm | Yok | Yok | Runtime ve bellek | **Yok.** Lab süreleri değil, algorithm-dispatch sayılarını raporlar |

**LAB 12, başka veri kümesi üzerinde LAB 08 değildir.** LAB 08, "hangi bütçe çifti?" sorusu sorulduktan sonra başlar ve her zaman dynamic program'ı çalıştırır. LAB 12, gerçek bir karar akışında algoritmanın çevresinde bulunanları ekler: doğrulanmış istekler, her istek için graph'ı değiştiren iş kuralları, pahalı aramanın gerekli olup olmadığına karar veren ucuz baseline, karıştırılmaması gereken iki ret nedeni ve inceleyenin okuyabileceği açıklama. LAB 07, LAB 08'in risk ile genişlettiği exact-hop state'i tanıtmıştır. LAB 11'in ölçüm metodolojisi **tekrarlanmaz**. Disiplini yeniden kullanılır: bağımsız referansla uyum sağlanmadan hiçbir sonuca güvenilmez.

## 2. İş Problemi

Bir banka, bankalar arası ödemeleri muhabir bankalar, takas bankaları ve mutabakat sağlayıcıları üzerinden yönlendirir. Ağdaki her directed edge; sentetik tamsayı yönlendirme maliyeti, sentetik tamsayı risk puanı, **maksimum işlem tutarı** ve kullanılabilirlik bayrağı olan bir **ödeme kanalıdır**.

Banka her ödeme isteği için şu koşulların tümünü sağlayan **minimum maliyetli rota** seçmelidir:

- **Ödeme kanalı kullanılabilirliği.** Rotanın her edge'i etkindir.
- **Maksimum işlem tutarı.** İstenen tutar, rotadaki hiçbir edge'in maksimum tutarını aşmaz.
- **Maksimum hop sayısı.** Rota en fazla `max_hops` edge kullanır.
- **Maksimum kümülatif risk.** Rota boyunca risk puanlarının toplamı en fazla `max_risk` olur.

İlk iki koşul, tek edge'lere ilişkin **iş kurallarıdır**. Bu istek için hangi edge'lerin mevcut olduğuna karar verirler. Son ikisi **rota bütçeleridir**. Rotanın tamamını sınırlarlar. Dördü de hard constraint'tir.

Sistem, isteğin neden olduğu gibi kabul edildiğini, bütçeleri altında optimize edildiğini veya reddedildiğini de **açıklamalıdır**. Ret, ancak nedeni açık olduğunda yararlıdır.

Lab şu soruları yanıtlar:

- Bu ödemeyi hangi kanallar taşıyabilir ve diğerleri neden dışlandı?
- Bütçeler dikkate alınmadığında en ucuz rota nedir; bütçeleri zaten karşılıyor mu?
- Motor ne zaman kısıtlı arama çalıştırmalı, ne zaman atlayabilir?
- Bütçeleri karşılamanın yönlendirme maliyeti cinsinden bedeli (**constraint premium**) nedir?
- "Uygun rota yok" ile "uygulanabilir rota yok" arasındaki fark nedir?
- İnceleyen kişi motorun yanıtının doğru olduğunu nasıl bilir?

### Maliyet, risk ve tutar modeli

Tüm maliyetler, riskler ve tutarlar **sentetiktir**. Maliyetler kesinlikle pozitif tamsayılardır. Riskler negatif olmayan tamsayılardır. **Risk, toplanabilir ve negatif olmayan bir öğretim metriğidir.** Dolandırıcılık olasılığı, finansal risk modeli veya düzenleyici karar **değildir**. Maksimum tutar, tek kanalın işlem başına sınırıdır; hesap bakiyesi veya likidite pozisyonu **değildir**.

### Dört olası sonuç

| Durum | Anlam |
|---|---|
| `BASELINE_ACCEPTED` | Global optimal uygun rota, her iki bütçeyi zaten karşılar |
| `CONSTRAINED_ROUTE_FOUND` | Optimal uygun rota bir bütçeyi ihlal eder; daha pahalı bir rota ikisini de karşılar |
| `NO_ELIGIBLE_ROUTE` | İş kurallarından sonra hedefe hiçbir şekilde ulaşılamaz |
| `NO_FEASIBLE_ROUTE` | Hedef erişilebilirdir; ancak hiçbir rota iki bütçeyi de karşılamaz |

### Varsayımlar

- Ağ, edge öznitelikleri ve her istek tek yönlendirme kararı sırasında sabittir.
- Edge maliyetleri ve riskleri toplanabilirdir; tutardan bağımsızdır.
- Her istek kendi başına karara bağlanır. Kabul edilen ödeme kapasite tüketmez.
- Hiçbir ödeme yürütülmez.

Bu, production ödeme sistemi değil, **eğitsel yönlendirme ve karar alıştırmasıdır**.

## 3. Öğrenme Hedefleri

Bu lab sonrasında katılımcılar:

- Ödeme isteğini katı biçimde doğrulayabilir; geçersiz isteklerin yönlendirmeden önce neden `ValueError` ürettiğini açıklayabilir.
- İsteğe özgü uygun graph oluşturmak için iş kuralları uygulayabilir, her vertex'i koruyabilir ve dışlanan her edge için deterministic neden kaydedebilir.
- Tutar kuralının, maksimumu istenen tutara eşit edge'i neden koruduğunu açıklayabilir.
- **Lexicographic etiketler** `(cost, hops, risk)` üzerinde binary heap ile Dijkstra uygulayabilir; kesinlikle pozitif maliyetlerin label-setting argümanını neden geçerli yaptığını açıklayabilir.
- Baseline'ın hop ve risk bütçelerini neden uygulamadığını, ikisini karşıladığında kabul etmenin neden matematiksel olarak geçerli olduğunu açıklayabilir.
- Scalar-cost Dijkstra'nın hop ve risk kısıtlı optimum için neden tek başına yetersiz olduğunu; state'in kullanılan hop'ları ve tüketilen riski neden içermesi gerektiğini açıklayabilir.
- Exact-hop, exact-risk dynamic programming tablosu `dp[k][r][v]`'yi doldurabilir, predecessor state'leri tutabilir ve hedef state'i önce maliyet, sonra hop, sonra risk ile seçebilir.
- Dört durumlu karar politikasını uygulayabilir; `NO_ELIGIBLE_ROUTE` ile `NO_FEASIBLE_ROUTE` farkını açıklayabilir.
- İş kurallarının dışladığı rotayla karşılaştırmadan constraint premium hesaplayıp yorumlayabilir.
- Her kararı ham veriden oluşturulmuş bağımsız exhaustive referansa karşı doğrulayabilir.
- Her aşamanın zaman ve saklama karmaşıklığını belirtebilir; dynamic program'ın risk bütçesinde neden pseudo-polynomial olduğunu açıklayabilir.
- Mühendislik kanıtı olarak ölçülmemiş hız iddiaları yerine algorithm-dispatch sayılarını kullanabilir.

## 4. Ön Koşullar

- Python temelleri: fonksiyonlar, listeler, sözlükler, tuple'lar, kümeler ve sıralama.
- LAB 06 ve LAB 11'den `heapq` ve stale-entry atlama ile Dijkstra algoritması.
- LAB 07'den exact-hop dynamic programming ve LAB 08'den hop-risk state'i `(k, r, v)`.
- LAB 11'den ölçüm veya yorumlamadan önce bağımsız doğrulama.
- Ortam: `pyproject.toml` içinde zaten tanımlanmış Python 3.12, JupyterLab ve Matplotlib.
- Standart kütüphane modülleri: `copy`, `heapq`, `itertools` ve `math`.
- Bağımlılık değişikliği gerekmez.

NetworkX **gerekmez**. Bağımsız referans, doğrudan ham edge kayıtları üzerinde yazılmış exhaustive enumeration'dır. Notebook önceki hiçbir notebook'u içe aktarmaz.

## 5. Sentetik Veri Kümesi Sözleşmesi

### Vertices

Canonical (sıralı) sırada benzersiz tanımlayıcılı altı vertex:

`A`, `B`, `C`, `D`, `E`, `F`

Tüm vertex'ler sentetik kurumlardır. Adları ve gerçek dünya anlamları yoktur.

### Directed edge kayıtları

Tam olarak on iki directed edge. Her kayıt bir ödeme kanalıdır.

| Kaynak | Hedef | Maliyet | Risk | Maksimum Tutar | Etkin |
|---|---|---:|---:|---:|---|
| A | B | 2 | 3 | 10000 | True |
| B | C | 2 | 3 | 10000 | True |
| C | F | 2 | 3 | 10000 | True |
| A | D | 4 | 1 | 5000 | True |
| D | F | 5 | 1 | 5000 | True |
| A | E | 3 | 1 | 20000 | True |
| E | F | 9 | 1 | 20000 | True |
| B | F | 7 | 1 | 10000 | True |
| A | F | 1 | 0 | 50000 | False |
| C | D | 2 | 1 | 10000 | True |
| E | D | 2 | 1 | 20000 | True |
| D | B | 2 | 1 | 10000 | True |

Ham veri gösterimleri:

- `vertices: list[str]`.
- Zorunlu `source`, `target`, `cost`, `risk`, `max_amount` ve `enabled` alanlarıyla `edges: list[dict]`.

Bilinmeyen ek alanlar yok sayılabilir. Orijinal veri kümeleri her işlemde değişmeden kalmalıdır. Edge alanı `target`, kanalın hedef ucudur. Ödemenin son vertex'i olan istek alanı `destination` ile aynı kavram değildir.

### Beklenen ağ yapısı

| Özellik | Değer |
|---|---|
| Vertices | 6 |
| Directed edges | 12 |
| Etkin edges | 11 |
| Devre dışı edges | 1 (`A → F`, ağdaki en ucuz kanal) |
| Toplam edge maliyeti | 41 |
| Toplam edge riski | 17 |
| Incoming edge'i olmayan vertex | `A` |
| Outgoing edge'i olmayan vertex | `F` |
| `F`'ye giren edges | 5 |

Ağ bir directed cycle içerir: `B → C → D → B` (maliyet 6, risk 5). Cycle'lara izin verilir. Her maliyet kesinlikle pozitif olduğundan cycle bir rotayı asla iyileştiremez.

### Ödeme isteği kayıtları

İstek, aşağıdaki **zorunlu** alanları içeren bir sözlüktür. Bilinmeyen ek alanlar yok sayılabilir.

| Alan | Tür | Anlam |
|---|---|---|
| `request_id` | `str` | Benzersiz, boş olmayan tanımlayıcı |
| `source` | `str` | Başlangıç vertex'i |
| `destination` | `str` | `source`'tan farklı son vertex |
| `amount` | `int` | İstenen tutar, kesinlikle pozitif |
| `max_hops` | `int` | Maksimum edge sayısı, 1–5 arası |
| `max_risk` | `int` | Maksimum kümülatif risk, 0–12 arası |

Baseline kaynağı `A`, baseline hedefi `F`'dir. Altı istek:

| İstek | Kaynak | Hedef | Tutar | Maksimum Hop | Maksimum Risk |
|---|---|---|---:|---:|---:|
| PAY-001 | A | F | 1000 | 3 | 9 |
| PAY-002 | A | F | 1000 | 2 | 4 |
| PAY-003 | A | F | 8000 | 2 | 2 |
| PAY-004 | A | F | 15000 | 2 | 2 |
| PAY-005 | A | F | 1000 | 1 | 10 |
| PAY-006 | A | F | 25000 | 3 | 10 |

### Girdi doğrulama sözleşmesi

Geçersiz girdiler `ValueError` üretir; orijinal veri kümeleri değişmeden kalır.

| Girdi | Kural |
|---|---|
| Vertex listesi | Boş olmayan string'lerden oluşan, boş olmayan liste; benzersiz ve büyük/küçük harfe duyarlı |
| Edge kayıtları | Zorunlu altı alanın tümünü içeren sözlükler listesi |
| Edge uçları | Mevcut vertex'lere başvuran boş olmayan string'ler |
| Yinelenen directed edges | Reddedilir (tekrarlanan `(source, target)` çifti) |
| Self-loops | Reddedilir |
| Zıt yönlü edges | İzin verilir |
| `cost` | `type(value) is int` ve `value > 0` |
| `risk` | `type(value) is int` ve `value >= 0` |
| `max_amount` | `type(value) is int` ve `value > 0` |
| `enabled` | `type(value) is bool` |
| `request_id` | Boş olmayan string; istek grubunda benzersiz |
| `source`, `destination` | Mevcut vertex'leri tanımlayan, **birbirinden farklı** string'ler |
| `amount` | `type(value) is int` ve `value > 0` |
| `max_hops` | `type(value) is int` ve `1 <= value <= 5` |
| `max_risk` | `type(value) is int` ve `0 <= value <= 12` |

Her sayısal alan için `bool`, `float`, string ve `None` değerleri reddedilir.

**Bilinçli sınıf kaynak sınırları.** `max_hops` için 1–5 ve `max_risk` için 0–12 aralıkları, dense dynamic program'ın okunabilecek kadar küçük kalması içindir: istek başına en fazla `(5 + 1)(12 + 1) × 6 = 468` state. Bunlar **bankacılık politikası değildir**. Ağ altı vertex içerir; dolayısıyla simple route en fazla beş edge'e sahiptir. `A`'dan `F`'ye herhangi bir simple route'un en büyük riski (1000 tutarı için) 9'dur.

### Bağımsız ground truth (depo dışında kontrol edildi)

Bu sözleşme yazılmadan önce çalışma alanında üç ayrı hesaplama çalıştırılıp karşılaştırıldı:

1. Edge uygunluğunu doğrudan ham kayıtlardan türeten **bounded exhaustive walk enumeration**.
2. Kısıtsız baseline için **exhaustive simple-path enumeration**.
3. Planlanan lexicographic Dijkstra ve dense dynamic program'ın geçici uygulaması.

Üçü de altı isteğin tümünde aynı sonucu verir. Ayrıca dynamic program ve walk enumeration; on iki tutar (1000, 5000, 5001, 8000, 10000, 10001, 15000, 20000, 20001, 25000, 50000 ve 50001), 1–5 arasındaki her `max_hops` ve 0–12 arasındaki her `max_risk` için 780 birleşimin tamamında aynı sonucu verir.

Bunlar **tek seferlik harici çalışma hesaplamalarıydı** ve deponun parçası **değildir**. Notebook 780 birleşimli deneyi **yeniden çalıştırmaz**. Yalnızca kendi daha küçük durum kümesini yeniden doğrular: altı baseline istek, dokuz odaklı yönlendirme fixture'ı, beş ek sınır isteği ve veri kümesi sözleşmesinin tutar sınırları. Bölüm 11'deki kanıt sınıflarına bakın.

**1000 tutarı için `A`'dan `F`'ye uygun simple route'lar.** Her etkin edge uygundur ve on simple route vardır. `(cost, hops, risk)` amacına göre sıralanırlar.

| Rota | Maliyet | Hop | Risk |
|---|---:|---:|---:|
| `A → B → C → F` | 6 | 3 | 9 |
| `A → D → F` | 9 | 2 | 2 |
| `A → B → F` | 9 | 2 | 4 |
| `A → E → D → F` | 10 | 3 | 3 |
| `A → D → B → C → F` | 10 | 4 | 8 |
| `A → B → C → D → F` | 11 | 4 | 8 |
| `A → E → D → B → C → F` | 11 | 5 | 9 |
| `A → E → F` | 12 | 2 | 2 |
| `A → D → B → F` | 13 | 3 | 3 |
| `A → E → D → B → F` | 14 | 4 | 4 |

- Devre dışı `A → F` edge'i (maliyet 1, risk 0) açık ara en ucuz rota olurdu. Asla sonuçta yer almamalıdır.
- 9, 10 ve 11 maliyetlerinin her biri **iki** rotaya sahiptir. Maliyeti 9 olan iki rotanın hop sayıları eşit, riskleri farklıdır. Maliyeti 10 ve 11 olan rotaların hop sayıları farklıdır.
- Bu veri kümesinde hiçbir iki uygun simple route, aynı tam amaç değerini `(cost, hops, risk)` paylaşmaz. Dolayısıyla eşit derecede optimal birden fazla rota fixture'ı, küçük sentetik graph gerektirir.

**Altı istek için uygun edge'ler.**

| İstek | Tutar | Uygun edges | Dışlanan edges ve nedenleri |
|---|---:|---:|---|
| PAY-001, PAY-002, PAY-005 | 1000 | 11 | `A → F` (`DISABLED`) |
| PAY-003 | 8000 | 9 | `A → D` ve `D → F` (`AMOUNT_EXCEEDS_MAX`), `A → F` (`DISABLED`) |
| PAY-004 | 15000 | 3 | Sekiz edge (`AMOUNT_EXCEEDS_MAX`) ve `A → F` (`DISABLED`). Uygun edge'ler `A → E`, `E → D` ve `E → F`'dir |
| PAY-006 | 25000 | 0 | On bir edge (`AMOUNT_EXCEEDS_MAX`) ve `A → F` (`DISABLED`) |

## 6. Graph Modelleme Sözleşmesi

Kesinlikle pozitif tamsayı maliyetler, negatif olmayan tamsayı riskler, pozitif tamsayı maksimum tutarlar ve Boolean kullanılabilirlik bayrakları içeren simple directed graph: self-loop ve yinelenen directed edge yoktur.

Uygulama aşağıdaki gösterimleri kullanır. Bunlar daha önce planlanan tuple düzenlerinin yerini alır.

| Gösterim | Tür | Amaç |
|---|---|---|
| Vertex listesi | `list[str]` | Bir istek için tüm edge'lerini kaybedenler dahil her vertex, sıralı biçimde |
| Ham edge kayıtları | `list[dict]` | Altı edge alanı. Asla değiştirilmez. Uygunluk filtresi **kopyalar** döndürür |
| Komşu kaydı | `tuple[str, int, int, int, bool]` | **Beş** immutable alan: `(target, cost, risk, max_amount, enabled)` |
| Adjacency | `dict[str, tuple[Neighbor, ...]]` | Her vertex anahtardır; her tuple, outgoing komşuları canonical sırada (target'a göre) tutar |
| Uygun edge kayıtları | `list[dict]` | İstek başına: uygun edge kayıtlarının canonical sıradaki kopyaları. Dynamic program tarafından ve aynı oluşturucu üzerinden Dijkstra'nın kullandığı uygun adjacency'yi türetmek için kullanılır |
| Dışlanan edge kanıtı | `list[tuple[str, str, int, int, int, bool, tuple[str, ...]]]` | İstek başına: altı edge alanı ve neden kodları tuple'ı, canonical sırada |
| Rota | `tuple[str, ...]` | Rota bir **vertex tuple'ıdır**; asla edge listesi değildir |

Gereksinimler:

- Vertex'ler lexicographic sırada; canonical edge'ler önce kaynağa, sonra hedefe göre sıralanır.
- Uygun graph, izole vertex'ler ve sink'ler dahil **her** orijinal vertex'i korur. `PAY-006` için altı vertex'in tümü kalır; hiçbir edge kalmaz.
- Uygun edge list ve uygun adjacency **aynı** uygun edge kümesini tanımlar.
- Directed edge semantiği korunur.
- Orijinal vertex listesi, edge kayıtları ve istek kayıtları asla değiştirilmez.
- **Doğrulama ve oluşturma ayrı fonksiyonlardır.** `validate_payment_network` ham kayıtları kontrol eder; `build_adjacency` geçerli girdi varsayar ve kontrol etmez. Aynı oluşturucu, her isteğin uygun edge kayıtları için yeniden kullanılır; ikinci oluşturma fonksiyonu yoktur. Önceki lab'ların tam yapısal doğrulama altyapısı yeniden oluşturulmaz.
- İstek başına uygun yapılar türetilmiş veridir. Saklanan sonuç koleksiyonlarının ötesinde tutulmazlar.

## 7. Algoritma Seçimi

### Neden iki algoritma?

Scalar shortest path ucuz, kısıtlı arama pahalıdır. Karar motoru önce ucuz algoritmayı çalıştırır; pahalı olanı yalnızca ucuz yanıt yeterli olmadığında çalıştırır.

| Algoritma | Rol | Ne zaman çalışır? |
|---|---|---|
| Lexicographic Dijkstra | Baseline: amaç altında global olarak en iyi uygun rota | Her geçerli istek için |
| Exact-hop, exact-risk dynamic program | `max_hops` ve `max_risk` içinde kısıtlı arama | Yalnızca baseline rota mevcutsa ve bir bütçeyi ihlal ediyorsa |

Başka kısıtlı yönlendirme algoritması bu lab'a dahil değildir.

### Optimizasyon amacı

Rotalar şu vektörün **lexicographic minimization** işlemiyle karşılaştırılır:

1. Toplam maliyet.
2. Toplam hop.
3. Toplam kümülatif risk.

Seçilen her rota ayrıca `hops <= max_hops` ve `risk <= max_risk` koşullarını sağlamalıdır. Risk, maliyetin ağırlıklı bir bileşeni **değildir**. Notebook maliyet ile risk arasında ödünleşim yapmaz ve birleşik puan hesaplamaz.

Birden fazla rota aynı tam amaç değerine sahipse, deterministic işleme sırası ve **strict improvement**, hangisinin döndürüleceğini belirler. Notebook döndürülen rotanın lexicographic olarak en küçük vertex dizisi olduğunu **iddia etmez**. Doğruluk; amaç değeri optimal amaç değerine eşit olan, geçerli ve yeniden oluşturulabilir rota demektir. Birden fazla eşit derecede optimal rota olduğunda **aynı yollar gerekmez**.

### İş kuralı filtreleme sözleşmesi

Her geçerli istek için, iki algoritmadan biri çalışmadan önce uygun directed graph oluşturun.

Bir edge ancak ve ancak şu koşullarda **uygundur**:

- `enabled`, `True` ise ve
- `request amount <= edge max_amount` ise.

Maksimum tutarı istenen tutara eşit edge **uygun kalır**.

| Neden kodu | Anlam |
|---|---|
| `DISABLED` | `enabled`, `False` |
| `AMOUNT_EXCEEDS_MAX` | İstenen tutar edge'in `max_amount` değerinden büyük |

**Neden raporlama politikası.** Dışlanan edge, geçerli **her** nedeni sabit sırada raporlar: önce `DISABLED`, sonra `AMOUNT_EXCEEDS_MAX`. İki koşulu da ihlal eden edge iki neden taşır. Dışlanan edge'ler canonical edge sırasında listelenir. Dışlanan edge'in nedeni diğer edge'lere veya algoritmaya asla bağlı değildir.

Bu aşamanın diğer kuralları:

- İzole vertex'ler dahil tüm orijinal vertex'ler korunur.
- Orijinal veri değiştirilmez.
- İki algoritma ve bağımsız oracle **aynı uygunluk politikasını** uygular. Oracle uygunluğu **ham edge kayıtlarından** türetir. Notebook'un filtrelenmiş gösterimlerine güvenmez.
- Devre dışı edge, ne kadar ucuz olursa olsun asla kullanılmaz; maliyeti referans maliyet olarak kullanılmaz.

### Baseline yönlendirme: lexicographic Dijkstra

Seçilen: uygun graph üzerinde `heapq` binary heap kullanan Dijkstra.

- **Etiket**, `(total_cost, total_hops, total_risk)` üçlüsüdür. Etiketler lexicographic olarak karşılaştırılır.
- Heap kayıtları `(total_cost, total_hops, total_risk, vertex)` biçimindedir; eşit etiketler vertex tanımlayıcısına göre sıralanır.
- Edge eklemek `(cost, 1, risk)` vektörünü ekler. Uygun adjacency canonical sırada işlenir.
- Etiket, saklanan etiketin yerini yalnızca **kesin lexicographic iyileşmede** alır. Predecessor vertex aynı anda saklanır.
- Yinelenen heap kayıtlarına izin verilir. Çıkarıldığında vertex'inin mevcut etiketinden farklı olan kayıt **stale** durumdadır ve atlanır.
- Arama, erişilebilir her vertex için etiket hesaplar; rota predecessor'lardan yeniden oluşturulur.
- Baseline, optimizasyon sırasında `max_hops` veya `max_risk` kısıtlarını **uygulamaz**. Kısıtlar sonradan değerlendirilir.
- Hedefin etiketi yoksa karar `NO_ELIGIBLE_ROUTE` olur; kısıtlı dynamic program **çalıştırılmaz**.

**Label-setting neden geçerlidir?** Etiketler bileşen bazında toplanır; lexicographic sıra toplamayla uyumludur: bir etiket diğerinden küçükse, aynı vektör eklendikten sonra da küçük kalır. Maliyetler kesinlikle pozitif olduğundan her `(cost, 1, risk)` edge vektörünün ilk bileşeni kesinlikle pozitiftir. Rotayı uzatmak etiketini her zaman kesinlikle büyütür; dolayısıyla heap'teki en küçük geçici etiket daha sonra iyileştirilemez ve kesindir. Negatif olmayan hop ve risk bileşenleri de rota boyunca hiçbir bileşenin azalmadığı anlamına gelir.

**Optimal baseline rota neden simple'dır?** Vertex tekrarlayan rota bir cycle içerir. Her maliyet kesinlikle pozitif olduğundan cycle'ı kaldırmak toplam maliyeti kesinlikle düşürür; hop veya riski artırmaz. Dolayısıyla lexicographic optimum asla cycle içermez; **simple path'lerin** exhaustive enumeration'ı baseline için geçerli bağımsız referanstır.

### Algoritma seçim politikası ve baseline kısayolu

Kısayol, ortak amaç sıralaması altında geçerlidir. `F`, iki bütçeyi karşılayan uygun rotalar kümesi; `S`, tüm uygun rotalar kümesi olsun; dolayısıyla `F ⊆ S`. Baseline rota `b`, amaç altında `S`'nin minimumudur. `b` aynı zamanda `F`'ye aitse, `F`, `S`'nin alt kümesi olduğundan `b` aynı zamanda `F`'nin minimumudur. Kısıtlı arama daha iyisini bulamaz; bu nedenle **atlanır**.

`b` bir bütçeyi ihlal ediyorsa `b ∉ F` olur ve kısıtlı arama çalışmalıdır. `F`'nin her rotası `b`'den kesinlikle büyük amaç değerine sahiptir; çünkü aynı amaç değerine sahip rota aynı hop ve riske sahip olur, aynı bütçeyi ihlal ederdi. `F` boş da olabilir.

### Kısıtlı yönlendirme: exact-hop, exact-risk dynamic programming

Lab, LAB 08'in kavramsal state modelini yeniden kullanır.

`dp[k][r][v]`, istek kaynağı `s`'den vertex `v`'ye **tam olarak** `k` edge kullanıp **tam olarak** `r` risk birimi tüketerek ulaşmanın minimum kümülatif maliyetidir.

- Base case: `dp[0][0][s] = 0`; diğer tüm state'ler `math.inf`.
- `k = 1, ..., max_hops` ve `r = 0, ..., max_risk` için transition:

  ```text
  dp[k][r][v] = min over eligible edges (u, v) with risk(u, v) <= r
                and a finite dp[k - 1][r - risk(u, v)][u]
                of dp[k - 1][r - risk(u, v)][u] + cost(u, v)
  ```

Gereksinimler:

- **Her** vertex için `0`–`max_hops` hop katmanlarını ve `0`–`max_risk` risk satırlarını ayırın: `K = max_hops` ve `R = max_risk` ile `(K + 1)(R + 1)V` dense state.
- Transition'ları yalnızca `k − 1` katmanından okuyun. Aynı katman içinde asla relaxation yapmayın.
- Önceki katmanın maliyetini ileri **taşımayın** ve farklı risk state'lerini **birleştirmeyin**.
- Her state satırına kendi bağımsız sözlüğünü verin.
- Kesin tamsayı aritmetiği kullanın. Yalnızca erişilemeyen state'ler `math.inf` tutar.
- **Strict improvement** kullanın; katmanları, risk değerlerini ve canonical uygun edge list'i artan sırada işleyin. Böylece eşit maliyetlerde en iyi değere ilk ulaşan predecessor korunur.
- Yalnızca isteğin uygun edge list'ini kullanın. Devre dışı veya tutara uygun olmayan edge bir state'e asla relaxation uygulamaz.
- Predecessor'ları tutun: `(k, r, v)` state'ine başarılı transition için `(previous vertex, previous risk)` saklayın. Predecessor state'i `(k − 1, previous risk, previous vertex)` olur.

**Son seçim.** Kaynak hedeften farklı olduğundan rota en az bir edge içerir. `1 <= k <= K` ve `0 <= r <= R` koşullarını sağlayan, sonlu maliyetli tüm `(k, r, destination)` state'leri arasından şunu seçin:

1. En düşük toplam maliyet.
2. Eşit maliyetlerde en az hop.
3. Eşit maliyet ve hop sayısında en düşük risk.

Yeniden oluşturma, seçilen state'ten predecessor'ları izler; her adımda hop katmanını tam bir azaltarak katman 0'a ulaşır ve toplanan rotayı bir kez ters çevirir. İzin verilen her hedef state'i `math.inf` ise uygulanabilir rota yoktur. Exact-state walk'lar vertex tekrarlayabilir; ancak kesinlikle pozitif maliyetlerde seçilen optimal rota tekrarlamaz.

**Scalar-cost Dijkstra tek başına neden yetersizdir?** Yalnızca vertex'e dayalı etiket, vertex başına bir değer tutar. Kısmi rotanın hâlâ uzatılıp uzatılamayacağı yalnızca maliyetine değil, kullandığı hop'lara ve tükettiği riske bağlıdır. Daha ucuz kısmi rota devam edemezken daha pahalı olan edebilir. 1000, 5000, 8000 ve 15000 tutarlarıyla, `A`'dan `F`'ye desteklenen tüm bütçe çiftleri üzerinde yapılan geçici aramada bu ağ hiçbir *ara* etiketi kaybetmez; bu nedenle etkiyi küçük bir fixture gösterir:

| Edge | Maliyet | Risk |
|---|---:|---:|
| `A → M` | 1 | 3 |
| `A → X` | 1 | 0 |
| `X → M` | 1 | 1 |
| `M → F` | 1 | 3 |

`max_hops = 3` ve `max_risk = 4` ile `A → F` için scalar Dijkstra, `M`'nin (`A → M` üzerinden ulaşılan) maliyet-1 etiketini tutar ve maliyet 2, risk 6 ile `A → M → F` döndürür; bu risk bütçesini ihlal eder. Tek uygulanabilir rota maliyet 3, 3 hop ve risk 4 ile `A → X → M → F`'dir; `M`'nin scalar etiketinin **attığı** `A → X → M` kısmi rotasından geçer. Dynamic program her iki state'i korur. Bu, her kısıtlı algoritmanın başarısız olduğu anlamına gelmez. Yalnızca vertex'e dayalı state yetersizdir; genişletilmiş state problemi çözer.

### Yönlendirme karar motoru

Dört durum:

| Durum | Koşul |
|---|---|
| `BASELINE_ACCEPTED` | Baseline rota vardır; `hops <= max_hops` ve `risk <= max_risk` koşullarını sağlar |
| `CONSTRAINED_ROUTE_FOUND` | Baseline bir bütçeyi ihlal eder; dynamic program rota döndürür |
| `NO_ELIGIBLE_ROUTE` | Baseline uygun rota bulamaz |
| `NO_FEASIBLE_ROUTE` | Baseline vardır ve bir bütçeyi ihlal eder; dynamic program rota döndürmez |

Sırasıyla karar politikası:

1. İsteği doğrulayın. Geçersiz istek **yönlendirmeden önce** `ValueError` üretir.
2. İş kuralı filtrelemesini uygulayın.
3. Baseline rotayı hesaplayın.
4. Baseline rota yoksa `NO_ELIGIBLE_ROUTE` döndürün.
5. Baseline her iki kısıtı karşılıyorsa `BASELINE_ACCEPTED` döndürün.
6. Aksi halde kısıtlı dynamic program'ı çalıştırın.
7. Dynamic program geçerli rota döndürürse `CONSTRAINED_ROUTE_FOUND` döndürün.
8. Aksi halde `NO_FEASIBLE_ROUTE` döndürün.

**Karar sonucu sözleşmesi.** Karar, her durum için aynı anahtarları içeren bir sözlüktür.

| Anahtar | İçerik |
|---|---|
| `request_id` | İstek tanımlayıcısı |
| `status` | Dört durumdan biri |
| `eligible_edges` | **Kısa harici kanıt:** canonical sırada `(source, target)` çiftleri listesi |
| `excluded_edges` | **Kısa harici kanıt:** canonical sırada neden kodları tuple'ı içeren `(source, target, reasons)` listesi |
| `baseline` | `None` veya `route` (vertex tuple'ı), `cost`, `hops` ve `risk` içeren sözlük |
| `baseline_violations` | Bu sırada `MAX_HOPS_EXCEEDED` ve/veya `MAX_RISK_EXCEEDED` içeren tuple. **Boş tuple baseline'ın var olduğu anlamına gelmez.** Hem baseline iki bütçeyi karşıladığında **hem de** baseline olmadığında boştur. Eksik baseline'ı yalnızca `baseline is None` tanımlar |
| `selected` | `None` veya `route` (vertex tuple'ı), `cost`, `hops` ve `risk` içeren sözlük |
| `dp_invoked` | Kısıtlı dynamic program çalıştıysa `True` |
| `constraint_premium` | `selected cost − baseline cost` veya `None` |
| `explanation` | Yukarıdaki alanlardan oluşturulan deterministic cümle |

- **Ayrıntılı dahili kanıt ve kısa harici kanıt.** Dahili uygunluk filtresi, tam uygun edge kayıtlarını (maliyet, risk, maksimum tutar ve bayrakla birlikte) ve dışlanan her edge için altı edge alanıyla nedenleri döndürür. Karar kaydı yalnızca kısa kimlikleri, `(source, target)` ve `(source, target, reasons)`, tutar. Ayrıntılı kayıtlar kısaltılmadan önce notebook'ta doğrulanır.
- **Constraint premium.** Seçilen maliyet eksi **uygun** baseline rotanın maliyetidir. `BASELINE_ACCEPTED` için `0`'dır. Seçili rotası olmayan iki ret durumu için `None`'dır. Devre dışı veya tutara uygun olmayan rotaya göre **asla** hesaplanmaz.
- **Açıklama.** Her durum için, yalnızca karar alanlarından doldurulan sabit şablon. Eşit kararlar eşit metin verir. Şablonlar, geçerli oldukları yerlerde durumu, rotayı ve metriklerini, ihlal edilen bütçeleri ve premium'u belirtir.
- `NO_ELIGIBLE_ROUTE` ve `NO_FEASIBLE_ROUTE` farklıdır. İlkinde **iş kuralları** tüm rotaları kaldırır. İkincisinde rotalar vardır; ancak **bütçeler** bunları dışlar. Açıklama hangisinin gerçekleştiğini söylemelidir.

### Beklenen iş sonuçları

Bu sonuçlar geçici çalışma alanında bağımsız olarak türetilmiştir (bkz. Bölüm 5).

| İstek | Durum | Seçilen Rota | Maliyet | Hop | Risk | Premium |
|---|---|---|---:|---:|---:|---:|
| PAY-001 | `BASELINE_ACCEPTED` | `A → B → C → F` | 6 | 3 | 9 | 0 |
| PAY-002 | `CONSTRAINED_ROUTE_FOUND` | `A → D → F` | 9 | 2 | 2 | 3 |
| PAY-003 | `CONSTRAINED_ROUTE_FOUND` | `A → E → F` | 12 | 2 | 2 | 6 |
| PAY-004 | `BASELINE_ACCEPTED` | `A → E → F` | 12 | 2 | 2 | 0 |
| PAY-005 | `NO_FEASIBLE_ROUTE` | None | N/A | N/A | N/A | N/A |
| PAY-006 | `NO_ELIGIBLE_ROUTE` | None | N/A | N/A | N/A | N/A |

| İstek | Uygun baseline | Baseline ihlalleri | DP çağrıldı mı? | Dense state sayısı `(K + 1)(R + 1)V` |
|---|---|---|---|---:|
| PAY-001 | `A → B → C → F`, 6, 3, 9 | Yok | Hayır | 240 oluşturulmadı |
| PAY-002 | `A → B → C → F`, 6, 3, 9 | `MAX_HOPS_EXCEEDED`, `MAX_RISK_EXCEEDED` | Evet | 90 |
| PAY-003 | `A → B → C → F`, 6, 3, 9 | `MAX_HOPS_EXCEEDED`, `MAX_RISK_EXCEEDED` | Evet | 54 |
| PAY-004 | `A → E → F`, 12, 2, 2 | Yok | Hayır | 54 oluşturulmadı |
| PAY-005 | `A → B → C → F`, 6, 3, 9 | `MAX_HOPS_EXCEEDED` | Evet | 132 |
| PAY-006 | None | Yok | Hayır | 264 oluşturulmadı |

- **DP çağrıları: 3** (PAY-002, PAY-003, PAY-005). **DP atlamaları: 3** (PAY-001, PAY-004, PAY-006).
- **Başarılı rotalar: 4. Reddedilen istekler: 2.**
- Üç çağrıda oluşturulan dense state toplamı 276'dır. **Oluşturulmayan** tablolar 558 state içerirdi. Bunlar tablo boyutlarının yapısal sayılarıdır; ölçülmüş hızlanma veya bellek **değildir**.
- PAY-002'nin maliyeti 9 olan iki rotasının riskleri farklıdır (2 ve 4). Tie-breaking sırası risk 2'yi seçer.
- PAY-003, 8000 tutarı nedeniyle `A → D` ve `D → F` kanallarını dışlar; böylece PAY-002'nin kabul ettiği maliyet-9 rota kaldırılır. Bu iş nedeni yüzünden constraint premium 3'ten 6'ya yükselir.
- PAY-001'in kısıtsız optimumu bütçelerini zaten karşılar; dolayısıyla premium 0'dır.

### Bağımsız doğruluk stratejisi

Bağımsız referansla uyum sağlanmadan hiçbir sonuca güvenilmez. Referans rakip **değildir** ve production algoritması **değildir**.

**Tek referans fonksiyonu, iki enumeration modu.** Uygulama, ham edge kayıtlarını ve isteği okuyan tek fonksiyondur: `reference_search(raw_edges, request, constrained)`. Kullanılabilir edge'leri çağrı içinde türetir; açık `(vertex, walk, cost, risk)` stack'iyle iterative depth-first enumeration çalıştırır. Walk, hedefe ilk varışında durur.

- **Baseline modu** (`constrained=False`), bütçesiz **simple path'leri** enumerate eder ve vertex tekrarını yasaklar.
- **Kısıtlı mod** (`constrained=True`), en fazla `max_hops` edge içeren **walk'ları** enumerate eder; riski `max_risk` değerini aşan walk'ı budar.

**Kısıtlı oracle: bounded exhaustive walk enumeration.**

- Referansı **ham edge kayıtlarından** oluşturun. Özel graph oluşturucuyu, uygunluk filtresini, Dijkstra'yı veya dynamic program'ı çağırmayın.
- Uygunluğu enumeration içinde türetin: `enabled is True` ve `amount <= max_amount` ise edge kullanılabilir.
- Kaynaktan en fazla `max_hops` edge'e kadar her uygun directed **walk'ı** enumerate edin; riski `max_risk` değerini aşan walk'ı budayın (riskler negatif olmadığı için geçerlidir). Hedefte biten her walk'ın maliyetini, hop sayısını ve riskini bağımsız değerlendirin.
- Minimum uygulanabilir amaç değerini `(cost, hops, risk)` seçin.
- Seçilen amaç değerini motorla karşılaştırın. Aynı yollar **gerekmez**.

**Baseline referansı: exhaustive simple-path enumeration.**

- Ham kayıtlardan türetilen uygun edge'ler üzerinde, hop veya risk sınırı olmadan kaynaktan hedefe tüm simple path'leri enumerate edin.
- Minimum amaç değerini seçin. Bu, baseline erişilebilirliği ve optimalliği için referanstır.
- Kesinlikle pozitif maliyetler, simple path'lerle sınırlamaya izin verir (bkz. Bölüm 7, baseline yönlendirme).

**Rota doğrulama.** Yeniden oluşturulan her rotayı bağımsız doğrulayın: kaynakta başlar, hedefte biter, her ardışık çift uygun edge'dir, baseline rotada tekrarlanan vertex yoktur ve bağımsız toplanan maliyet, hop ve risk raporlanan metriklere eşittir. Seçilen rota için `hops <=
max_hops` ve `risk <= max_risk` de sağlanır.

**Odaklı fixture'lar** (örtüştükleri yerde birleştirilmiştir). Notebook, `FIXTURES` koleksiyonunda (`cell-23` hücresi) **dokuz odaklı yönlendirme fixture'ı** tutar; her biri her iki modda oracle ile karşılaştırılır. Kalan satırlar, aşağıda belirtilen hücrelerde kabul edilen ağ üzerinde kontrol edilir.

| Gerekli fixture | Notebook'taki çalıştırılabilir kanıt |
|---|---|
| Geçersiz istek girdileri | `cell-07` içinde 68 doğrulama durumu (35 ağ, 33 istek), ayrıca `route_payment` içinde reddedilen `max_hops` (`cell-20`) |
| Tutarın edge kapasitesine eşit olması | `cell-23` içinde uygun edge sayıları 11 (1000), 11 (5000), 9 (5001); `cell-29` içinde 5000 ve 5001 tutarlı isteklerin oracle karşılaştırması |
| Devre dışı düşük maliyetli edge | `A → F` asla kullanılmaz (`assert_valid_route`, `cell-20`); altı istekte oracle karşılaştırmaları uyumludur |
| Her iki neden | 50001 tutarı, `A → F` için `DISABLED`, `AMOUNT_EXCEEDS_MAX` verir (`cell-23`); ayrıca bu isteğin oracle karşılaştırması (`cell-29`) |
| Boş olmayan graph'ta erişilemeyen hedef | `F`'den `A`'ya istekte 11 uygun edge ve `NO_ELIGIBLE_ROUTE` durumu vardır (`cell-23`); ayrıca oracle karşılaştırması (`cell-29`). `unreachable` fixture'ı küçük graph'ı kapsar |
| Eşit maliyet, farklı hop | `equal cost, hops` fixture'ı |
| Eşit maliyet ve hop, farklı risk | `equal cost and hops, risk` fixture'ı |
| Sıfır risk bütçesi | `zero risk, feasible` ve `zero risk, infeasible` fixture'ları; kabul edilen ağda `max_risk = 0`, oracle karşılaştırmasıyla (`cell-29`) |
| Birden fazla eşit derecede optimal rota | `tied optima` fixture'ı |
| Uygulanabilir kısıtlı rota olmaması | PAY-005 ve `reachable, infeasible` fixture'ı |
| Scalar-label başarısızlığı | `partial states` fixture'ı, bu bölümün `A`, `X`, `M`, `F` graph'ı |
| Yalnızca önceki katmandan transition | `cell-29` içinde zincir fixture'ı: `K = 1` için rota yok; `K = 2` için `(2, 2, 0)` amacıyla `A → B → F`; her biri oracle ile karşılaştırılır |
| Girdi ve saklanan state koruması | Ham verilerin ve saklanan sonuçların deep-copy snapshot'ları (`cell-07`, `cell-20`, `cell-23`, `cell-29`) |

Exhaustive referans küçük graph'larda doğruluk içindir. Kısıtlı modda işi, eklenen her hop için out-degree çarpanıyla hop sınırına bağlı büyür; baseline modunda vertex sayısına göre **faktöriyel** büyür (bkz. karmaşıklık sözleşmesi). Yapısal olarak geçerli kayıtlar varsayar. Hem motor hem referans aynı ham kayıtları okuduğundan ortak yapısal doğrulama referans tarafından bağımsız doğrulanmaz. Notebook hangi bileşenlerin paylaşıldığını belirtir.

### Karmaşıklık sözleşmesi

Gösterim: `V` vertex sayısı, `E_total` kanal kaydı sayısı, `E` isteğin uygun directed edge sayısı, `K` isteğin `max_hops` değeri, `R` ise `max_risk` değeridir. `L`, yeniden oluşturulan rotanın edge sayısı (`L ≤ K`); `Δ` maksimum out-degree'dir. Etiket üç bileşenli olduğundan sınırlar sabit maliyetli tamsayı aritmetiği ve tuple karşılaştırması varsayar.

| Bileşen | Zaman | Alan |
|---|---|---|
| Ağ doğrulama | Beklenen O(V + E_total): vertex'ler ve edge'ler üzerinde set lookup ile birer geçiş | O(V + E_total) |
| Tek istek doğrulama | O(V): vertex kontrolü listeyi tarar | O(1) |
| Toplu doğrulama | `Q` istek için O(QV), ayrıca tanımlayıcı kontrolü için beklenen O(Q) | O(Q) |
| Canonical sıralama | O(V log V + E_total log E_total) | O(V + E_total) |
| İş kuralı filtreleme | İstek başına bir kez, geçiş için O(E_total), canonical sıralama için O(E_total log E_total) | Sonuç için O(E_total) |
| Uygun adjacency oluşturma | Sıralamanın baskın olduğu O(V log V + E log E). Doğrusal **değildir** | O(V + E) |
| Lexicographic Dijkstra | Sabit maliyetli tuple karşılaştırmasıyla simple graph için O((V + E) log V). Lazy heap en fazla E + 1 kayıt tutar | O(V + E) |
| Predecessor'lar dahil kısıtlı DP | O((K + 1)(R + 1)V + K(R + 1)E) | O((K + 1)(R + 1)V) |
| Rota yeniden oluşturma | Rotanın L ≤ K edge'i olduğu için O(K) | O(K) |
| Bağımsız referans, uygunluk türetme | Çağrı başına O(E_total) | Kullanılabilir liste için O(E_total) |
| Bağımsız referans, baseline modu | O(E_total + W(E + ΔV)); `W`, **genişletilen** walk sayısıdır: kaynakta başlayan ve hedefi içermeyen simple path'ler. Genişletilen her walk tüm kullanılabilir edge'leri tarar; her aday uzatma, O(V) vertex üyelik kontrolü ve tuple kopyası maliyetlidir | Her biri en fazla `V` vertex içeren tuple olan en fazla 1 + (V − 1)(Δ − 1) stack kaydı: O(V²Δ) |
| Bağımsız referans, kısıtlı mod | O(E_total + N(E + K)); N ≤ Σ Δ^i, i = 0..K için stack'ten çıkarılan walk sayısıdır. `K` edge kullanmış walk'lar taranır ancak uzatılmaz. Risk budaması sınırı değiştirmeden walk'ları kaldırır | Her biri en fazla K + 1 vertex içeren tuple olan en fazla 1 + K(Δ − 1) stack kaydı: O(K²Δ) |

**Baseline enumeration, sabit tabanlı üstel değil, faktöriyeldir.** `V ≥ 3` vertex'li complete directed graph'ta sabit ve farklı kaynak ile hedef arasındaki simple path sayısı, `j = 0..V − 2` için `S = Σ P(V − 2, j)` olup `⌊e·(V − 2)!⌋` değerine eşittir. Dizi her `c^V` üstelinden hızlı büyür; bu nedenle O(2^V) **yazılmamalıdır**. Örnekler: `V = 6` için 65 yol, `V = 8` için 1957 yol. Bu graph'ta genişletilen walk sayısı `S`, çıkarılan walk sayısı `2S`'dir; çünkü genişletilen her walk'ın hedefe ulaşan tam bir uzatması vardır. Yalnızca yol sayısı, tam runtime sınırı **değildir**: genişletilen her walk ayrıca `E` kullanılabilir edge'i tarar, her aday uzatma için vertex üyeliğini kontrol eder ve uzatılmış walk'ı kopyalar. Stack argümanı şu invariant'tan gelir: bir walk'ı genişletmek onu kaldırır ve en fazla `Δ` çocuk ekler; dolayısıyla `d` genişletme düzeyinden sonra stack en fazla `1 + d(Δ − 1)` kayıt tutar. Notebook'un önceki "vertex sayısında üstel" baseline büyümesi ve çıkarılan her walk'ın kullanılabilir edge'leri taradığı ifadeleri kesin değildir. Sonradan eklenen notebook bölümleri (`cell-27`) kesin biçimi belirtir; kabul edilen `cell-25` hücresi değiştirilmemiştir.

Notlar:

- **DP saklama alanı.** Maliyet tablosu, `V` state'li `R + 1` satır içeren `K + 1` katman tutar; predecessor tablosu aynı şekildedir. Uygulama ikisini de saklar; gerçek alan maliyet tablosunun yaklaşık iki katıdır, ancak hâlâ `O((K + 1)(R + 1)V)`'dir.
- **`R + 1` ifadesini `R`'ye sadeleştirmeyin.** `R = 0` olduğunda bile katman başına bir risk satırı vardır; yalnızca riski 0 olan edge'ler kullanılabilir.
- **Pseudo-polynomial.** Sınırlar, `K` ve `R`'nin yalnızca `O(log K + log R)` bitlik kodlama uzunluklarında değil, sayısal değerlerinde polynomial'dır. Büyük sayısal risk bütçesinin tabloyu büyütmesinin nedeni risk boyutudur. Bölüm 5'in sınıf sınırları tabloyu küçük tutar.
- **Baseline kabulü neden yardımcı olur?** Baseline iki bütçeyi karşılıyorsa motor `(K + 1)(R + 1)V` state'i hiç oluşturmaz ve `K(R + 1)E` transition işini önler. Lab bunu gerçek dispatch kararlarını (3 çağrı ve 3 atlama) ve oluşturulan/oluşturulmayan tabloların boyutlarını sayarak gösterir. Runtime ölçümü yapmadığı için **ampirik hızlanma iddiasında bulunmaz**.
- State sayısı teorik sayımdır; ölçülmüş bellek değeri **değildir**. Bu lab'da performans benchmark'ı yoktur; LAB 11'in runtime ve bellek benchmark'ları tekrarlanmaz.
- Referans enumeration, notebook assertion'ları ve şekil yönlendirme sınırlarına dahil değildir.

## 8. Notebook Yapısı

| Bölüm | Konu | Planlanan aşama |
|---|---|---|
| 00 | Öğrenme Hedefleri ve İş Problemi | 02 |
| 01 | Sentetik Ödeme Ağı ve İstekler | 02 |
| 02 | Graph ve İstek Modelleme | 02 |
| 03 | İş Kuralı Değerlendirmesi | 03 |
| 04 | Baseline Ödeme Yönlendirme | 03 |
| 05 | Kısıtlı Dynamic Programming | 04 |
| 06 | Yönlendirme Karar Motoru | 04 |
| 07 | Bağımsız Doğrulama ve İş Sonuçları | 05 |
| 08 | Mühendislik Kararı | 06 |

Notebook yolu: `labs/lab12/lab12_enterprise_capstone_payment_routing.ipynb`.

**Son yapı (30 hücre, 15 Markdown ve 15 kod).** Bölüm 08, üç Markdown hücresi `cell-26` (Mühendislik Kararı), `cell-27` (Production Sınırlamaları ve Ödünleşimler) ve `cell-28` (Öğrenme Çıktıları ve Bitirme Projesi Sonucu), ardından kod hücresi `cell-29` (Son Çalıştırılabilir Kontrol Noktası) içerir.

Hedef boyut: toplam 30 hücre, 15 Markdown ve 15 kod; **maksimum 35 hücre**. Notebook yalnızca Markdown içeren üç kısa öğrenci alıştırması ve **iki eşgüdümlü panelli tek statik şekil** içerir:

| Alıştırma | Bölüm | Görev |
|---|---|---|
| 1 | 03 | 8000 tutarının hangi kanalları kullanabileceğine karar verin, dışlanan her kanalın nedenini belirtin ve kanal maksimumuna eşit tutar için kuralı açıklayın |
| 2 | 05 | **PAY-002 isteğine dayanır.** Baseline'ın neden uygulanabilir olmadığını, state'in hangi boyutlara ihtiyaç duyduğunu, bir predecessor transition'ın nasıl çalıştığını, hangi uygulanabilir rotaların bulunduğunu ve vertex başına tek maliyet etiketinin bir alternatifi neden kaybedebileceğini açıklayın. `A`, `X`, `M`, `F` fixture'ı, bölüm metninde ve fixture koleksiyonunda scalar-label argümanını sağlar |
| 3 | 07 | Karar tablosundan bir istek seçin, durumunu ve constraint premium'unu açıklayın; `NO_ELIGIBLE_ROUTE` ile `NO_FEASIBLE_ROUTE` farkını açıklayın |

| Panel | İçerik |
|---|---|
| A | Devre dışı edge dahil orijinal ödeme ağı |
| B | Seçilen rotayla PAY-003'ün uygun ağı |

**Görselleştirme planı.** İki panel, layout algoritmasıyla değil elle seçilmiş **aynı sabit vertex konumlarını** kullanır; böylece okuyucu panelleri doğrudan karşılaştırır.

- Her vertex okunabilir etikete sahiptir; çizilen her edge, maliyet ve riskini `cost/risk` etiketiyle, örneğin `2/3`, gösterir.
- Panel A on iki edge'in tümünü çizer. Devre dışı `A → F` edge'i ayrıştırılır.
- Panel B aynı ağın on iki edge'ini çizer ve **üç** türü ayırır: **devre dışı** (`A → F`), **tutara uygun olmayan** (8000 tutarı için `A → D` ve `D → F`) ve **seçilen rota** (`A → E → F`). Uygun fakat seçilmemiş edge'ler dördüncü, nötr stili oluşturur.
- Her tür **yalnızca renkle değil, çizgi stili ve kalınlığıyla** farklılaşır; açıklama kutusu her türü adlandırır. Renkler, renk görme eksikliği dikkate alınarak seçilmiştir; ancak **palet doğrulaması yapılmamıştır**: palet, tarayıcı, LaTeX ve erişilebilirlik kontrolleri **DOĞRULANMADI**.
- **Panel A** orijinal ağı gösterir (12 kanal; devre dışı kanal açıklama kutusunda "Devre dışı kanal" olarak yer alır); **Panel B**, **PAY-003** kararını gösterir: dokuz uygun kanal, üç dışlanan kanal ve seçilen iki kanal `A → E` ile `E → F`.
- Şekil yalnızca veri kümesini ve kararı gösterir. **Ölçülmüş veri içermez**. Notebook başka şekil içermez.
- Notebook tamamlanmış sınıf materyali olarak sunulur; geliştirme aşaması ifadeleri **içermez**.

**Rehberli kodlama odağı.** Sınıf süresi **iş kuralları, algoritma seçimi, karar açıklaması ve sonuç yorumlamaya** ayrılır. Katılımcılar Dijkstra veya dynamic program'ı canlı olarak yeniden yazmaz. Doğrulama, önceki lab'larda öğretilmiş iki algoritma, bağımsız referans, fixture'lar ve şekil kodu **hazırlanmış sınıf gösterimleridir**.

**Kod bütçesi geçmişi.** Satırlar **fiziksel kaynak satırlarıdır**; yorumlar ve boş satırlar sayılır. Aşağıdaki aşama gerçekleşmeleri ve son toplam, notebook kaynaklarının kesin sayımlarıdır. Bütçe onaylarına eşlik eden kategori dağılımları **yaklaşıktı** ve örtüşebilirdi; dolayısıyla esas ölçüm fiziksel sayımdır.

| Aşama | İçerik | Yeni hücreler | İlk plan | Onaylı sınır (geçmiş) | Gerçekleşen |
|---|---|---:|---:|---|---:|
| 02 | Bölüm 00–02: veri kümesi, istekler, doğrulama, modelleme | 9 | 165 | 245 (istisna) | 245 |
| 03 | Bölüm 03 ve 04: iş kuralları, baseline yönlendirme | 6 | 145 | 191 (istisna) | 191 |
| 04 | Bölüm 05 ve 06: kısıtlı DP, karar motoru | 6 | 155 | 181 (istisna) | 181 |
| 05 | Bölüm 07: bağımsız doğrulama, iş sonuçları, şekil | 5 | 125 | 110 (ara), sonra 163 (istisna) | 163 |
| 06 | Bölüm 08: mühendislik kararı ve kontrol noktası | 4 | 35 | 23, sonra 50, sonra 70 (istisna) | 68 |
| **Toplam** | | **30** | **625** | | **848** |

- **İlk kod hacmi hedefi olan 550–650 satıra ulaşılamadı.** İlk öngörü 625 satırdı. Gerçek toplam **848** satırdır: öngörüden 223, hedef üst sınırından 198 ve genel 750 üst sınırından 98 satır fazla.
- **Sınır geçmişi.** Genel planlama üst sınırı 750 satırdı. LAB 12'ye özgü onaylı üst sınır önce 803'e (Aşama 05), sonra 830'a (Aşama 06 revizyonu), son olarak **850**'ye çıkarıldı. 848 gerçek toplam, son sınır içinde olup **2 satır kapasite** kalmıştır. Sınır her defasında açık onayla yükseltildi; hiçbir onay kabul kriterini değiştirmedi.
- **Uzun hücre istisnaları.** 60 fiziksel satırı aşan kod hücreleri: `cell-07` (93), `cell-13` (111), `cell-20` (85), `cell-23` (77) ve `cell-29` (68). 80'i aşanlar `cell-07`, `cell-13` ve `cell-20`'dir. Kendi aşamalarının bütçeleriyle raporlanıp onaylandılar. Doğrulama fixture'larını, bağımsız beklentileri ve uçtan uca kontrolleri içerirler; katılımcıların canlı yazdığı kod değil, **hazırlanmış sınıf gösterimleridir**.
- Okunabilirliğe satır sınırından daha yüksek öncelik verildi. Bütçeye ulaşmak için sıkıştırılmış biçimlendirme kullanılmadı; satır tasarrufu için doğrulama zayıflatılmadı.
- **Bütçe kontrolü.** Aşama notebook'u değiştirmeden önce aday kodu depo dışında hazırlandı ve fiziksel satırları sayıldı. Ayrılan bütçe aşıldığında aşama, depoyu değiştirmeden durdu ve onay istedi.

Planlanan süre yaklaşık 30 dakika rehberli uygulamadır; üst sınır 40 dakikadır. **Gerçek sınıf süresi DOĞRULANMADI.** Notebook'un 30–40 dakikada sıfırdan yazılması amaçlanmaz.

### Notebook'u çalıştırma

Notebook oluşturulduktan sonra depo kökünden, `pyproject.toml` ve `uv.lock` tarafından tanımlanan **kilitli** proje ortamıyla çalıştırın:

```text
uv run --locked jupyter lab labs/lab12/lab12_enterprise_capstone_payment_routing.ipynb
```

Hücreleri yukarıdan aşağıya çalıştırın ("Restart & Run All"); sonraki hücreler önceki değişkenleri yeniden kullanır. Commit edilmiş notebook'un çıktıları temiz tutulur.

Tüm notebook'u depoya dokunmadan temiz kernel'den çalıştırmak için çalıştırılmış kopyayı deponun **dışına** yazın; kilitli ortamı yeniden eşitlemeden kullanın:

```text
uv lock --check
uv run --locked --no-sync jupyter nbconvert --to notebook --execute labs/lab12/lab12_enterprise_capstone_payment_routing.ipynb --output-dir <directory outside the repository> --output executed.ipynb
```

`MPLBACKEND` ortam değişkeni inline olmayan backend'e ayarlıysa, şeklin inline PNG olarak yakalanması için çalıştırmadan önce kaldırın. Kernel interpreter'ı, kilitli proje ortamının interpreter'ı olmalıdır.

## 9. Kapsam Kısıtları

- Eğitmen eşliğinde ~30 dakikalık uygulama; planlama üst sınırı 40 dakika (yalnızca hedef süreler; doğrulanmadı).
- Katılımcıların tüm kodu sıfırdan yazması beklenmez.
- Tek küçük sentetik ağ (6 vertex, 12 directed edge), altı ödeme isteği ve küçük fixture'lar.
- İki yönlendirme algoritması: lexicographic Dijkstra ve exact-hop, exact-risk dynamic program.
- Yalnızca Markdown içeren üç kısa öğrenci alıştırması ve iki eşgüdümlü panelli tek statik şekil.
- Bağımsız exhaustive referansa karşı assertion tabanlı doğruluk doğrulaması.
- Temiz kernel'den bağımsız çalıştırma; önceki LAB'lara bağımlılık yok.
- Yeni bağımlılık, mimari, design pattern, service framework veya sınıf hiyerarşisi yok. Sözlük ve tuple'larla basit, tür belirtilmiş fonksiyonlar kullanılır.
- Yalnızca hard constraint'ler: kanal kullanılabilirliği, maksimum tutar, maksimum hop ve maksimum risk.
- Runtime veya bellek ölçümü yok.

## 10. Kapsam Dışı

- Gerçek bankacılık veya müşteri verileri
- Gerçek ödeme yürütme, mutabakat veya hesap bakiyeleri
- Dolandırıcılık olasılığı, finansal risk modelleri veya düzenleyici kararlar
- Likidite yönetimi ve önceki ödemelerce tüketilen kapasite
- Döviz dönüşümü ve gerçek ücret tarifeleri
- Negatif veya sıfır maliyetler ve negatif riskler
- Maliyet-risk ağırlıklı birleşimleri ve Pareto-frontier algoritmaları
- Dominance pruning, sparse DP ve k-shortest paths dahil ek kısıtlı yönlendirme algoritmaları
- Performans, runtime ve bellek benchmark'ları
- Dinamik yönlendirme güncellemeleri ve eşzamanlı istekler
- API'ler, veritabanları, microservice'ler ve service framework'ler
- Sınıf hiyerarşileri ve design pattern'ler
- Mutation testing veya fault injection
- Production ölçeğinde yük testi ve production service-level iddiaları
- Ek bağımlılıklar

## 11. Kabul Kriterleri

Sonlu tamsayı değerler tam eşitlikle karşılaştırılır. Birden fazla eşit derecede optimal rota varsa amaç değeri karşılaştırılır; aynı yollar gerekmez. **Uygulama ve doğrulaması mevcut olmadan hiçbir kriter geçti olarak işaretlenmez.** Aşağıdaki durumlar notebook'un son doğrulamasından sonra kaydedilmiştir. Kriterler ve doğrulama yöntemleri değiştirilmemiştir.

**Kanıt sınıfları.** *Kanıt* sütunu her kanıtın sınıfını belirtir:

- **N**, notebook'un kendisinde çalışan assertion'dır (hücreler `cell-NN` biçiminde adlandırılır).
- **X**, harici çalıştırmadır: kilitli ortamda temiz kernel çalıştırması; çalıştırılmış kopya ve PNG depo dışında saklanır.
- **S**, kaynak incelemesidir (uygulamanın okunması veya AST incelemesi).
- **T**, depo dışındaki geçici çalışma alanında `sys.settrace` ile salt okunur dahili state incelemesidir. Değişken, girdi, çıktı veya fonksiyon değiştirmez; önceki trace yapılandırmasını `finally` bloğunda geri yükler. Notebook kanıtı **değildir**.

**Durum değerleri.** `PASS`, `PASS WITH APPROVED BUDGET EXCEPTION` ve `EVIDENCE-LOCATION EXCEPTION`. Sonuncusu, özelliğin harici kanıtla **teknik olarak doğrulandığı**, ancak kriterin kanıtı notebook'un parçası olarak tanımladığı anlamına gelir. **Beş kanıt konumu istisnasının tümü (AC-2, AC-4, AC-7, AC-8 ve AC-13) onaylıdır**; koşulsuz `PASS` sonuçları değildir. Uygulama kusuru değildirler. Sınıf süresi, tarayıcı render'ı, erişilebilirlik, palet ve LaTeX render'ı **DOĞRULANMADI**; zorunlu kriterlere dahil değildir.

| # | Kriter | Doğrulama yöntemi | Durum | Kanıt |
|---|---|---|---|---|
| AC-1 | Ödeme ağı sözleşmesi ve kesin yapısal ground truth | 6 benzersiz vertex, altı zorunlu alanı içeren 12 edge kaydı, benzersiz yönlü çiftler, self-loop olmaması, uçların vertex'ler arasında olması, pozitif tamsayı maliyetler, negatif olmayan tamsayı riskler, pozitif tamsayı maksimum tutarlar, Boolean bayraklar, tam bir devre dışı edge (`A → F`), toplam maliyet 41, toplam risk 17 ve canonical sırayı assertion ile doğrulayın; altı istek kaydının tam olarak belirtildiği gibi olduğunu doğrulayın | PASS | N: `cell-02` (sayılar, toplamlar, sıra), `cell-04` ve `cell-07` (alan ve tür kuralları), `cell-29` (altı istek kaydı ve on iki edge kaydının onaylı sırada literal ground truth ile karşılaştırılması) |
| AC-2 | Ödeme isteği girdi doğrulaması | Sözlük olmayan istek, eksik alan, boş veya string olmayan `request_id`, istek grubunda yinelenen `request_id`, bilinmeyen kaynak/hedef, aynı kaynak ve hedef, boolean/float/string/sıfır/negatif `amount`, 0/6/tamsayı olmayan `max_hops`, −1/13/tamsayı olmayan `max_risk` ve geçersiz edge kayıtları için `ValueError` oluştuğunu doğrulayın; `max_hops` 1 ve 5 ile `max_risk` 0 ve 12'nin kabul edildiğini ve geçersiz istekte yönlendirme çalışmadığını doğrulayın | EVIDENCE-LOCATION EXCEPTION (bir madde) | N: `cell-07` içinde 68 doğrulama durumu, geçerli 1/5 ve 0/12 sınırları, `route_payment` içinde reddedilen istek (`cell-20`). *Yönlendirme çalışmaz* maddesi S (`route_payment` çağrı sırası `validate_payment_request` ile başlar) ve T (son notebook fonksiyonlarında salt okunur çağrı gözlemi) ile doğrulanır: 24 geçersiz tek-istek fixture'ının tümü `ValueError` üretti; `filter_eligible_edges`, `build_adjacency`, `find_baseline_route` ve `find_constrained_route` için **0** çağrı gözlendi. Pozitif kontroller PAY-002 ve PAY-006 sırasıyla 1, 1, 1, 1 ve 1, 1, 1, 0 çağrı verdi. Bu notebook assertion'ı değildir |
| AC-3 | İş kuralı uygunluğu ve ret açıklamaları | Uygun edge sayılarını 11 (1000 tutarı), 11 (5000), 9 (5001), 9 (8000), 3 (15000) ve 0 (25000) olarak doğrulayın; kanal maksimumuna eşit tutarın uygun kaldığını, her iki nedeni içeren bir edge dahil neden kodlarını ve sıralarını, altı vertex'in korunduğunu doğrulayın | PASS | N: 11, 11, 9, 9, 3, 0 sayıları, eşitlik durumu, 50001 tutarında `A → F` için her iki neden dahil nedenler ve korunan altı vertex (`cell-13`, `cell-23`) |
| AC-4 | Eşdeğer uygun graph gösterimleri | Altı isteğin her biri için uygun edge list'ten ve uygun adjacency'den edge kümesini türetin; birbirleriyle ve bağımsız oracle'ın ham kayıtlardan türettiği edge kümesiyle eşitliği doğrulayın | EVIDENCE-LOCATION EXCEPTION | N: `cell-29`, filtre veya oluşturucuyu kullanmadan ham kayıtlardan ve tutardan uygun edge kümesini türetir; altı isteğin tümü için kararın uygun edge'leri ve uygun adjacency ile karşılaştırır. T: oracle'ın gerçek yerel `usable` koleksiyonu, 16 istek için iki modda da gözlemlenmiştir; özel uygun kayıtlar, kimlikler ve adjacency ile eşittir (altı özniteliğin tümü). `reference_search` yalnızca amaç değeri döndürdüğünden notebook oracle'ın kendi kümesini dışarı açmaz |
| AC-5 | Baseline yönlendirme optimalliği | Altı istek ve fixture'lar için baseline amaç değerini `(cost, hops, risk)`, erişilemeyen hedefte `None` dahil exhaustive simple-path referansıyla karşılaştırın; devre dışı edge'in asla kullanılmadığını doğrulayın | PASS | N: altı istek ve dokuz fixture'ın tümünde baseline amaçları, `None` dahil simple-path referansına eşittir (`cell-23`); devre dışı edge asla kullanılmaz (`cell-20`) |
| AC-6 | Baseline rota yeniden oluşturma ve metrik tutarlılığı | Her baseline rota için başlangıç/bitiş vertex'lerini, uygun ardışık edge'leri, tekrarlanan vertex olmadığını ve bağımsız toplanan maliyet/hop/riskin raporlanan metriklere eşitliğini doğrulayın | PASS | N: `assert_valid_route` ham kayıtlardan metrikleri yeniden toplar; uçları, uygun edge'leri ve vertex tekrarı olmadığını kontrol eder (`cell-20`) |
| AC-7 | Kısıtlı DP doğruluğu | Base state'i, bağımsız satırlarla tablo boyutlarını `(K + 1)`, `(R + 1)` ve `V`, zincir fixture'ında yalnızca önceki katmandan transition'ı ve scalar-label fixture'ı dahil üç dynamic-programming isteği ile fixture'lar için seçilen amacın exhaustive walk oracle'a eşitliğini doğrulayın | EVIDENCE-LOCATION EXCEPTION | N: seçilen amaçlar, üç dynamic-programming isteği ve `partial states` dahil tüm fixture'larda walk oracle'a eşittir; `cell-29` içindeki zincir fixture'ında `K = 1`, `None`; `K = 2`, `(2, 2, 0)` verir. T: 11 temsilî durumda gerçek maliyet ve predecessor tablolarının boyutları `(K + 1)`, `(R + 1)`, `V`; satır ve katmanlar bağımsız; `cost[0][0][source] = 0`, diğer tüm state'ler `inf`, predecessor'lar boştur. Fonksiyon yalnızca rota döndürdüğünden base state ve tablo boyutlarına notebook'tan erişilemez |
| AC-8 | Kısıtlı rota uygulanabilirliği ve yeniden oluşturma | Seçilen her rota için uygun ardışık edge'leri, hop sayısının seçilen hop'a eşitliğini ve en fazla `max_hops` olmasını, bağımsız toplanan riskin seçilen riske eşitliğini ve en fazla `max_risk` olmasını, bağımsız toplanan maliyetin tablo değerine eşitliğini doğrulayın | EVIDENCE-LOCATION EXCEPTION | N: seçilen her rotanın uygun edge'leri, hop sayısı, riski ve yeniden toplanan maliyeti (`cell-20`). T: erişilemeyen hedefler dahil 11 durumda döndürülen maliyet seçilen hedef tablo değerine eşittir; predecessor zinciri rotayı yeniden oluşturur; yeniden toplanan rota maliyeti eşittir. Tablo değerine notebook'tan erişilemez |
| AC-9 | Doğru algoritma seçimi ve DP atlama politikası | Kaydedilen dispatch kanıtından dynamic program'ın tam olarak PAY-002, PAY-003 ve PAY-005 için çalıştığını, PAY-001, PAY-004 ve PAY-006 için atlandığını; uygun rota yoksa çalışmadığını; sayıların 3 ve 3 olduğunu doğrulayın | PASS | N: `dp_invoked`, PAY-002, PAY-003 ve PAY-005 için `True`, diğer üçü için `False`; sayılar 3 ve 3 (`cell-20`, `cell-29`); uygun rotası olmayan PAY-006 için `False`. X/S: harici wrapper tam üç dynamic-programming çağrısı gözlemledi (depoya dahil değil) |
| AC-10 | Beklenen altı iş kararı ve constraint premium'ları | Altı istek için Bölüm 7'deki durum, seçilen rota, maliyet, hop ve riski; 0, 3, 6 ve 0 premium'larını; iki reddedilen istekte `None` metrikler ve `None` premium'u; 4 başarılı rota ve 2 reddedilen isteği doğrulayın | PASS | N: durumlar, rotalar, metrikler, 0, 3, 6, 0 premium'ları, her iki rette `None`, 4 başarı ve 2 ret (`cell-20`, `cell-29`) |
| AC-11 | Bağımsız referans ve odaklı fixture uyumu | Yalnızca ham veriyi kullanan oracle ile altı istekte ve Bölüm 7'nin her fixture'ında motor, walk oracle ve simple-path referansı arasındaki uyumu doğrulayın | PASS | N: altı istek (iki mod), dokuz odaklı fixture (iki mod) ve beş sınır isteği (5000, 5001, 50001 tutarları, kabul edilen ağda sıfır risk bütçesi ve `F`'den `A`'ya istek) oracle ile karşılaştırılır (`cell-23`, `cell-29`). S: oracle yalnızca ham kayıtları okur. T: uygun koleksiyonu haricen gözlemlenmiştir |
| AC-12 | Girdi ve saklanan state mutation koruması | Her işlemden önce ve sonra alınan vertex, edge kaydı, istek ve saklanan karar deep copy'lerini karşılaştırın | PASS | N: vertex'ler, edge'ler, istekler, adjacency ve saklanan sonuçların deep-copy snapshot'ları her işlemden sonra karşılaştırılır (`cell-07`, `cell-20`, `cell-23`, `cell-29`) |
| AC-13 | Açıklanabilir kararlar, görselleştirme ve mühendislik yorumu | Her kararın tüm sözleşme anahtarlarını ve uygun yerlerde durum, ihlal edilen bütçeler ve premium'u belirten deterministic açıklamayı içerdiğini; devre dışı, tutara uygun olmayan ve seçilen edge'leri ayıran iki panelli tek şekli (PNG olarak doğrulanmış); ölçülmüş hızlanma iddiası içermeyen ve riskin dolandırıcılık olasılığı olmadığını belirten yorumu doğrulayın | EVIDENCE-LOCATION EXCEPTION (bir madde) | N: her karar sözleşme anahtarlarını içerir; dört durumun tümünde açıklamalar durum, rotalar, ihlal edilen bütçeler ve premium'u belirtir; tekrarlanan istekler eşit kararlar verir (`cell-20`, `cell-29`); şekil iki panel ve panel başına çizilmiş 12 edge içerir (`cell-24`); mühendislik metni ölçülmüş hızlanma iddia etmez, riskin dolandırıcılık olasılığı olmadığını belirtir (`cell-25`–`cell-28`, okumayla). X: PNG byte'ları (imza, 1115 × 515 piksel, tek görüntü) notebook dışındaki çalıştırılmış kopyada doğrulanmıştır |
| AC-14 | Temiz kernel'de çalıştırma | Önceki notebook'ları içe aktarmadan, kilitli ortam üzerinden `jupyter nbconvert --execute` ile temiz kernel çalıştırması | PASS | X: kilitli ortam interpreter'ı ile `uv run --locked --no-sync` üzerinden temiz kernel'de `jupyter nbconvert --execute`; hata ve önceki notebook import'u yok; `uv lock --check` geçer |
| AC-15 | Öğretim kapsamı ve onaylı kod bütçesi | Bölüm 8 hedeflerine uygun hücre sayıları (30 hücre, 15 Markdown ve 15 kod, en fazla 35), üç Markdown alıştırması, iki panelli tek şekil, onaylı aşama bütçeleri ve 750 satır üst sınırı içinde kod satırları, Bölüm 10 öğelerinin olmaması | PASS WITH APPROVED BUDGET EXCEPTION | N/S: 30 hücre (15 Markdown, 15 kod), üç Markdown alıştırması, iki panelli tek şekil, Bölüm 10 öğesi yok. Kod toplamı **848** satırdır; ilk 550–650 hedefi ve genel 750 sınırı **karşılanmamıştır**. Onaylı aşama bütçeleri (245, 191, 181, 163, 68) ve LAB 12'ye özgü **850** sınırı karşılanmıştır. Bkz. Bölüm 8 bütçe geçmişi |

### Kabul özeti

**Kapanış durumu: LAB 12, belgelenmiş istisnalarla kabul edilmiştir.**

- **Dokuz koşulsuz `PASS` kriteri:** AC-1, AC-3, AC-5, AC-6, AC-9, AC-10, AC-11, AC-12 ve AC-14.
- **Beş onaylı kanıt konumu istisnası:** AC-4, AC-7 ve AC-8 (oracle içindeki bir uygun-edge kümesi ve iki dynamic-programming tablo olgusu); yalnızca madde düzeyinde AC-2 (*geçersiz istekte yönlendirme çalışmaz*) ve AC-13 (*PNG olarak doğrulanmış*). Özellik teknik olarak haricen doğrulanmıştır; kriter kanıt konumu olarak notebook'u belirtir.
- **Bir onaylı bütçe istisnası:** AC-15. Gerçek kod hacmi **848** fiziksel satırdır. LAB 12'ye özgü onaylı üst sınır **850** satır; kalan kapasite **2** satırdır. İlk 550–650 satır hedefine **ulaşılmamıştır**.

Kanıt tek ağ, altı istek, dokuz fixture ve beş sınır isteğini kapsadığından evrensel algoritma doğruluğu iddia edilmez. Hiçbir ölçüm yapılmadığından performans iyileşmesi iddia edilmez.

**DOĞRULANMAYANLAR:** sınıf süresi, tarayıcı render'ı, erişilebilirlik, renk paleti doğrulaması, LaTeX render'ı, runtime branch coverage ve lab ölçüm yapmadığı için performans hakkındaki her ifade.

## 12. Geliştirme Yol Haritası

| Aşama | Açıklama | Durum |
|---|---|---|
| Aşama 01 | İş Problemi ve Kapsam | Tamamlandı |
| Aşama 02 | Ödeme Ağı ve İstek Modelleme | Tamamlandı |
| Aşama 03 | İş Kuralları ve Baseline Yönlendirme | Tamamlandı |
| Aşama 04 | Kısıtlı DP ve Karar Motoru | Tamamlandı |
| Aşama 05 | Bağımsız Doğrulama ve Görselleştirme | Tamamlandı |
| Aşama 06 | Mühendislik Kararı ve Son Kabul | Tamamlandı |

Bir sonraki aşama başlamadan önce her aşama onay gerektirir.

**LAB 12 durumu: belgelenmiş istisnalarla kabul edildi** (dokuz `PASS`, beş onaylı kanıt konumu istisnası ve bir onaylı bütçe istisnası).

## 13. Beklenen Öğrenme Çıktıları

Katılımcılar:

- Ödeme yönlendirme kararının istek doğrulama, iş kuralları, algoritma seçimi, kısıtlı optimizasyon, açıklama ve bağımsız doğrulamayı nasıl birleştirdiğini açıklayabilir.
- Uygun graph oluşturmak için kanal kullanılabilirliği ve maksimum tutar kurallarını uygulayabilir; dışlanan her edge'i neden koduyla açıklayabilir.
- Baseline'ın neden lexicographic etiketler kullandığını, kesinlikle pozitif maliyetlerin label-setting argümanını neden geçerli yaptığını ve optimal baseline rotanın neden simple olduğunu açıklayabilir.
- İki bütçeyi karşılayan baseline rotanın kısıtlı arama olmadan neden kabul edilebileceğini açıklayabilir.
- Scalar-cost Dijkstra'nın hop-risk kısıtlı problemi neden tek başına çözemediğini ve state'in kullanılan hop'ları ve tüketilen riski neden içermesi gerektiğini açıklayabilir.
- Predecessor'larla `dp[k][r][v]` recurrence'ını yazıp izleyebilir; hedef state'i önce maliyet, sonra hop, sonra risk ile seçebilir.
- Dört durumlu karar politikasını uygulayabilir; `NO_ELIGIBLE_ROUTE` ile `NO_FEASIBLE_ROUTE` ayrımını yapabilir.
- Constraint premium hesaplayıp yorumlayabilir; devre dışı veya tutara uygun olmayan rotanın neden asla referans olmadığını açıklayabilir.
- Yönlendirme motorunu, odaklı fixture'larla ham veriden türetilen bağımsız exhaustive referansa karşı doğrulayabilir; aynı yolların neden gerekmediğini açıklayabilir.
- `O((K + 1)(R + 1)V)` saklama alanı dahil her aşamanın karmaşıklığını belirtebilir; dynamic program'ın risk bütçesinde neden pseudo-polynomial olduğunu açıklayabilir.
- Algorithm-dispatch sayılarını mühendislik kanıtı olarak kullanabilir; bunların neden hızlanma kanıtlamadığını açıklayabilir.
- Sonuçları gerçek ücretler, dolandırıcılık olasılığı veya düzenleyici karar olarak değil, sentetik eğitim değerleri olarak değerlendirebilir.

