# LAB 04 — Bankacılık Batch Job Bağımlılık Motoru

## 1. Genel Bakış

| Öğe | Değer |
|---|---|
| Lab | 04 |
| Başlık | Bankacılık Batch Job Bağımlılık Motoru |
| Oturum | Gün 01 — Oturum 04 |
| Konu | DAG, Topological Sorting ve DAG üzerinde Dynamic Programming |
| Dil | Python 3.12 |
| Biçim | Jupyter Notebook, eğitmen eşliğinde |
| Notebook | `labs/lab04/lab04_dag_dependency_engine.ipynb` |
| Hedef Uygulama Süresi | ~30 dakika (90 dakikalık bir oturum içinde); gerçek bir sınıfta henüz doğrulanmadı |
| Veri | Tamamen sentetik |

Bu lab, End-of-Day batch job'larını yönlü bir iş bağımlılık grafı olarak modeller. Katılımcılar
Kahn's Algorithm ile geçerli bir çalıştırma sırası bulur, döngüsel bağımlılıkları reddeder ve DAG
üzerinde Dynamic Programming kullanarak en erken başlama ve bitiş zamanlarını, critical path'i ve
teorik en kısa tamamlanma süresini (makespan) hesaplar.

Bu lab, LAB 01, LAB 02 ve LAB 03'ten bağımsızdır. Üretim ortamına yönelik bir
job scheduler veya workflow orchestration motoru değil, eğitim alıştırmasıdır.

## 2. İş Problemi

Bir banka, End-of-Day işlemleri sırasında birden fazla batch job çalıştırır. Bazı işler bağımsızken
bazıları önceki işlerin bitmesini beklemelidir.

Bu lab aşağıdaki soruları yanıtlar:

- Bağımlı batch job'lar için geçerli bir çalıştırma sırası nedir?
- Bağımlılık ağı döngü içeriyor mu?
- Hangi işler eşzamanlı çalışabilir?
- Her işin en erken başlama zamanı nedir?
- Her işin en erken bitiş zamanı nedir?
- Batch workflow'un critical path'i nedir?
- Teorik en kısa tamamlanma süresi nedir?
- Bağımlılıkları gözeten paralel çalıştırma, sıralı çalıştırmadan nasıl farklıdır?

Döngüsel bağımlılık içeren bir graf geçerli bir DAG değildir ve scheduling analizi için reddedilir.

## 3. Öğrenme Hedefleri

Bu lab sonrasında katılımcılar şunları yapabilir:

- Directed Acyclic Graph (DAG) temellerini açıklamak ve bağımlılıkları graf olarak modellemek.
- In-degree ve out-degree hesaplamak.
- Kahn's Algorithm ile topological ordering üretmek.
- Döngüsel bağımlılıkları tespit etmek.
- Bağımlılıkları gözeten paralel çalıştırma fırsatlarını belirlemek.
- Vertex süreleriyle DAG üzerinde Dynamic Programming uygulamak (longest path).
- En erken başlama zamanını, en erken bitiş zamanını ve makespan'i hesaplamak.
- Bir critical path'i yeniden oluşturmak.
- Zaman ve alan karmaşıklığını belirtmek.
- İş yüküne dayalı mühendislik kararı vermek.

## 4. Ön Koşullar

- Python temelleri: fonksiyonlar, listeler, sözlükler, set'ler, `collections.deque`.
- LAB 02'deki graf terimleri (directed edge, adjacency list, BFS ve queue).
- LAB 03'teki Dynamic Programming terimleri (state, base case, transition).
- Ortam: `pyproject.toml` içinde zaten tanımlanmış Python 3.12, JupyterLab, NetworkX ve Matplotlib.
- Bağımlılık değişikliği gerekmez.

## 5. Sentetik Veri Kümesi Sözleşmesi

| İş ID | İş Adı | Süre (dakika) | Bağımlılıklar |
|---|---|---:|---|
| JOB-001 | İşlem Verilerinin Çıkarılması | 10 | Yok |
| JOB-002 | Bakiye Hesaplama | 15 | JOB-001 |
| JOB-003 | İşlem Doğrulama | 8 | JOB-001 |
| JOB-004 | Mutabakat | 12 | JOB-002, JOB-003 |
| JOB-005 | Risk Hesaplama | 9 | JOB-004 |
| JOB-006 | Düzenleyici Raporlama | 6 | JOB-004 |
| JOB-007 | Gün Sonu Tamamlama | 4 | JOB-005, JOB-006 |

İş kaydı alanları: `job_id`, `job_name`, `duration_minutes`, `dependencies`.
Gösterim: `list[dict]`.

Veri kısıtları:

- İş tanımlayıcıları benzersiz, büyük/küçük harfe duyarlı, boş olmayan string'lerdir. Adlar boş olmayan string'lerdir.
  Yalnızca boşluk içeren tanımlayıcılar ve adlar reddedilir.
- Süreler kesinlikle pozitif tam sayılardır. Boolean süreler reddedilir.
- `dependencies`, iş tanımlayıcılarının listesidir. Boş liste geçerlidir.
- Bağımlılık tanımlayıcıları mevcut işlere başvurmalıdır.
- Yinelenen bağımlılık girdileri ve öz bağımlılıklar reddedilir.
- Birden fazla source iş, birden fazla sink iş, bağlantısız bileşenler, izole işler ve boş
  veri kümeleri geçerlidir.
- Geçersiz girdi `ValueError` oluşturur.

**Doğrulama ve cycle detection karşılaştırması.** Yapısal girdi doğrulaması döngü aramaz. Dolaylı
döngüler (örneğin `A → B → C → A`) yapısal doğrulamadan geçer; topological sorting tarafından
tespit edilip reddedilmelidir. Bunlar iki ayrı sorumluluktur.

### Scheduling varsayımları

- İş süreleri bilinen, sabit ve deterministik değerlerdir.
- Tüm source işler sıfır anında hazırdır.
- Bağımlılıklar finish-to-start anlamını taşır: bir iş ancak tüm ön koşul işleri
  bittikten sonra başlar.
- İşler non-preemptive'dir.
- Sınırsız paralel çalıştırma kaynağı varsayılır; kaynak çekişmesi ve
  iletişim gecikmesi yoktur.
- Retry, hata veya kurtarma süresi ve ek scheduling kısıtları yoktur.

En erken tamamlanma süresi **yalnızca bu varsayımlar altında teorik minimum makespan'dir**.
Gerçek bankacılık altyapısı için bir garanti değildir.

### Bağımsız ground truth (onaylanmış veri kümesi)

| İş ID | In-Degree | Süre | En Erken Başlama | En Erken Bitiş |
|---|---:|---:|---:|---:|
| JOB-001 | 0 | 10 | 0 | 10 |
| JOB-002 | 1 | 15 | 10 | 25 |
| JOB-003 | 1 | 8 | 10 | 18 |
| JOB-004 | 2 | 12 | 25 | 37 |
| JOB-005 | 1 | 9 | 37 | 46 |
| JOB-006 | 1 | 6 | 37 | 43 |
| JOB-007 | 2 | 4 | 46 | 50 |

- Beklenen topological order (onaylanmış politika): JOB-001, JOB-002, JOB-003, JOB-004, JOB-005,
  JOB-006, JOB-007. Başka geçerli sıralar da vardır (örneğin JOB-003'ün JOB-002'den önce olması).
- Beklenen critical path: JOB-001 → JOB-002 → JOB-004 → JOB-005 → JOB-007 (10 + 15 + 12 + 9 + 4 = 50).
  Bu veri kümesinde uzunluğu 50 olan tek path budur.
- Toplam sıralı çalıştırma süresi: **64 dakika**.
- Teorik minimum makespan: **50 dakika**.
- Teorik süre azalması: **14 dakika** (sıralı sürenin %21.875'i).
- Paralellik fırsatları: JOB-002 ve JOB-003 10. dakikada; JOB-005 ve JOB-006
  37. dakikada başlayabilir.

Bu değerler sentetik iş sürelerinden hesaplanır. Ölçülen çalıştırma süreleri,
hızlanma benchmark'ı veya üretim performansı iyileşmesi **değildir**. Bir iş, tüm
predecessor'ları biter bitmez başlayabilir; topological order veya topological generation'lar
zorunlu senkron çalıştırma dalgaları anlamına gelmez.

## 6. Graf Modelleme Sözleşmesi

- Yönlü graf; her vertex bir batch job'dır.
- Her directed edge, ön koşul işten bağımlı işe yönelen bir
  finish-to-start bağımlılığıdır.
- İş süreleri edge weight değil, **vertex weight**'tir.
- Terminal ve izole işler dahil her iş adjacency list'te bir vertex'tir.
- Komşu listeleri deterministiktir ve iş tanımlayıcısına göre sıralıdır.
- Birincil gösterim: `dict[str, list[str]]`. Ek yapılar: in-degree eşlemesi ve
  iş süresi eşlemesi.
- Graf oluşturma ve scheduling hesaplamaları özgün veri kümesini değiştirmemelidir.

Onaylanmış veri kümesi için beklenen boyut: 7 vertex, 8 directed edge, 1 source (JOB-001) ve
1 sink (JOB-007).

## 7. Algoritma Seçimi

### Fonksiyon sözleşmeleri

| Fonksiyon | Döndürdüğü değer |
|---|---|
| `validate_job_inputs(jobs: list[dict]) -> None` | Hiçbir şey; yapısal olarak geçersiz girdide `ValueError` oluşturur |
| `build_dependency_graph(jobs: list[dict])` | `(graph, in_degree, durations)`: adjacency list, in-degree eşlemesi, süre eşlemesi |
| `topological_sort(graph, in_degree) -> list[str]` | Topological order; döngüsel grafta `ValueError` oluşturur |
| `compute_earliest_schedule(graph, in_degree, durations)` | `(earliest_start, earliest_finish, critical_predecessor, makespan)` |
| `reconstruct_critical_path(critical_predecessor, earliest_finish) -> list[str]` | İleri çalıştırma sırasında bir critical path |
| `exhaustive_critical_path_reference(jobs: list[dict])` | `(reference_makespan, reference_critical_path, enumerated_path_count)` |

**Ön koşullar:** graf, in-degree ve süre eşlemeleri `build_dependency_graph` çıktısı olmalı
veya aynı yapısal sözleşmeyi karşılamalıdır (her edge endpoint mevcut, adjacency list'ler sıralı,
in-degree'ler gelen edge sayısına eşit). Algoritmalar bunları her çağrıda yeniden doğrulamaz.
`compute_earliest_schedule`, girişte `topological_sort` fonksiyonunu bir kez çalıştırır; dolayısıyla
döngüsel graf herhangi bir zaman hesaplanmadan önce `ValueError` oluşturur. Exhaustive referans,
yalnızca küçük veri kümeleri için doğruluk oracle'ıdır.

### Kahn's Algorithm (topological sorting ve cycle detection)

- In-degree eşlemesini hesaplayın veya kopyalayın; özgün grafı veya in-degree eşlemesini değiştirmeyin.
- İş tanımlayıcısına göre sıralanmış sıfır in-degree vertex'lerle bir `collections.deque` başlatın.
- FIFO queue; giden komşuları sıralı işleyin; yeni uygun hale gelen vertex'leri sona ekleyin.
- Her vertex en fazla bir kez işlenir.
- Boş graf boş sıra üretir.
- Graftaki vertex sayısından daha az vertex işlenirse döngüsel
  bağımlılık grafı için `ValueError` oluşturun. İşlenmeyen vertex'ler hem döngü üyelerini **hem de**
  döngünün engellediği vertex'leri içerebilir; dolayısıyla bunlar döngü üyelerinin listesi değildir.

**Deterministik sıralama politikası:** başlangıçtaki sıfır in-degree vertex'ler sıralı, adjacency list'ler sıralı
ve queue FIFO'dur. Bu deterministiktir; ancak her graf için global olarak lexicographic açıdan
en küçük topological order'ı garanti etmez. Topological order tek başına çalıştırma çizelgesi değildir.

### DAG üzerinde Dynamic Programming

State: `ES(v)` en erken başlama, `EF(v)` en erken bitiş; `duration(v)` biliniyor.

- Source vertex `v`: `ES(v) = 0`, `EF(v) = duration(v)`.
- Source olmayan vertex `v`: tüm predecessor `u` değerleri üzerinde `ES(v) = max(EF(u))` ve
  `EF(v) = ES(v) + duration(v)`.
- Makespan: tüm işler üzerindeki en büyük `EF` (boş graf için 0).

Topological order, predecessor state'lerinin bağımlı vertex'ten önce hesaplanmasını garanti eder.
Uygulama iteratif forward propagation kullanır: her edge, ön koşul işin
en erken bitişini bağımlı işin en erken başlangıcına aktarır.

### Critical path'in yeniden oluşturulması

Critical path, toplam vertex süresi en yüksek olan bağımlılık path'idir. Yeni bir
optimizasyon algoritması değildir.

- Her iş için bir critical predecessor saklayın. Bir predecessor kesinlikle daha büyük
  en erken bitiş verdiğinde bunu güncelleyin; bitiş zamanları eşitse lexicographic açıdan daha küçük
  predecessor tanımlayıcısını tutun.
- En büyük en erken bitişe sahip terminal işi seçin; eşitlikte lexicographic açıdan
  daha küçük tanımlayıcıyı seçin.
- Predecessor başvurularını geriye izleyin ve path'i ileri çalıştırma sırasında döndürün
  (boş graf için boş).

Bu tie-breaking yalnızca seçimi deterministik yapar. Birden fazla critical path bulunabilir ve
politika bunları enumerate etmez. En geç başlama/bitiş, total float ve tam Critical Path Method
backward pass kapsam dışıdır.

### Bağımsız referans doğrulama stratejisi

NetworkX yalnızca bağımsız referans görevi görür; özel Kahn ve
DAG DP uygulamalarının yerini asla almaz. Referans graf doğrudan özgün iş kayıtlarından oluşturulur.
DAG geçerliliğini, topological order geçerliliğini (her bağımlılık edge'i ileri gider), cycle
reddini ve makespan'i kontrol eder. Makespan için `exhaustive_critical_path_reference`,
küçük DAG'ın source-to-sink path'lerini `nx.all_simple_paths` ile enumerate edip vertex sürelerini toplar.
Özel graf oluşturucu, Kahn, DP veya yeniden oluşturma fonksiyonlarını çağırmaz; NetworkX'in
edge-weighted longest-path fonksiyonları bu vertex-weighted probleme uygulanmaz. Birden fazla
geçerli topological order bulunduğundan, rastgele bir NetworkX sırasıyla tam eşitlik
aranmaz.

Eşit süreli path'ler arasında referans, lexicographic açıdan daha küçük **ters path
tuple'ını** tercih eder: karşılaştırma terminal vertex'ten başlar, ardından predecessor tanımlayıcılarını
geriye doğru karşılaştırır. Bu, özel kurallarla eşleşir (daha küçük terminal tanımlayıcısı, sonra daha küçük critical
predecessor tanımlayıcısı); global olarak lexicographic açıdan en küçük ileri path değildir. Eşit
uzunlukta iki critical path içeren küçük fixture (`A → Z → T` ve `B → C → T`) bu iki
sıralamayı ayırır.

### Karmaşıklık sözleşmesi

`V` iş sayısı, `E` bağımlılık sayısı, `Z` başlangıçtaki
sıfır in-degree vertex sayısıdır. Sınırlar, beklenen sabit zamanlı sözlük ve set işlemleriyle
sabit maliyetli tanımlayıcı karşılaştırmalarını varsayar.

| Bileşen | Zaman | Yardımcı / ek alan |
|---|---|---|
| Yapısal girdi doğrulaması | Beklenen O(V + E) | O(V) |
| Graf oluşturma (sıralamadan önce) | Beklenen O(V + E) | O(V + E) graf depolaması |
| Deterministik sıralama (tanımlayıcılar ve adjacency list'ler) | O(V log V + E log V) | — |
| Kahn's Algorithm (tam fonksiyon) | O(V + E + Z log Z) | O(V), ayrıca O(V) çıktı |
| DAG DP forward propagation (topological order verildiğinde) | O(V + E) | O(V) state depolaması |
| `compute_earliest_schedule` (Kahn'ı bir kez içerir) | O(V + E + Z log Z) | O(V) |
| Critical path'in yeniden oluşturulması | En kötü durumda O(V) | O(V) çıktı |
| Path-enumeration referansı | En kötü durumda exponential | O(V) mevcut path, ayrıca referans graf |

Tam özel işlem hattı (doğrulama, sıralamayla oluşturma, Kahn, DP ve yeniden oluşturma),
V ≥ 2 için en kötü durumda O((V + E) log V) ve O(V + E) depolamadır; boş veya tek vertex'li
graf sabit iş gerektirir. Görselleştirme, exhaustive referans ve notebook assertion'ları
bu sınırın parçası değildir. Path enumeration yalnızca küçük doğrulama fixture'larında kullanılır. Ampirik
performans benchmark'ı yapılmaz.

## 8. Notebook Yapısı

| Bölüm | Konu |
|---|---|
| 00 | Öğrenme Hedefleri ve İş Problemi |
| 01 | Sentetik Batch Job Veri Kümesi |
| 02 | DAG Modellemesi ve In-Degree |
| 03 | Kahn's Topological Sorting |
| 04 | Cycle Detection |
| 05 | DAG üzerinde Dynamic Programming |
| 06 | Critical Path ve Çizelge Görselleştirmesi |
| 07 | Doğruluk ve Karmaşıklık Analizi |
| 08 | Mühendislik Kararı |

Notebook yolu: `labs/lab04/lab04_dag_dependency_engine.ipynb`.
Hedef boyut: toplam 25–35 hücre; yaklaşık 15–20'si çalıştırılabilir kod hücresi. Son notebook
33 hücre (15 Markdown, 18 kod) ve üç kısa öğrenci alıştırması içerir.

### Notebook'u çalıştırma

Proje ortamı kurulu olarak (`uv sync`), repository kök dizininden:

```text
uv run jupyter lab labs/lab04/lab04_dag_dependency_engine.ipynb
```

Hücreleri yukarıdan aşağıya çalıştırın ("Restart & Run All"); sonraki hücreler önceki değişkenleri yeniden kullanır.
Headless çalıştırma için:

```text
uv run jupyter nbconvert --to notebook --execute labs/lab04/lab04_dag_dependency_engine.ipynb --output-dir <directory outside the repository>
```

Commit edilmiş notebook'un çıktıları temiz tutulur.

Son notebook tamamlanmış bir sınıf materyali gibi okunmalıdır: geliştirme
aşamasına özgü ifadeler **içermemelidir**.

## 9. Kapsam Kısıtları

- Eğitmen eşliğinde ~30 dakikalık rehberli uygulama (yalnızca hedef süre).
- Katılımcıların tüm kodu sıfırdan yazması beklenmez.
- Küçük, statik, sentetik veri kümesi (7 iş), ayrıca edge case'ler için çok küçük fixture'lar.
- İki veya üç kısa öğrenci alıştırması.
- Temel assertion tabanlı doğruluk doğrulaması ve kısa karmaşıklık analizi.
- Temiz kernel'dan bağımsız çalıştırma; önceki LAB'lara bağımlılık yoktur.
- Yeni bağımlılık, yeni mimari, design pattern veya sınıf hiyerarşisi yoktur.

## 10. Kapsam Dışı

- Üretim ortamında batch job çalıştırma
- Gerçek eşzamanlı veya asenkron görev çalıştırma
- Threading ve multiprocessing
- Dağıtık workflow çalıştırma
- Resource-constrained scheduling
- Worker pool optimizasyonu
- Priority scheduling
- Gerçek zamanlı scheduling kararları
- Üretim ölçeğinde çalışma süresi ve bellek doğrulaması
- Retry ve hata kurtarma mekanizmaları
- Apache Airflow veya diğer orchestration entegrasyonları
- Tam Critical Path Method backward pass
- En geç başlama ve en geç bitiş hesaplamaları
- Slack ve total float hesaplamaları
- Her critical path'in enumeration'ı
- DFS tabanlı topological sorting uygulaması
- Strongly connected components
- Dijkstra ve Bellman-Ford
- Büyük ölçekli sentetik graf üretimi
- Çalıştırma süresi benchmark'ları
- Memory profiling
- API ve veritabanı entegrasyonu
- Yeni bağımlılıklar
- Altyapı değişiklikleri

## 11. Kabul Kriterleri

| # | Kriter | Doğrulama yöntemi |
|---|---|---|
| AC-1 | Yapısal girdi doğrulaması geçersiz iş kayıtlarını ve bağımlılıkları reddeder | Yinelenen ID'ler, boş ID veya adlar, pozitif olmayan, tam sayı olmayan veya boolean süreler, bilinmeyen, yinelenen veya öz bağımlılıklar için `ValueError` oluştuğunu assert edin |
| AC-2 | Graf gösterimi beklenen tüm vertex ve directed edge'leri içerir | 7 vertex, 8 edge, 1 source, 1 sink ve beklenen sıralı komşu listelerini assert edin |
| AC-3 | In-degree eşlemesi bağımsız beklenen değerlerle eşleşir | Ground truth tablosunun in-degree sütunuyla karşılaştırın |
| AC-4 | Kahn's Algorithm, onaylanmış veri kümesi için geçerli deterministik topological order döndürür | Beklenen sırayı ve her bağımlılık edge'inin ileri gittiğini assert edin |
| AC-5 | Döngüsel bağımlılık grafları `ValueError` oluşturur | Doğrudan ve dolaylı cycle fixture'ları |
| AC-6 | En erken başlama ve bitiş zamanları bağımsız ground truth ile eşleşir | Ground truth tablosunun ES/EF sütunlarıyla karşılaştırın |
| AC-7 | Teorik makespan 50 dakikadır | 50 değerini assert edin |
| AC-8 | Yeniden oluşturulan critical path beklenen path ve toplam süreyle eşleşir | JOB-001 → JOB-002 → JOB-004 → JOB-005 → JOB-007 ve 50 süre değerini assert edin |
| AC-9 | Çizelgelenen her iş için bağımlılık feasibility'si korunur | Her işin başlangıcı ≥ her ön koşulun bitişi koşulunu assert edin |
| AC-10 | Birden fazla source, birden fazla sink, izole işler, bağlantısız bileşenler, boş graflar ve eşit süreli critical path'ler doğru işlenir | Elle hesaplanmış küçük fixture'lar |
| AC-11 | Bağımsız NetworkX referans doğrulaması DAG geçerliliğini ve optimal makespan'i onaylar | NetworkX DAG kontrolleri ve küçük DAG path enumeration ile karşılaştırın |
| AC-12 | Algoritma çalıştıktan sonra özgün veri kümesi, adjacency list ve in-degree eşlemesi değişmeden kalır | Öncesi ve sonrası deep copy'leri karşılaştırın |
| AC-13 | Notebook, önceki LAB'lar çalıştırılmadan temiz kernel'dan başarıyla çalışır | `jupyter nbconvert --execute` ile temiz kernel'da çalıştırma |
| AC-14 | Notebook onaylanmış sınıf kapsamı içinde kalır | Hücre sayıları Bölüm 8 hedefleri içinde; Bölüm 10 öğeleri mevcut değil |

## 12. Geliştirme Yol Haritası

| Aşama | Açıklama | Durum |
|---|---|---|
| Aşama 01 | İş Problemi ve Kapsam | Tamamlandı |
| Aşama 02 | Sentetik Veri Kümesi ve DAG Modellemesi | Tamamlandı |
| Aşama 03 | Topological Sorting ve Cycle Detection | Tamamlandı |
| Aşama 04 | DAG Dynamic Programming ve Critical Path Görselleştirmesi | Tamamlandı |
| Aşama 05 | Doğruluk Testleri ve Karmaşıklık | Tamamlandı |
| Aşama 06 | Mühendislik Kararı ve Doğrulama | Tamamlandı |

Bir sonraki aşamaya geçilmeden önce her aşama için onay gerekir.

## 13. Beklenen Öğrenme Kazanımları

Katılımcılar şunları yapabilecektir:

- Batch job bağımlılıklarını directed acyclic graph olarak modellemek.
- Kahn's Algorithm ile deterministik topological order üretmek ve açıklamak.
- Döngüsel bağımlılık graflarını reddetmek ve işlenmeyen vertex'lerin neden mutlaka döngü üyesi olmadığını açıklamak.
- DAG üzerinde Dynamic Programming ile en erken başlama ve bitiş zamanlarını hesaplamak.
- Bir critical path'i yeniden oluşturmak ve teorik makespan'i okumak.
- Topological order ile çalıştırma çizelgesini, bağımlılıkları gözeten paralellik ile sıralı çalıştırmayı ayırt etmek.
- Sıralamanın ayrı maliyeti dahil her aşamanın karmaşıklığını belirtmek.
- Sonuçları ölçülmüş performans olarak değil, belirtilen varsayımlar altındaki teorik değerler olarak ele almak.


