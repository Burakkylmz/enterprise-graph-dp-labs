# LAB 09 — ATM Nakit İkmal Rotası Optimizasyonu

## 1. Genel Bakış

| Öğe | Değer |
|---|---|
| Laboratuvar | 09 |
| Başlık | ATM Nakit İkmal Rotası Optimizasyonu |
| Oturum | Gün 03 — Oturum 09 |
| Konu | Bitmask Dynamic Programming (Held-Karp) ile Travelling Salesman Problem |
| Dil | Python 3.12 |
| Biçim | Jupyter Notebook, eğitmen eşliğinde |
| Notebook | `labs/lab09/lab09_atm_cash_replenishment.ipynb` |
| Hedef Uygulama Süresi | ~30 dakika, planlanan üst sınır 40 dakika; doğrulanmamış planlama hedefidir, gerçek bir sınıfta henüz doğrulanmamıştır |
| Veri | Tamamen sentetik |

Bu laboratuvar merkez depodan ayrılıp **her ATM'yi tam bir kez** ziyaret ederek depoya dönen tek araç için en ucuz turu bulur. Katılımcılar ziyaret edilen ATM kümesini **bitmask** ile gösterir; her alt küme ve her son ATM için dense `dp[mask][j]` tablosunu doldurur; en iyi son ATM'yi seçer; predecessor indeksleriyle turu yeniden kurar; sonucu nearest-neighbor turuyla ve tüm ziyaret sıralarının bağımsız exhaustive enumeration'ıyla karşılaştırır.

Laboratuvar LAB 01–LAB 08'den **bağımsızdır**: notebook önceki notebook'lardan hiçbir şey import etmez. Küçük sentetik örnekte matematiksel optimizasyon alıştırmasıdır; üretim yönlendirme sistemi değildir.

## 2. İş Problemi

Nakit taşıma ekibi **merkez nakit dağıtım deposundan** başlar ve altı ATM'yi doldurmalıdır. Araç her ATM'yi bir kez ziyaret ederek depoya döner. Her konum çifti arasında sentetik tamsayı **taşıma maliyeti** vardır. Amaç **minimum toplam taşıma maliyetli** turu bulmaktır.

Bu, basitleştirilmiş modeldir: tek depolu **Travelling Salesman Problem (TSP)**.

- Bir depo ve altı ATM (yedi konum).
- **Complete graph**: her konum çifti arasında doğrudan maliyet vardır.
- **Simetrik** maliyetler: `X`'ten `Y`'ye maliyet, `Y`'den `X`'e maliyete eşittir.
- Maliyetler **negatif olmayan tamsayılardır**; optimizasyon sırasında sabittir.
- Tek araç. Her ATM tam bir ziyaret gerektirir.
- **Triangle inequality varsayılmaz.** Veri kümesinde depodan `C`'ye doğrudan gitmek 9, `A` üzerinden gitmek `2 + 6 = 8` maliyetlidir.

Tüm maliyetler **sentetik eğitim amaçlı taşıma puanlarıdır**; gerçek mesafeler, yolculuk süreleri, yakıt maliyetleri veya operasyonel veriler değildir.

**Neden yalnızca basitleştirilmiş model?** Gerçek ATM ikmal operasyonları sıklıkla araç kapasitesi, ATM başına nakit talebi, zaman pencereleri, gerçek güvenlik rotaları ve birden fazla araç içeren **Vehicle Routing Problem (VRP)** modeli gerektirir. Bunlar **laboratuvarın dışındadır**.

### Greedy seçim neden yeterli değildir?

**Nearest-neighbor** kuralı depodan başlar ve her zaman ziyaret edilmemiş en ucuz ATM'ye gider. Baseline veri kümesinde `DEPOT → A → B → C → D → E → F → DEPOT` sonucunu üretir:

| Adım | Geçiş | Maliyet |
|---|---|---:|
| 1 | `DEPOT → A` | 2 |
| 2 | `A → B` | 3 |
| 3 | `B → C` | 4 |
| 4 | `C → D` | 2 |
| 5 | `D → E` | 3 |
| 6 | `E → F` | 2 |
| 7 | `F → DEPOT` | 15 |
| | **Toplam** | **31** |

Optimal turun maliyeti **25** olduğundan greedy tur gerekenden `(31 − 25) / 31 × 100 ≈ 19.35%` daha pahalıdır. Her yerel seçim en ucuzudur; ancak greedy tur en pahalı dönüşe (15) sahip `F`'de biter. Yerel olarak ucuz edge, dönüş maliyeti hakkında bilgi vermez. Laboratuvar karşılaştırmayı kavramsal olarak tartışır; ayrı greedy algoritma **uygulamaz**.

### Varsayımlar

- Maliyetler toplamsal, simetrik ve turun sırasından bağımsızdır.
- Maliyet matrisi optimizasyon sırasında sabittir.
- Depo sabittir; araç orada başlayıp biter.
- Kapasite, talep, zaman penceresi veya güvenlik kısıtı yoktur; nakit taşınmaz.

Bu bir **matematiksel optimizasyon problemidir**; üretim nakit lojistiği sistemi değildir.

## 3. Öğrenme Hedefleri

Bu laboratuvardan sonra katılımcılar:

- Minimum maliyetli tur problemi formüle edip greedy seçimin neden başarısız olabildiğini açıklayabilir.
- ATM alt kümesini bitmask ile gösterip bit işlemleriyle ATM üyeliğini sınayabilir, ATM ekleyip çıkarabilir.
- `dp[mask][j]` state'ini kesin tanımlayıp bunun neden tur değil **kısmi path** maliyeti olduğunu açıklayabilir.
- Tabloyu singleton base state'lerden bottom-up, deterministik sırayla doldurabilir.
- **Depoya dönüş maliyetini** ekleyerek en iyi son ATM'yi seçebilir.
- Predecessor indekslerini saklayıp her adımda tam bir ATM biti çıkararak turu yeniden kurabilir.
- Yalnızca depolu ve tek ATM'li girdileri tutarlı işleyebilir.
- Ulaşılamayan state'ler dahil tabloyu bağımsız permutation enumeration ile doğrulayabilir.
- Zaman ve alan karmaşıklığını belirtip `2^n` bitmask büyümesini exhaustive enumeration'ın `n!` büyümesiyle karşılaştırabilir.

## 4. Ön Koşullar

- Python temelleri: functions, lists, dictionaries, sets, tuples ve integer operators.
- Bit işlemleri: shifts (`<<`, `>>`), and (`&`), or (`|`) ve xor (`^`).
- LAB 03–LAB 05 ve LAB 07–LAB 08'den Dynamic Programming terimleri (state, base case, transition, processing order, predecessor, reconstruction).
- Temel kombinatorik: permutations ve subsets.
- Ortam: `pyproject.toml` içinde zaten tanımlı Python 3.12, JupyterLab ve Matplotlib.
- Bağımlılık değişikliği gerekmez.

LAB 09 algoritma için graph kütüphanesi kullanmaz ve önceki notebook'ları import etmez.

## 5. Sentetik Veri Kümesi Sözleşmesi

### Konum kayıtları

| İndeks | Konum ID | Ad |
|---:|---|---|
| 0 | DEPOT | Merkez Nakit Dağıtım Deposu |
| 1 | A | ATM A |
| 2 | B | ATM B |
| 3 | C | ATM C |
| 4 | D | ATM D |
| 5 | E | ATM E |
| 6 | F | ATM F |

Konum ID'lerinin onaylı sırası `["DEPOT", "A", "B", "C", "D", "E", "F"]`'dir. Adlar görüntüleme etiketleridir; doğrulanan algoritma girdisine dahil değildir.

### Taşıma maliyeti matrisi

| Nereden / Nereye | DEPOT | A | B | C | D | E | F |
|---|---:|---:|---:|---:|---:|---:|---:|
| DEPOT | 0 | 2 | 6 | 9 | 8 | 7 | 15 |
| A | 2 | 0 | 3 | 6 | 7 | 8 | 6 |
| B | 6 | 3 | 0 | 4 | 5 | 7 | 8 |
| C | 9 | 6 | 4 | 0 | 2 | 5 | 7 |
| D | 8 | 7 | 5 | 2 | 0 | 3 | 6 |
| E | 7 | 8 | 7 | 5 | 3 | 0 | 2 |
| F | 15 | 6 | 8 | 7 | 6 | 2 | 0 |

Ham veri gösterimleri:

- `location_ids: list[str]`
- `cost_matrix: list[list[int]]`; `cost_matrix[x][y]`, indeksleri `x` ve `y` olan konumlar arasındaki maliyettir.

Tüm kayıtlar sentetiktir. Veri kümesi LAB 09 notebook'u içinde tanımlanır.

### Beklenen yapı

| Özellik | Değer |
|---|---|
| Konumlar | 7 |
| ATM konumları | 6 |
| Depolar | 1 |
| Maliyet matrisi | 7 × 7 |
| Undirected bağlantılar | 21 |
| Köşegen dışı directed girdiler | 42 |
| Benzersiz undirected edge maliyetleri toplamı | 126 |
| Tüm matris girdileri toplamı | 252 |
| Köşegen dışı zero-cost bağlantılar | yok (fixture'larda zero-cost bağlantılar geçerlidir) |

### Girdi doğrulama sözleşmesi

| Girdi | Kural |
|---|---|
| Konum listesi | Boş olmayan list olmalı; ilk konum `DEPOT` olmalıdır |
| Konum ID'leri | Benzersiz, boş veya yalnızca boşluk içermeyen string'ler; büyük/küçük harfe duyarlı; sessizce normalize edilmez |
| Maliyet matrisi | Konum sayısı kadar satır ve sütuna sahip list of lists |
| Matris girdileri | Her biri `type(value) is int` ve `value >= 0` koşullarını sağlar; `bool`, `float`, negatif ve sayısal olmayan değerler reddedilir; sıfır geçerlidir |
| Köşegen | Her köşegen girdisi sıfıra eşittir |
| Simetri | Her çift için `cost_matrix[x][y] == cost_matrix[y][x]` |
| Köşegen dışı zero-cost girdiler | Geçerli |

Geçersiz girdiler `ValueError` üretir; özgün girdiler değişmeden kalır.

### Bağımsız ground truth (baseline veri kümesi)

Aşağıdaki değerler bir çalışma betiğinde **384 dense state'in tamamında eşleşen iki ayrı hesaplamayla** türetilmiştir: `itertools.permutations` ile sıralı ATM prefix'lerinin exhaustive enumeration'ı ve bitmask recurrence.

**State space ve enumeration sayıları.**

| Ölçü | Değer |
|---|---:|
| ATM'ler `n` | 6 |
| Full mask | 63 |
| Alt kümeler (`0`–`63` mask'leri) | 64 |
| Ayrılan distance state'leri `64 × 6` | 384 |
| Ayrılan predecessor girdileri | 384 |
| Ulaşılabilir distance state'leri | 192 |
| Ulaşılamayan distance state'leri | 192 |
| `s = 1..6` alt küme boyutu başına ulaşılabilir state'ler | `[6, 30, 60, 60, 30, 6]` |
| Tam ziyaret permutation'ları `6!` | 720 |
| Boş olmayan sıralı prefix'ler, uzunluk 1–6 | 1,956 |
| Uygun predecessor transition'ları (teorik sayı) | 480 |
| Optimal tam tur maliyeti | 25 |
| Optimal tam ziyaret permutation'ları | 2 |

**Optimal turlar.** İkisinin maliyeti de 25'tir. İkincisi birincinin tersidir.

- `DEPOT → B → C → D → E → F → A → DEPOT`
- `DEPOT → A → F → E → D → C → B → DEPOT`

**Full mask 63 için nihai endpoint maliyetleri.** Kısmi maliyet `dp[63][j]` dönüşü içermez.

| Son ATM | Kısmi DP maliyeti | Dönüş maliyeti | Toplam tur maliyeti |
|---|---:|---:|---:|
| A | 23 | 2 | 25 |
| B | 19 | 6 | 25 |
| C | 20 | 9 | 29 |
| D | 21 | 8 | 29 |
| E | 19 | 7 | 26 |
| F | 16 | 15 | 31 |

`A` ve `B` 25'te eşittir. Nihai seçim en düşük ATM indeksli `A`'yı alır; **deterministik seçilmiş tur** `DEPOT → B → C → D → E → F → A → DEPOT` olur. Tie-breaking politikaları deterministik sonuç sağlar; leksikografik olarak en küçük tam rotayı zorunlu olarak üretmez.

**Seçilen exact state'ler.** `dp[mask][j]`, depoda başlayıp tam olarak `mask` içindeki ATM'leri ziyaret ederek ATM `j`'de biten en ucuz path'in maliyetidir. Dönüş maliyetini içermez.

| State | Mask bitleri | Maliyet | Ziyaret sırası |
|---|---|---:|---|
| `dp[1][0]` | `A` | 2 | `DEPOT → A` |
| `dp[2][1]` | `B` | 6 | `DEPOT → B` |
| `dp[3][0]` | `A, B` | 9 | `DEPOT → B → A` |
| `dp[3][1]` | `A, B` | 5 | `DEPOT → A → B` |
| `dp[7][0]` | `A, B, C` | 16 | `DEPOT → B → C → A` veya `DEPOT → C → B → A` (eşitlik) |
| `dp[7][1]` | `A, B, C` | 12 | `DEPOT → A → C → B` |
| `dp[7][2]` | `A, B, C` | 9 | `DEPOT → A → B → C` |
| `dp[15][3]` | `A, B, C, D` | 11 | `DEPOT → A → B → C → D` |

`dp[7][0]` state'inin eşit ucuzlukta iki ziyaret sırası vardır. Predecessor'ları artan indeks sırasıyla taramak ve yalnızca strict improvement ile değiştirmek `B` predecessor'ını (indeks 1) korur; saklanan rota `DEPOT → C → B → A` olur.

Notebook 384 state'in tamamını doğrular. README yalnızca bu sekizini listeler. Özgün girdiler ve saklanan baseline tabloları her işlemde değişmeden kalmalıdır.

## 6. Graph Modelleme Sözleşmesi

Simetrik, negatif olmayan tamsayı maliyet matrisli **complete, undirected** graph: eksik bağlantı, sonsuz maliyet veya disconnected graph yoktur. Matris verildiği haliyle saklanır; adjacency mapping oluşturulmaz.

| Gösterim | Tür | Amaç |
|---|---|---|
| Konum ID'leri | `list[str]` | İndeks sıfır depodur; ATM'ler onaylı sırayla izler |
| Maliyet matrisi | `list[list[int]]` | İki konum arasındaki maliyetin doğrudan lookup'ı |

İndeks eşlemesi:

- Konum indeksi `0` **depo**dur. ATM değildir; bit **tüketmez**.
- ATM indeksi `j` (`0 ≤ j < n`), matris indeksi `j + 1` olan konumdur. ATM `A` için `j = 0`, matris indeksi 1'dir.
- ATM `i` ve `j` arasındaki maliyet `cost_matrix[i + 1][j + 1]` olur. Depo ile ATM `j` arasındaki maliyet `cost_matrix[0][j + 1]` olur.

Gereksinimler:

- Yalnızca depolu girdi (`n = 0`), tek ATM (`n = 1`) ve birden fazla ATM desteklenir.
- Matematiksel uygulamada keyfi ATM sayısı sınırı koymayın. Çalıştırma yalnızca küçük eğitim örnekleri kullanır; notebook'ta **üretim kaynak korumaları yoktur**. Tablo `n` ile üstel büyür.
- Girdileri değiştirmeyin.
- Temel algoritma için graph kütüphanesi kullanmayın.
- Doğrulamayı kısa tutun. Önceki laboratuvarların tüm doğrulama altyapısı yeniden üretilmez.

## 7. Algoritma Seçimi

### Neden bitmask Dynamic Programming?

Her ATM'yi bir kez ziyaret etmek sıranın önemli olduğu anlamına gelir; `n!` sıra vardır. ATM kümesi `S`'yi ziyaret edip ATM `j`'de biten tur, `S` içindeki sıradan bağımsız olarak aynı biçimde uzatılabilir. State bu yüzden yalnızca **küme** `S` ve **son ATM** `j` gerektirir; `n!` sıra `n · 2^(n−1)` ulaşılabilir state'e indirgenir. Bu, **Held-Karp** algoritmasıdır.

### Bitmask gösterimi

ATM başına bir bit; deponun biti yoktur.

| ATM | İndeks `j` | Binary mask | Decimal |
|---|---:|---|---:|
| A | 0 | `000001` | 1 |
| B | 1 | `000010` | 2 |
| C | 2 | `000100` | 4 |
| D | 3 | `001000` | 8 |
| E | 4 | `010000` | 16 |
| F | 5 | `100000` | 32 |

| İşlem | İfade |
|---|---|
| ATM `j`'nin biti (shifting) | `1 << j` |
| Üyelik testi | `(mask >> j) & 1` veya `mask & (1 << j) != 0` |
| ATM ekleme (bitwise OR) | `mask \| (1 << j)` |
| Set olduğu bilinen biti çıkarma | `mask ^ (1 << j)` |
| `n` ATM için full mask | `(1 << n) − 1`; `n = 6` için 63 |
| Boş alt küme | `0` |

`^` ile bit çıkarmak yalnızca bitin set olduğu biliniyorsa geçerlidir.

### Held-Karp sözleşmesi

`dp[mask][j]`, `j`'nin `mask` içinde olduğu durumda **depodan başlayıp tam olarak `mask` içindeki ATM'leri ziyaret ederek ATM `j`'de bitirmenin** minimum taşıma maliyetidir. `mask` içindeki her ATM tam bir kez ziyaret edilir. Bu **kısmi path maliyetidir**; depoya dönüşü içermez ve tam tur maliyeti değildir.

- `n` endpoint sütunlu `2^n` satır ayırın: `n · 2^n` dense state. Her maliyeti `math.inf`, her predecessor'ı `None` ile başlatın. Her satıra kendi bağımsız list'ini verin.
- **Base case:** `dp[1 << j][j] = cost_matrix[0][j + 1]`. Endpoint `j`'si `mask` içinde olmayan state ulaşılamaz kalır. Boş mask'in endpoint'i yoktur.
- **Transition:** en az iki ATM içeren her `mask` ve `mask` içindeki her endpoint `j` için:

  ```text
  previous_mask = mask ^ (1 << j)
  dp[mask][j] = min over i in previous_mask, with a finite dp[previous_mask][i],
                of dp[previous_mask][i] + cost_matrix[i + 1][j + 1]
  ```

- Her transition **daha küçük** alt kümeyi (bir bit eksik) okur; tablo artan mask sırasıyla doldurulabilir.
- State'leri şu deterministik sırayla işleyin: **artan mask, sonra artan endpoint `j`, sonra artan predecessor `i`**. Yalnızca geçerli state'leri işleyin; ulaşılamayan predecessor maliyetlerini atlayın.
- **Strict improvement** kullanın: eşit aday saklanan değeri değiştirmez; bu sıradaki ilk predecessor korunur.
- Kesin tamsayı aritmetiği kullanın. Sonlu maliyetleri `float`'a dönüştürmeyin; keyfi sonlu tamsayılarda `math.isinf` çağırmayın. Yalnızca ulaşılamayan state'ler `math.inf` tutar.
- Farklı alt kümeleri birleştirmeyin; kısmi state'e depoya dönüş maliyetini eklemeyin.
- Tam tabloyu saklayın.
- Yalnızca depolu girdinin ATM'si yoktur; tablosu boştur. Ayrı durum olarak işlenir.

### Nihai seçim

Full mask için son ATM `j` üzerinde tam tur maliyetini minimize edin:

```text
tour_cost(j) = dp[full_mask][j] + cost_matrix[j + 1][0]
```

En düşük toplam maliyeti seçin. Eşit toplam maliyetlerde **en düşük son ATM indeksini** seçin.

### Reconstruction sözleşmesi

- `predecessors[mask][j]` saklayın: `j`'den hemen önce ziyaret edilen ATM'nin indeksi `i`. Predecessor **state** `(mask ^ (1 << j), i)` olur.
- Singleton base state'lerin ve ulaşılamayan state'lerin predecessor'ı `None`'dır.
- Reconstruction, full mask'in seçilen son ATM'sinden başlar. Saklanan predecessor'ı izler, her adımda **tam bir** ATM biti çıkarır ve singleton state'te durur. Toplanan ATM'ler bir kez ileri sıraya ters çevrilir; başa ve sona depo eklenir.
- Savunmacı denetimler bozuk zinciri reddeder: geçersiz mask veya endpoint argümanı, eksik/tamsayı olmayan predecessor, kalan alt kümenin dışındaki predecessor, ulaşılamayan predecessor state'i, predecessor'ı olan singleton state ve endpoint'i mask dışında olan ulaşılabilir state. Her adım bir bit çıkardığından ve predecessor kalan alt kümede olacağından ATM iki kez görünemez. Her ATM'nin tam bir kez görünmesi `check_tour` ve bağımsız doğrulama ile ayrıca denetlenir.
- Denetimler optimality'yi kanıtlamaz. Rota maliyeti ham maliyet matrisinden bağımsız doğrulanır.

Notebook'ta fonksiyon sorumlulukları:

| Fonksiyon | Sorumluluk |
|---|---|
| `validate_tsp_inputs` | Geçersiz konum listesi veya maliyet matrisi için `ValueError` üretir |
| `compute_held_karp_dp` | Dense `dp` ve `predecessors` tablolarını döndürür |
| `select_best_endpoint` | Dönüş maliyetini ekleyerek full-mask satırından `(total_cost, endpoint_index)` döndürür |
| `reconstruct_partial_path` | Bir exact state'in path'ini; ulaşılamayan state için `[]` döndürür |
| `reconstruct_tour` | Son endpoint için kapalı turu döndürür |
| `enumerate_reference_costs`, `direct_cost`, `verify_scenario` | Bağımsız enumeration, ham matris rota maliyeti ve karşılaştırma |

| Girdi | `select_best_endpoint` | `reconstruct_tour` |
|---|---|---|
| Birden fazla ATM | Minimum tur maliyeti ve endpoint'i; burada `(25, 0)` | Rota; burada `["DEPOT", "B", "C", "D", "E", "F", "A", "DEPOT"]` |
| Tek ATM | `(outbound_cost + return_cost, 0)` | `["DEPOT", ATM, "DEPOT"]` |
| Yalnızca depo | `(0, None)` | `["DEPOT"]` |

### Edge case stratejisi

Kısa, yeniden kullanılabilir fixture'lar şunları kapsar:

- Yalnızca depolu girdi, bir ATM ve iki ATM.
- Zero-cost bağlantılar, tüm maliyetleri eşit matris ve birden fazla optimal tur.
- Geçersiz kimlikler, kare olmayan matris, boyutu konum sayısıyla uyuşmayan matris, sıfır olmayan köşegen, asimetrik matris ve negatif/boolean/floating-point/sayısal olmayan maliyetler.
- Bağımsız değiştirilebilir tablo ve predecessor satırları.
- Boş mask davranışı ve mask'e dahil olmayan endpoint.
- Geçersiz predecessor zincirleri.
- Depoya dönüş maliyetinin dahil edilmesi.
- Transition'larda ve nihai seçimde deterministik tie-breaking.
- Girdi ve saklanan tabloların değiştirilmesine karşı koruma.

Temsili fixture verileri yeniden kullanılır. Önceki laboratuvarların tam doğrulama paketleri yeniden üretilmez.

### Bağımsız referans doğrulama stratejisi

Ziyaret sıralarının exhaustive enumeration'ı küçük girdilerde dense tabloyu doğrular.

- 1'den `n`'ye her uzunluk için sıralı ATM prefix'lerini `itertools.permutations` ile enumerate edin.
- Her prefix'in maliyetini doğrudan ham maliyet matrisinden hesaplayın; mask'ini ve son ATM'sini türetin; **her exact (mask, son ATM) state'inin minimum maliyetini** kaydedin.
- Tam uzunluklu permutation'lara depoya dönüş maliyetini ekleyin; global optimumu bulun ve optimal permutation'ları sayın.
- Oracle özel tablo, seçim veya reconstruction fonksiyonlarını çağırmamalıdır.
- Ulaşılamayan state'ler dahil **tam** dense tabloyu karşılaştırın.
- Yeniden kurulan her turu bağımsız doğrulayın: depoda başlayıp biter; her ATM tam bir kez görünür; ham matristen toplanan maliyet raporlanan maliyete eşittir.
- Uygulamanın deterministik sözleşmesinin özellikle sınandığı durumlar dışında, birden fazla optimal tur varsa aynı rotalar **gerekmez**.

Baseline için bu, 720 tam permutation ve 1,956 boş olmayan sıralı prefix demektir. Enumeration küçük girdi oracle'ıdır; üretim algoritması değildir. Algoritmanın kendisinden sonra Bölüm 06'da yer alır.

### Karmaşıklık sözleşmesi

Gösterim: `n`, depo hariç ATM sayısıdır. Sınırlar sabit maliyetli tamsayı aritmetiği, sabit zamanlı list indeksleme ve küçük mask'lerde sabit maliyetli bit işlemleri varsayar.

| Bileşen | Zaman | Alan |
|---|---|---|
| Girdi doğrulama | O((n + 1)²) | Ek O(1) |
| Dense tablo başlatma | O(n · 2^n) | O(n · 2^n) |
| Transition'lar | O(n² · 2^n) | — |
| Predecessor'lar dahil tam Held-Karp | O(n² · 2^n) | Distance ve predecessor'lar için O(n · 2^n) |
| Nihai endpoint seçimi | O(n) | O(1) |
| Kısmi path reconstruction, `L` ATM | O(L + 1) | O(L + 1) çıktı |
| Tam tur reconstruction | O(n + 1) | O(n + 1) çıktı |
| Kimlik–indeks mapping'iyle rota maliyeti (`tour_cost` her çağrıda yeni mapping oluşturur) | O(n + 1) | Mapping için O(n + 1) |
| `check_tour`, `n ≥ 2` | İki sıralama nedeniyle O(n log n) | O(n): bir mapping ve iki sıralı kopya |
| Bir örneğin bağımsız doğrulanması (`verify_scenario`) | Ulaşılabilir kısmi path'ler için O(n² · 2^n), ayrıca endpoint turları için O(n² log n) | Snapshot için O(n · 2^n) |
| Tam ziyaret sıralarının exhaustive enumeration'ı | `n!` sıra; doğrudan maliyet değerlendirmesiyle O(n · n!) | Sıra başına O(n) |
| Bağımsız prefix enumeration | Σₖ P(n, k) prefix, her biri O(k); dolayısıyla Σₖ k · P(n, k) = O(n · n!) | Dense referans tablo O(n · 2^n), ayrıca O(n) iterator ve prefix depolaması (prefix'ler akışla üretilir) |

Notlar:

- Tablo `2^n` satır ve `n` sütun içerir; depolama `O(n)` değil, `O(n · 2^n)` olur.
- Mask'inde `s` ATM bulunan state'in `s − 1` uygun predecessor'ı vardır; toplam uygun transition sayısı `n(n − 1)·2^(n − 2)`, `n = 6` için 480'dir. Yazıldığı haliyle döngüler her geçerli singleton olmayan state'in `n` predecessor indeksinin tamamını sınar: 186 state çarpı 6 indeks, `n = 6` için 1,116 indeks testi. İkisi de koddan çıkan sayılardır; ölçülmüş yineleme sayıları değildir.
- Sonlu maliyetli complete graph'ta `n ≥ 1` için ulaşılabilir state sayısı `n · 2^(n − 1)` olur; çünkü `j` içeren `2^(n − 1)` alt kümenin her biri `j`'de ulaşılabilirdir. `n = 6` için 384'ün 192'sidir. Yalnızca depolu girdinin ATM state'i yoktur; ayrı edge case'tir.
- **Üstel büyüme.** Eklenen her ATM alt küme sayısını ikiye katlar. `n · 2^n` değerleri `n = 6` için 384, `n = 10` için 10,240, `n = 20` için 20,971,520'dir. Exhaustive enumeration daha hızlı büyür: `n!`, `n = 6` için 720, `n = 10` için 3,628,800'dür.
- **Üstel, pseudo-polynomial değil.** Büyüme ATM sayısından kaynaklanır. Sınırda sayısal bütçe yoktur; tamsayı maliyet değerleri yalnızca toplanan sayıların boyutunu etkiler. LAB 07 ve LAB 08'in bütçeye dayalı büyümesinden farklıdır.
- State sayısı ayrılan girdilerin teorik sayısıdır. Python nesnelerinin boyutu modelde olmadığından ölçülmüş bellek tüketimi **değildir**. Ampirik performans veya bellek benchmark'ı yapılmaz.
- Oracle, notebook assertion'ları ve grafik algoritma sınırlarına dahil değildir.

## 8. Notebook Yapısı

| Bölüm | Konu |
|---|---|
| 00 | Öğrenme Hedefleri ve İş Problemi |
| 01 | Sentetik ATM Taşıma Veri Kümesi |
| 02 | Bitmask State Modelleme |
| 03 | Held-Karp Dynamic Programming |
| 04 | Optimal Tur Seçimi ve Reconstruction |
| 05 | Turun Yorumlanması ve Görselleştirilmesi |
| 06 | Bağımsız Doğruluk Doğrulaması |
| 07 | Karmaşıklık ve Üstel State Space Büyümesi |
| 08 | Mühendislik Kararı |

Notebook yolu: `labs/lab09/lab09_atm_cash_replenishment.ipynb`.

Hedef boyut: toplam 30 hücre, yaklaşık 15 Markdown ve 15 kod hücresi; **maksimum 35 hücre**. Notebook üç kısa yalnızca Markdown öğrenci alıştırması ve optimize turun bir statik görselleştirmesini içerir. Maliyetler triangle inequality'yi ihlal ettiğinden harita mesafeleri değildir; grafik harita değil şematik yerleşimdir. Notebook tamamlanmış sınıf materyali olarak okunmalı; geliştirme aşaması ifadeleri **içermemelidir**.

**Kod bütçesi (özgün planlama hedefleri; ölçüm değildir).** Gerçek bütçe geçmişi ve son satır sayısı aşağıdaki "Nihai notebook ve kod bütçesi" bölümünde belgelenmiştir. Satırlar fiziksel kaynak satırlarıdır; yorumlar ve boş satırlar sayılır. Temel algoritma ve oracle, destekleyici doğrulama kodundan ayrı bütçelendirilir.

| Aşama | Temel / oracle | Destek ve doğrulama | Toplam |
|---|---:|---:|---:|
| 02 | 55 | 165 | 220 |
| 03 | 40 | 85 | 125 |
| 04 | 70 | 70 | 140 |
| 05 | 35 | 75 | 110 |
| 06 | 0 | 35 | 35 |
| **Planlanan toplam** | 200 | 430 | **630** |

- Özgün kod hedefi 550–650 satırdır. Planlanan toplam 630 satırdır.
- Genel planlama üst sınırı 750 satırdır; **120 satır rezervdir**. Rezerv kapasite otomatik kullanılmaz.
- Kod hücrelerini tercihen 60 satır altında tutun; 80 satır üzerindekileri bildirin.
- Temel algoritmayı kısa tutun. Fixture ve doğrulama altyapısı hazırlanmış sınıf gösterimidir.
- Okunabilirlik satır sınırını tutturmaktan önceliklidir. Bütçeye uymak için sıkıştırılmış biçimlendirme kabul edilmez.
- **Bütçe kontrolü.** Aşama notebook'u değiştirmeden önce aday kod repository dışında hazırlanır ve fiziksel satırları sayılır. Aşama bütçesi aşılırsa repository değiştirilmeden durulur ve onay istenir.

### Nihai notebook ve kod bütçesi

Tamamlanmış notebook **30 hücre** içerir: 15 Markdown ve 15 kod hücresi; 35 maksimumunun içindedir. Üç yalnızca Markdown öğrenci alıştırması (Bölüm 03, 04, 05) ve bir statik şematik görselleştirme (Bölüm 05) içerir.

**Özgün 550–650 satırlık kod hedefine ulaşılamadı.** Notebook yorum ve boş satırlar dahil **684 fiziksel kod satırı** içerir. Aşama 04 ve 05 notebook'u değiştirmeden durdu, gereken istisnayı bildirdi ve yalnızca onaydan sonra devam etti. Onaylı istisnalar aşağıdadır. Özgün hedefi karşılamazlar; 750 satırlık planlama üst sınırında kalan gerçek bütçeyi belgelerler.

| Aşama | Açıklama | Planlanan | Onaylı | Gerçek | Temel / oracle | Destek |
|---|---|---:|---:|---:|---:|---:|
| 02 | Veri kümesi, doğrulama, bitmask modelleme | 220 | 220 | 220 | 40 | 180 |
| 03 | Held-Karp dynamic programming | 125 | 125 | 112 | 31 | 81 |
| 04 | Seçim, reconstruction, görselleştirme | 140 | 186 | 185 | 73 | 112 |
| 05 | Bağımsız doğrulama | 110 | 133 | 133 | 33 | 100 |
| 06 | Son kontrol noktası | 35 | 35 | 34 | 0 | 34 |
| **Toplam** | | **630** | | **684** | **177** | **507** |

- Özgün hedef 550–650, öngörülen dağılım 630, genel planlama üst sınırı 750 satırdı; **120 satır** rezerv kalıyordu. Gerçek toplam bunun 54'ünü kullanır. **66 satır** tahsis edilmemiştir. Rezerv kapasite otomatik kullanılmadı.
- Notebook sırasıyla kod hücresi başına gerçek fiziksel kod satırları 26, 35, 27, 72, 60, 31, 41, 40, 73, 82, 30, 33, 76, 24 ve 34'tür.
- Yalnızca Hücre 17 (baseline sonuçları, fixture'lar ve savunmacı denetimler) 82 satırla 80'i aşar. Onaylı öğretim yoğunluğu istisnasıdır; canlı kodlama bileşeni değil, hazırlanmış gösterimdir. 72 (ground truth), 73 (seçim ve reconstruction) ve 76 (bağımsız doğrulama) satırlık hücreler tercih edilen 60'ı aşar.

### Notebook'u çalıştırma

Proje ortamı kuruluyken (`uv sync`) notebook'u repository kökünden çalıştırın:

```text
uv run jupyter lab labs/lab09/lab09_atm_cash_replenishment.ipynb
```

Repository'yi değiştirmeden temiz kernel'den çalıştırmak için lock dosyasının güncel olduğunu denetleyin ve çalıştırılmış kopyayı repository dışına yazın:

```text
uv lock --check
uv run --locked --no-sync jupyter nbconvert --to notebook --execute labs/lab09/lab09_atm_cash_replenishment.ipynb --output lab09_final_verified.ipynb --output-dir <a temporary directory outside the repository>
```

Hücreleri yukarıdan aşağıya çalıştırın ("Restart & Run All"); sonraki hücreler önceki değişkenleri yeniden kullanır. Commit edilmiş notebook'un çıktıları temiz tutulur.

## 9. Kapsam Sınırları

- Eğitmen eşliğinde ~30 dakikalık uygulama; planlanan üst sınır 40 dakika (yalnızca hedef süreler; doğrulanmamıştır).
- Katılımcılardan tüm kodu sıfırdan yazmaları beklenmez.
- Küçük statik sentetik veri kümesi (bir depo, altı ATM), ayrıca edge case'ler için küçük fixture'lar.
- Üç kısa yalnızca Markdown öğrenci alıştırması ve bir statik görselleştirme.
- Temel assertion tabanlı doğruluk doğrulaması ve kısa karmaşıklık analizi.
- Temiz kernel'den bağımsız çalışma; önceki LAB'lara bağımlılık yoktur.
- Yeni bağımlılık, mimari, design pattern veya class hiyerarşisi yoktur.
- Tek araç, tek depo ve ATM başına tek ziyaret.

### Öğretim tasarımı değerlendirmesi

30 ve 40 dakikalık süreler planlama hedefidir. **Sınıf süresi ölçülmemiştir.**

- **En büyük kod hücreleri:** Hücre 17 (82 satır, onaylı istisna), Hücre 23 (76), Hücre 16 (73), Hücre 7 (72). Dördü de 60 satırı aşar. Hazır materyaldir veya birden fazla fonksiyon içerir.
- **Canlı veya rehberli kodlama.** Bitmask üyeliği ve alt kümeden çıkarma (Hücre 5), `compute_held_karp_dp` (Hücre 10, 31 satır), `select_best_endpoint` (Hücre 16'nın ilk fonksiyonu) ve `reconstruct_partial_path` merkezindeki predecessor traversal.
- **Hazırlanmış gösterimler.** Girdi doğrulama, ground truth sabitleri, fixture altyapısı, savunmacı reconstruction denetimleri, `check_tour`, şematik görselleştirme, bağımsız permutation oracle, bağımsız doğrulama ve son kontrol noktası.
- **Sınıf darboğazları.** Hücre 16 üç fonksiyon içerir. Hücre 17 ve 23 yoğundur; yazılmak yerine gösterilmelidir. Bölüm 02 ve 03'ün state tanımı ve recurrence'ı en fazla yeni fikri taşır.
- **Bilişsel yük.** Bitmask'e yeni başlayanlar shifts, üyelik testleri, OR, XOR ve AND-NOT ile aynı anda karşılaşır; XOR biti tersine çevirirken AND-NOT yalnızca temizler. Bölüm 02'nin mask tablosu ve Alıştırma 1 bunu destekler.
- **Algoritma neden doğrulamadan ayrılır?** Öğrenme hedefi recurrence ve reconstruction'dır. Doğrulama altyapısı sonuca güven kazandırır; ancak onu yazmak algoritmanın gerektirdiği zamanı tüketir. Notebook bu yüzden algoritma hücrelerini kısa tutar ve altyapıyı hazır materyal olarak sunar.

## 10. Kapsam Dışı

- Gerçek ATM verileri veya konumları
- Gerçek nakit ikmal operasyonları
- Vehicle Routing Problem uygulaması
- Birden fazla araç veya depo
- Araç kapasitesi
- Nakit talebi optimizasyonu
- Zaman pencereleri
- Gerçek güvenlik kısıtları
- Asimetrik taşıma maliyetleri
- Eksik bağlantılar
- Negatif maliyetler
- Greedy algoritma uygulaması
- Genetic algorithms
- Ant colony optimization
- Branch and bound
- Approximation algorithms
- Harici yönlendirme API'leri
- Gerçek haritalar
- Üretim benchmarking'i
- Ek bağımlılıklar

## 11. Kabul Kriterleri

Sonlu tamsayı maliyetler kesin karşılaştırılır. Ulaşılamayan state'ler tutarlı `math.inf` kullanır. Kriterler tamamlanmış notebook üzerinden değerlendirildi. Sonuçlar tablonun ardından listelenmiştir.

| # | Kriter | Doğrulama yöntemi |
|---|---|---|
| AC-1 | Geçersiz kimlik ve matris girdileri `ValueError` üretir | Boş veya list olmayan konum listesi, `DEPOT` dışı ilk konum, boş/yinelenen/string olmayan kimlikler, list olmayan veya kare olmayan matris, konumlarla uyuşmayan matris boyutu, sıfır olmayan köşegen, asimetrik matris, negatif/boolean/floating-point/sayısal olmayan maliyetler için `ValueError` assertion'ı |
| AC-2 | Yapısal veri kümesi ground truth'u onaylı değerlerle eşleşir | 7 konum, 6 ATM, tek depo, 7 × 7 matris, 21 undirected bağlantı, 42 köşegen dışı girdi, benzersiz edge maliyeti toplamı 126 ve matris toplamı 252 için assertion |
| AC-3 | ATM indeksi ve bitmask eşlemeleri deterministiktir | 1, 2, 4, 8, 16, 32 mask'leri, full mask 63, ATM indeksi `j` için matris indeksi `j + 1` ve deponun bitsizliği için assertion |
| AC-4 | Dense tablo başlatma, singleton base state'ler ve değiştirilebilir satır bağımsızlığı doğrudur | 6 sütunlu 64 satır, base state'ler dışında `math.inf` ve `None`, `cost_matrix[0][j + 1]` base maliyetleri, endpoint'siz boş mask ve satırlar arasında paylaşılmayan list için assertion |
| AC-5 | Her transition tam bir endpoint biti çıkarıp geçerli daha küçük alt kümeyi okur | Doldurulan her state'te saklanan predecessor'ın `mask ^ (1 << j)` içinde ve predecessor state'inin ulaşılabilir olması; boş mask ve mask dışındaki endpoint fixture'ları için assertion |
| AC-6 | Tüm baseline exact subset-and-endpoint state maliyetleri bağımsız oracle ile eşleşir | Listelenen sekiz state dahil 384 state'in kesin karşılaştırılması (192 ulaşılabilir, 192 ulaşılamayan, alt küme boyutu başına `[6, 30, 60, 60, 30, 6]`) |
| AC-7 | Nihai endpoint maliyetleri ve optimal tur maliyeti ground truth ile eşleşir | Altı kısmi maliyetin, altı dönüş maliyetinin, altı toplamın ve optimum 25'in kesin karşılaştırılması |
| AC-8 | Yeniden kurulan turlar `DEPOT`'ta başlayıp biter, her ATM'yi tam bir kez ziyaret eder ve bağımsız maliyetlerle eşleşir | Baseline ve fixture'larda uç noktalar, her ATM'nin bir kez görünmesi ve ham matristen toplanan maliyetin raporlanan maliyete eşitliği için assertion |
| AC-9 | Yalnızca depolu ve tek ATM'li edge case'ler doğrudur | `(0, ["DEPOT"])` ve `(outbound + return, ["DEPOT", ATM, "DEPOT"])` için assertion |
| AC-10 | Eşit maliyetli transition'lar ve nihai endpoint seçimi deterministiktir | `dp[7][0]` predecessor'ı `B`, `A` ve `B` eşitliğinde seçilen endpoint `A` ve `DEPOT → B → C → D → E → F → A → DEPOT` seçilmiş turu için assertion |
| AC-11 | Zero-cost edge'ler ve birden fazla optimal tur doğru işlenir | Zero-cost bağlantılı, tüm maliyetleri eşit ve birden fazla optimal turlu fixture'lar ile baseline'ın iki optimal permutation'ı için assertion |
| AC-12 | Bağımsız permutation enumeration exact state'leri ve tam optimumu doğrular | Baseline ve fixture'larda tam dense tabloyu enumeration ile karşılaştırma (baseline'da 720 permutation ve 1,956 prefix), optimum 25 ve 2 optimal permutation sayısı |
| AC-13 | Ham girdiler ve saklanan baseline tabloları değişmez | Her işlemden önceki ve sonraki deep copy'leri karşılaştırma |
| AC-14 | Notebook temiz kernel'den bağımsız çalışır | Önceki notebook'lardan import olmadan `jupyter nbconvert --execute` ile temiz kernel'de çalıştırma |
| AC-15 | Notebook onaylı öğretim kapsamına, hücre sayısına ve kod bütçesine uyar | Bölüm 8 hedefleri içinde hücre sayısı, üç alıştırma, bir görselleştirme, Bölüm 8'in onaylı bütçesi içinde kod satırları ve Bölüm 10 öğelerinin bulunmaması |

### Nihai doğrulama sonuçları

Her kriter tamamlanmış notebook üzerinden Restart & Run All eşdeğerleriyle (temiz namespace ve temiz kernel) değerlendirildi. Kanıt, bunu sağlayan notebook hücresini belirtir (hücreler 0'dan numaralanır).

| # | Durum | Kanıt |
|---|---|---|
| AC-1 | PASS | Hücre 8 ve 13: 19 geçersiz girdi beklenen mesajla `ValueError` üretti; bunların 5'i `compute_held_karp_dp` tarafından da reddedildi |
| AC-2 | PASS | Hücre 7 ve 29: 7 konum, 6 ATM, 7 × 7 matris, 21 bağlantı, 42 girdi, 126 ve 252 toplamları |
| AC-3 | PASS | Hücre 5: 1, 2, 4, 8, 16, 32 mask'leri, full mask 63, depo için bit olmadan ATM–indeks eşlemesi |
| AC-4 | PASS | Hücre 12 ve 13: 6 girdili 64 satır, tümü `math.inf` ve `None` olan boş mask, base maliyetleri, ulaşılamayan state'ler ve paylaşılmayan satır list'leri |
| AC-5 | PASS | Hücre 12 ve 17: her ulaşılabilir predecessor `mask ^ (1 << j)` içinde olup maliyeti gerçekleştirir; ayrıca boş mask ve eksik endpoint state'leri ve reddedilen bozuk zincirler |
| AC-6 | PASS | Hücre 23: listelenen sekiz state dahil 384 state'in tamamı enumeration'a eşit (192 ulaşılabilir, 192 ulaşılamayan, boyut başına `[6, 30, 60, 60, 30, 6]`) |
| AC-7 | PASS | Hücre 17, 23 ve 29: altı kısmi, dönüş ve toplam maliyet; optimum 25 |
| AC-8 | PASS | Hücre 17 ve 23: baseline ve fixture'lar için uç noktalar, her ATM bir kez ve ham matristen bağımsız toplanan maliyetler |
| AC-9 | PASS | Hücre 17 ve 24: yalnızca depo `(0, None)` ve `["DEPOT"]` verir; tek ATM 8 maliyet ve `["DEPOT", "A", "DEPOT"]` verir |
| AC-10 | PASS | Hücre 12, 17 ve 23: `dp[7][0]` predecessor'ı `B`, eşitlikte endpoint `A` ve seçilmiş tur |
| AC-11 | PASS | Hücre 13, 17, 24 ve 29: zero-cost fixture'lar, 6 optimal permutation'lı tümü eşit fixture ve baseline'ın 2 optimal permutation'ı |
| AC-12 | PASS | Hücre 22–24: 8 enumeration çalışması, 442 exact-state karşılaştırması ve baseline 1,956 ve 720 sayıları |
| AC-13 | PASS | Hücre 8, 12, 13, 17, 23, 24 ve 29: denetim öncesi alınan girdilerin, baseline tablolarının ve fixture'ların deep-copy snapshot'ları |
| AC-14 | PASS | Önceki notebook'lardan import olmadan temiz kernel'den doğrudan ve `uv run --locked --no-sync` üzerinden `jupyter nbconvert --execute` |
| AC-15 | Onaylı istisnalarla PASS | 30 hücre (15 Markdown, 15 kod), üç alıştırma, bir şematik görselleştirme; Bölüm 10 öğeleri uygulanmadı. Kod bütçesi 684 satır. Özgün 550–650 hedefine ulaşılamadı |

**Bağımsız doğrulama metrikleri.** Bunlar farklı sayılardır; tek test toplamında birleştirilmemelidir.

| Metrik | Baseline | Fixture'lar | Birleşik |
|---|---:|---:|---:|
| Oracle çalışmaları | 1 | 7 | 8 |
| Dense exact-state karşılaştırmaları | 384 | 58 | 442 |
| Ulaşılabilir state'ler | 192 | 29 | 221 |
| Ulaşılamayan state'ler | 192 | 29 | 221 |
| Bağımsız doğrulanan kısmi path'ler | 192 | 29 | 221 |
| ATM endpoint tur karşılaştırmaları | 6 | 12 | 18 |
| Enumerate edilen sıralı prefix'ler | 1,956 | 32 | 1,988 |
| Enumerate edilen tam permutation'lar | 720 | 16 | 736 |
| Nihai optimum karşılaştırmaları | 1 | 7 | 8 |

Her ulaşılabilir state denetlendiğinden doğrulanan kısmi path sayısı ulaşılabilir state sayısına eşittir. Tam permutation'lar tam uzunluklu prefix'lerdir; iki enumeration sayısı örtüşür. Yalnızca depolu fixture'ın endpoint state'i yoktur; ancak bir tam permutation'ı (boş ziyaret dizisi) vardır.

AC-15 ayrıca belgelenmiştir: kod bütçesi Bölüm 8'de "Nihai notebook ve kod bütçesi" altında listelenen onaylı aşama istisnalarıyla özgün planı aşar. Şematik şekil PNG olarak incelendi. Notebook'un JupyterLab veya dışa aktarılan HTML görünümü ve matematiksel gösterimin görünümü **incelenmedi**.

## 12. Geliştirme Yol Haritası

| Aşama | Açıklama | Durum |
|---|---|---|
| Aşama 01 | İş Problemi ve Kapsam | Tamamlandı |
| Aşama 02 | Sentetik Veri Kümesi ve Bitmask Modelleme | Tamamlandı |
| Aşama 03 | Held-Karp Dynamic Programming | Tamamlandı |
| Aşama 04 | Optimal Tur Seçimi, Reconstruction ve Görselleştirme | Tamamlandı |
| Aşama 05 | Bağımsız Doğruluk Doğrulaması ve Karmaşıklık | Tamamlandı |
| Aşama 06 | Mühendislik Kararı ve Nihai Doğrulama | Tamamlandı |

Sonraki aşama başlamadan önce her aşama onay gerektirir.

## 13. Beklenen Öğrenme Çıktıları

Katılımcılar:

- Baseline'daki 31 ve 25 karşılaştırmasıyla nearest-neighbor kuralının minimum maliyetli turu neden kaçırabildiğini açıklayabilir.
- ATM kümesini bitmask ile gösterip shifts, üyelik testleri, OR ve bit çıkarmayı doğru kullanabilir.
- `dp[mask][j]`'yi kısmi path maliyeti olarak tanımlayıp deponun neden bit tüketmediğini açıklayabilir.
- Base case, daha küçük alt küme okumaları ve strict improvement dahil Held-Karp recurrence'ını yazıp izleyebilir.
- Nihai seçimde depoya dönüş maliyetini ekleyip bunun neden kısmi state'e dahil olmadığını açıklayabilir.
- Her adımda bir bit çıkararak predecessor indeksleriyle turu yeniden kurup her ATM'nin tam bir kez göründüğünü doğrulayabilir.
- Transition'ların ve nihai endpoint seçiminin deterministik tie-breaking'ini ve bunun neden leksikografik olarak en küçük rotayı garanti etmediğini açıklayabilir.
- Yalnızca depolu ve tek ATM'li girdileri işleyebilir.
- Ulaşılamayan state'ler dahil dense tabloyu bağımsız permutation enumeration ile doğrulayabilir.
- `O(n² · 2^n)` zaman ve `O(n · 2^n)` depolama dahil her aşamanın karmaşıklığını belirtip exhaustive enumeration'ın `n!` büyümesiyle karşılaştırabilir.
- Modelin neden basitleştirilmiş TSP olduğunu ve hangi gerçek VRP kısıtlarının dışarıda kaldığını açıklayabilir.
- Sonuçları gerçek taşıma maliyeti değil, sentetik eğitim değerleri olarak ele alabilir.

