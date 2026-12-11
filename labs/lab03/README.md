# LAB 03 — Yatırım Bütçesi Dağılımı

## 1. Genel Bakış

| Öğe | Değer |
|---|---|
| Lab | 03 |
| Başlık | Yatırım Bütçesi Dağılımı |
| Oturum | Gün 01 — Oturum 03 |
| Konu | Dynamic Programming Temelleri |
| Dil | Python 3.12 |
| Biçim | Jupyter Notebook, eğitmen eşliğinde |
| Notebook | `labs/lab03/lab03_dynamic_programming.ipynb` |
| Hedef Uygulama Süresi | ~30 dakika (90 dakikalık bir oturum içinde); gerçek bir sınıfta henüz doğrulanmadı |
| Veri | Tamamen sentetik |

Bu lab, bir bankanın teknoloji yatırımı seçimini bir 0/1 Knapsack problemi olarak modeller ve
hem top-down memoization hem de bottom-up tabulation kullanarak Dynamic Programming (DP) ile çözer.

Bu lab, LAB 01 ve LAB 02'den bağımsızdır. Bir eğitim alıştırmasıdır; finansal yatırım tavsiyesi,
portföy optimizasyonu veya üretim ortamına yönelik bir yatırım yönetim sistemi değildir.

## 2. İş Problemi

Bir bankanın teknoloji yatırım projeleri için sınırlı bir bütçesi vardır. Toplam bütçeyi aşmadan
en yüksek toplam stratejik faydayı sağlayan projeleri seçmek istemektedir.

Bu lab aşağıdaki soruları yanıtlar:

- Sınırlı bir bütçeyle hangi projeler seçilmelidir?
- Ulaşılabilecek en yüksek fayda nedir?
- Bütçenin ne kadarı kullanılır?
- Bütçenin ne kadarı kullanılmadan kalır?
- Bütçe değiştiğinde optimal proje seçimi nasıl değişir?
- Yerel olarak cazip görünen bir yatırım kararı neden global olarak optimal bir sonuç üretmeyebilir?
- Memoization ve tabulation aynı optimizasyon problemini nasıl çözebilir?

Fayda puanları, toplanabilir ve karşılaştırılabilir fayda değerleri olarak ele alınır.

## 3. Öğrenme Hedefleri

Bu lab sonrasında katılımcılar şunları yapabilir:

- Overlapping subproblems ve optimal substructure kavramlarını açıklamak.
- Bir DP state'i, base case'leri ve state transition'ı tanımlamak.
- Top-down memoization (`functools.lru_cache`) uygulamak.
- İki boyutlu bir tabloyla bottom-up tabulation uygulamak.
- 0/1 Knapsack problemini modellemek ve çözmek.
- Seçilen projeleri DP tablosundan yeniden oluşturmak.
- O(nB)'nin pseudo-polynomial niteliği dahil zaman ve alan karmaşıklığını belirtmek.
- DP yaklaşımları arasında seçim yapmak ve bir greedy heuristic'in neden başarısız olabileceğini açıklamak.

## 4. Ön Koşullar

- Python temelleri: fonksiyonlar, listeler, sözlükler, tuple'lar, recursion.
- Temel recursion ve caching kavramları.
- Ortam: `pyproject.toml` içinde zaten tanımlanmış Python 3.12 ve JupyterLab.
- Bağımlılık değişikliği gerekmez.

## 5. Sentetik Veri Kümesi Sözleşmesi

Başlangıç bütçe kapasitesi: **10** bütçe birimi.

| Proje ID | Proje Adı | Maliyet | Fayda |
|---|---|---:|---:|
| P01 | Dolandırıcılık Tespit Sistemi | 4 | 7 |
| P02 | Dijital Bankacılık Platformu | 6 | 10 |
| P03 | Siber Güvenlik Altyapısı | 5 | 8 |
| P04 | Düzenleyici Raporlama Otomasyonu | 3 | 5 |
| P05 | Müşteri Analitiği Platformu | 2 | 4 |
| P06 | Veri Ambarı Modernizasyonu | 7 | 11 |

Proje kaydı alanları: `project_id`, `project_name`, `cost`, `benefit`.

Veri kısıtları:

- Proje tanımlayıcıları benzersizdir.
- Maliyetler kesinlikle pozitif tam sayılardır.
- Faydalar negatif olmayan tam sayılardır.
- Bütçe kapasitesi negatif olmayan bir tam sayıdır.
- Boolean değerler tam sayı maliyet, fayda veya bütçe değeri olarak kabul edilmez.
- Parasal maliyetler ayrık bütçe birimlerine sadeleştirilmiştir.
- Her proje en fazla bir kez seçilir ve kısmen seçilemez.
- Projeler bağımsızdır, faydalar toplanabilir ve zorunlu proje veya
  bağımlılık yoktur.
- Proje tanımlayıcıları ve adları boş olmayan ve yalnızca boşluk içermeyen string'lerdir; tanımlayıcılar büyük/küçük harfe duyarlıdır. Ek kayıt alanları yok sayılır ve `projects` bir liste olmalıdır.
- Geçersiz girdi `ValueError` oluşturur.
- Projeler yukarıdaki veri kümesi sırasıyla işlenir.

## 6. Matematiksel Model

**Amaç:** kullanılabilir bütçe kısıtı altında seçilen projelerin toplam faydasını en yüksek düzeye çıkarmak.

**Karar değişkeni:** her proje için ikili bir karar vardır: seçilir veya seçilmez.

**Bütçe kısıtı:** seçilen projelerin toplam maliyeti bütçeyi aşmamalıdır.

**State:** `DP(i, b)`, ilk `i` proje kullanılarak `b` bütçe kapasitesiyle
ulaşılabilecek en yüksek faydadır.

**Base case'ler:**

- `DP(0, b) = 0` (proje yok).
- `DP(i, 0) = 0` (bütçe yok; her maliyet kesinlikle pozitif olduğu için geçerlidir).

Maliyeti `c_i`, faydası `v_i` olan `i` projesi için **transition**:

- `c_i > b` ise: `DP(i, b) = DP(i-1, b)` (proje dışarıda bırakılır).
- Aksi halde: `DP(i, b) = max( DP(i-1, b), v_i + DP(i-1, b - c_i) )`.

Her iki alternatif de ilk `i-1` projeye geçer; dolayısıyla bir proje asla iki kez seçilemez.

`B` bütçesi için yanıt `DP(n, B)` olur.

## 7. Algoritma Seçimi

| Yaklaşım | Açıklama |
|---|---|
| Top-down memoization | `knapsack_top_down(projects, budget, *, show_cache_info=False) -> int`. `DP(i, b)` değerini recursive olarak hesaplar; iç içe bir fonksiyon üzerinde `functools.lru_cache` ile önbelleğe alır (her çağrıda yeni önbellek). Her state bir kez hesaplanır. Yalnızca en yüksek faydayı döndürür; isteğe bağlı bayrak önbellek istatistiklerini yazdırır. |
| Bottom-up tabulation | `knapsack_bottom_up(projects, budget) -> tuple[int, list[list[int]]]`. Açık base case'ler ve deterministik bir transition ile `(n + 1) × (budget + 1)` boyutlu tabloyu iteratif olarak hesaplar. En yüksek faydayı ve tabloyu döndürür. |
| Çözümün yeniden oluşturulması | `reconstruct_selected_projects(projects, budget, dp_table) -> list[str]`. Ayrı bir optimizasyon algoritması değildir: seçilen proje tanımlayıcılarını elde etmek için bottom-up tablosunda ilerleyen bir yordamdır. |
| Exhaustive referans | `exhaustive_knapsack_reference(projects, budget) -> tuple[int, list[str]]`. Tam sayı bitmask ile alt kümeleri enumerate eder; yalnızca küçük veri kümesinde bağımsız bir doğrulama oracle'ı olarak kullanılır. |

**Yeniden oluşturmanın ön koşulları:** projeler ve bütçe girdi sözleşmesini karşılamalı; `dp_table`,
aynı projeler, sıra ve bütçe için `knapsack_bottom_up` tarafından üretilmiş olmalı ve
değiştirilmemiş olmalıdır. Fonksiyon her recurrence değerini değil, yalnızca tablo boyutlarını
kontrol eder (aksi halde `ValueError`).

**Yeniden oluşturmada tie-breaking kuralı:** mevcut projeyi dahil etmek ve dışarıda bırakmak aynı
optimal faydayı ürettiğinde, mevcut projeyi *dışarıda bırakmayı* tercih edin. Projeler veri kümesi sırasını izler.
Bu kural yalnızca seçilen çözümü deterministik yapar. En düşük toplam maliyeti veya
en az proje sayısını garanti etmez.

**Greedy yaklaşımın sınırlaması (öğretici karşı örnek).** Fayda/maliyet oranına göre (azalan sırada) seçim yapıp
artık bütçeye sığmayan projeleri atlamak, bütçe 10 için P05, P01 ve P04'ü seçer: maliyet 9, fayda 16.
DP optimumu 17'dir. Yerel olarak cazip bir seçim, global olarak optimal bir sonucu garanti etmez.
Greedy yalnızca karşı örnek olarak gösterilir; lab'ın temel akışında uygulanan bir algoritma değildir.

**Karmaşıklık sözleşmesi.** Gösterim: `n` proje sayısı, `B` ise tam sayı bütçe kapasitesidir.

| Bileşen | Zaman | Alan |
|---|---|---|
| Top-down memoization | En kötü durumda O(nB) (gerçekte hesaplanan S state için O(S); en fazla (n + 1)(B + 1)) | En kötü durumda O(nB) memo depolaması, ayrıca O(n) recursion stack |
| Bottom-up tabulation | O(nB) transition; tablo başlatma O((n + 1)(B + 1)) | O((n + 1)(B + 1)) tablo |
| Çözümün yeniden oluşturulması | DP tablosunu oluşturma maliyeti hariç O(n) | O(n) seçilen proje çıktısı |
| Exhaustive referans | O(n · 2^n) | O(n) |

Girdi doğrulaması her public çağrıya O(n) ekler.

O(nB) **pseudo-polynomial**'dır: `B`'nin ikili gösteriminin uzunluğuna değil, sayısal
büyüklüğüne bağlıdır; dolayısıyla girdi boyutuna göre polynomial-time garantisi değildir.

## 8. Notebook Yapısı

| Bölüm | Konu |
|---|---|
| 00 | Öğrenme Hedefleri ve İş Problemi |
| 01 | Sentetik Yatırım Veri Kümesi |
| 02 | Dynamic Programming State ve Transition |
| 03 | Top-Down Memoization |
| 04 | Bottom-Up Tabulation |
| 05 | Optimal Proje Seçiminin Yeniden Oluşturulması |
| 06 | Doğruluk ve Edge Case Testleri |
| 07 | Karmaşıklık ve Algoritma Karşılaştırması |
| 08 | Mühendislik Kararı |

Hedef boyut: toplam 25–35 hücre; yaklaşık 15–20'si çalıştırılabilir kod hücresi. Son notebook
33 hücre (16 Markdown, 17 kod) ve üç kısa öğrenci alıştırması içerir. Bölüm 06,
bağımsız exhaustive referans kontrolünü ve belirli edge case fixture'larını içerir.

### Notebook'u çalıştırma

Proje ortamı kurulu olarak (`uv sync`), repository kök dizininden:

```text
uv run jupyter lab labs/lab03/lab03_dynamic_programming.ipynb
```

Hücreleri yukarıdan aşağıya çalıştırın ("Restart & Run All"); sonraki hücreler önceki değişkenleri yeniden kullanır.
Headless çalıştırma için:

```text
uv run jupyter nbconvert --to notebook --execute labs/lab03/lab03_dynamic_programming.ipynb --output-dir <directory outside the repository>
```

Commit edilmiş notebook'un çıktıları temiz tutulur.

### Beklenen ground truth (uygulamadan bağımsız)

10 bütçe kapasitesi için:

- En yüksek fayda: **17**; seçilen toplam maliyet: **10**; kullanılmayan bütçe: **0**.
- En az iki optimal kombinasyon vardır:
  - P01 + P02: maliyet 10, fayda 17.
  - P03 + P04 + P05: maliyet 10, fayda 17.
- Tie-breaking kuralı ve veri kümesi sırasıyla yeniden oluşturulan çözüm **P01 ve P02** olur.
- Top-down ve bottom-up aynı optimal amaç değerini döndürmelidir. Farklı optimal
  kombinasyonlar bulunabileceği için optimalite kontrollerinde tek bir beklenen kombinasyon varsayılmaz.

## 9. Kapsam Kısıtları

- Eğitmen eşliğinde ~30 dakikalık rehberli uygulama (yalnızca hedef süre).
- Katılımcıların tüm kodu sıfırdan yazması beklenmez.
- Küçük, statik, sentetik veri kümesi (6 proje).
- İki veya üç kısa öğrenci alıştırması.
- Temel assertion tabanlı doğruluk doğrulaması.
- Benchmarking olmadan kısa karmaşıklık analizi.
- Temiz bir kernel'dan bağımsız çalıştırma.
- Yeni bağımlılık, yeni mimari, design pattern veya sınıf hiyerarşisi yoktur.

## 10. Kapsam Dışı

- Fractional Knapsack
- Unbounded Knapsack
- Multi-dimensional Knapsack
- Proje bağımlılığı optimizasyonu
- Portföy risk modellemesi
- Gerçek finansal yatırım optimizasyonu
- Linear Programming
- Integer Linear Programming solver'ları
- Dynamic Programming framework geliştirme
- Kapsamlı performans benchmark'ları
- Memory profiling
- Hipotez değerlendirme framework'leri
- Büyük ölçekli sentetik veri üretimi
- Dağıtık optimizasyon
- API geliştirme
- Veritabanı entegrasyonu
- Yeni bağımlılıklar
- Docker altyapısında değişiklikler
- Tek boyutlu alan optimizasyonu (temel uygulamanın parçası değildir)

## 11. Kabul Kriterleri

| # | Kriter | Doğrulama yöntemi |
|---|---|---|
| AC-1 | Veri kümesi doğrulaması geçersiz proje kayıtlarını ve bütçeleri reddeder | Yinelenen ID'ler, pozitif olmayan veya tam sayı olmayan maliyetler, negatif faydalar, negatif bütçeler ve boolean'lar için `ValueError` oluştuğunu assert edin |
| AC-2 | Top-down memoization beklenen optimal faydayı döndürür | Bütçe 10 için 17 değerini assert edin |
| AC-3 | Bottom-up tabulation beklenen optimal faydayı döndürür | Bütçe 10 için 17 değerini assert edin |
| AC-4 | Top-down ve bottom-up sonuçları test edilen bütçe kapasitelerinde eşdeğerdir | 0 ve toplam maliyetin üzerindeki değerler dahil 0–28 bütçelerinde (29 kapasite) ikisini karşılaştırın |
| AC-5 | Yeniden oluşturulan projeler kullanılabilir bütçeyi aşmaz | Toplam maliyet ≤ bütçe koşulunu assert edin |
| AC-6 | Yeniden oluşturulan projeler yinelenen tanımlayıcı içermez | Seçilen ID'lerde tekrar olmadığını assert edin |
| AC-7 | Yeniden oluşturulan toplam fayda, optimal DP amaç değerine eşittir | Seçimin faydasının `DP(n, B)` değerine eşit olduğunu assert edin |
| AC-8 | Yeniden oluşturma, onaylanmış deterministik tie-breaking kuralını izler | Bütçe 10 seçiminin P01 ve P02 olduğunu assert edin |
| AC-9 | Sıfır bütçe, boş veri kümesi, bütçeye sığmayan projeler ve diğer temel edge case'ler doğru işlenir | Elle hesaplanmış sonuçlara sahip küçük fixture'lar |
| AC-10 | Optimal amaç değerleri, küçük veri kümesindeki bağımsız exhaustive alt küme enumeration sonuçlarıyla eşleşir | 0–28 bütçelerinde DP değerlerini brute-force enumeration ile karşılaştırın |
| AC-11 | Notebook, LAB 01 veya LAB 02 çalıştırılmadan temiz kernel'dan başarıyla çalışır | `jupyter nbconvert --execute` ile temiz kernel'da çalıştırma |
| AC-12 | Notebook onaylanmış sınıf kapsamı içinde kalır | Hücre sayıları Bölüm 8 hedefleri içinde; Bölüm 10 öğeleri mevcut değil |

## 12. Geliştirme Yol Haritası

| Aşama | Açıklama | Durum |
|---|---|---|
| Aşama 01 | İş Problemi ve Kapsam | Tamamlandı |
| Aşama 02 | Sentetik Veri Kümesi ve State Modellemesi | Tamamlandı |
| Aşama 03 | Top-Down Memoization | Tamamlandı |
| Aşama 04 | Bottom-Up Tabulation ve Çözümün Yeniden Oluşturulması | Tamamlandı |
| Aşama 05 | Doğruluk Testleri ve Karmaşıklık | Tamamlandı |
| Aşama 06 | Mühendislik Kararı ve Doğrulama | Tamamlandı |

Bir sonraki aşamaya geçilmeden önce her aşama için onay gerekir.

## 13. Beklenen Öğrenme Kazanımları

Katılımcılar şunları yapabilecektir:

- Bütçe dağılımı probleminde overlapping subproblems ve optimal substructure'ı belirlemek.
- 0/1 Knapsack için bir DP state'i, base case'ler ve transition tanımlamak.
- Top-down memoization ve bottom-up tabulation uygulamak ve karşılaştırmak.
- Seçilen projeleri DP tablosundan deterministik olarak yeniden oluşturmak.
- DP sonuçlarını bağımsız bir exhaustive referansla doğrulamak.
- Greedy oran heuristic'inin optimumu neden kaçırabileceğini açıklamak.
- O(nB) zaman ve alan karmaşıklığını belirtmek ve neden pseudo-polynomial olduğunu açıklamak.
- İş yüküne göre top-down memoization ve bottom-up tabulation arasında seçim yapmak.
- Sonucu yatırım tavsiyesi olarak değil, bir eğitim modeli olarak ele almak.


