# LAB 01 — Bankacılık İşlem Graph'ı

## 1. Genel Bakış

| Öğe | Değer |
|---|---|
| Lab | 01 |
| Başlık | Bankacılık İşlem Graph'ı |
| Alan | Bankacılık ve Finansal Teknolojiler |
| Konu | Graph Temelleri ve Gösterimi |
| Zorluk | Temel–Orta |
| Dil | Python 3.12 |
| Biçim | Jupyter Notebook, eğitmen eşliğinde |
| Notebook | `labs/lab01/lab01_graph_fundamentals.ipynb` |
| Temel Sınıf Süresi | 30 dakika (genişletilmiş notebook'un tamamı için değil, temel alıştırma için hedef) |
| Yaklaşım | Uygulamalı Algoritma Mühendisliği |
| Veri | Tamamen sentetik; gerçek müşteri verisi yok |

Laboratuvar temel sınıf alıştırmasını ve genişletilmiş doğruluk, karmaşıklık ve benchmark çalışmalarını içerir. 30 dakika hedefi notebook'un tamamı için doğrulanmış süre değildir.

## 2. İş Problemi

### İş bağlamı

Modern bankacılık sistemleri hesaplar, müşteriler, işlemler, ödeme sağlayıcıları ve finansal kurumlar arasında karmaşık ilişkiler içerir.

Geleneksel veri yapıları tekil işlemleri temsil edebilir. Ancak graph yapıları, varlıklar arasındaki ilişkileri temsil etmek ve analiz etmek için doğal bir yol sağlar.

Bu laboratuvarda sentetik bankacılık işlem ağını modelleyecek ve iki temel graph gösterim tekniğini uygulayacağız.

### İş senaryosu

Büyük bir finansal kurum her gün binlerce banka hesabı arasında işlem gerçekleştirir.

Her işlem, kaynak hesap, hedef hesap ve transfer edilen tutar hakkında bilgi içerir.

Mühendislik ekibi, banka hesapları arasındaki ilişkileri temsil eden ve verimli ilişki sorgularını destekleyen veri yapısına ihtiyaç duyar.

Önerilen çözüm, işlem yönünü, işlem tutarlarını ve hiçbir işlem etkinliği olmayan hesapları korumalıdır.

Mühendislik ekibi iki temel graph gösterim tekniğini değerlendirecektir:

- Adjacency List
- Adjacency Matrix

Nihai gösterim; doğruluk, hesaplama karmaşıklığı, bellek gereksinimleri ve beklenen iş yükü özelliklerine göre seçilecektir.

### İş soruları

Önerilen çözüm şu soruları yanıtlamalıdır:

1. Ağda kaç banka hesabı vardır?
2. Kaç yönlü hesap ilişkisi vardır?
3. A Hesabı, B Hesabına para transfer etmiş midir?
4. Hangi hesaplar A Hesabından para almıştır?
5. Hangi hesaplar B Hesabına para transfer etmiştir?
6. Gözlem dönemi içinde iki hesap arasındaki toplam transfer tutarı nedir?
7. Bir hesabın kaç incoming ilişkisi vardır?
8. Bir hesabın kaç outgoing ilişkisi vardır?
9. Hangi hesaplar işlem ağından izoledir?
10. İşlem ağının bağlantı yoğunluğu nedir?

### İş varlıkları

| Varlık | Açıklama |
|---|---|
| Banka Hesabı | Benzersiz biçimde tanımlanabilen finansal hesap |
| İşlem | İki hesap arasındaki para transferi |
| Kaynak Hesap | Para gönderen hesap |
| Hedef Hesap | Para alan hesap |
| İşlem Tutarı | Transferin parasal değeri |
| İşlem Ağı | Hesapların ve transfer ilişkilerinin bütünü |
| Gözlem Dönemi | Veri kümesinin kapsadığı zaman aralığı |

## 3. Öğrenme Hedefleri

Bu laboratuvarı tamamlayan katılımcılar şunları yapabilecektir:

### Graph temelleri

- İş problemini graph olarak temsil etmek.
- Vertex, edge ve edge weight'leri belirlemek.
- Directed ve undirected graph'ları ayırt etmek.
- Weighted ve unweighted graph'ları ayırt etmek.
- Cyclic ve acyclic yapıları anlamak.
- Sparse ve dense graph'ları ayırt etmek.
- İzole vertex'leri belirlemek.

### Graph gösterimi

- Python ile adjacency list uygulamak.
- Python ile adjacency matrix uygulamak.
- Vertex kimliğini ve edge yönünü korumak.
- Ağırlıklı ilişkileri temsil etmek.
- Vertex'ler arasındaki bağlantıları sorgulamak.

### Graph analizi

- Vertex ve edge sayılarını hesaplamak.
- In-degree ve out-degree hesaplamak.
- Graph density hesaplamak.
- Graph yapılarını görselleştirmek.
- Graph gösterim sonuçlarını yorumlamak.

### Doğruluk ve güvenilirlik

- Graph gösterimlerinin eşdeğerliğini doğrulamak.
- Modelleme varsayımlarını tanımlamak ve test etmek.
- İlgili edge case'leri belirlemek.
- Özel uygulamaları NetworkX ile karşılaştırmak.

### Performans ve ölçeklenebilirlik

- Zaman karmaşıklığını analiz etmek.
- Alan karmaşıklığını analiz etmek.
- Graph oluşturma süresini ölçmek.
- Edge lookup performansını ölçmek.
- Python bellek tahsislerini ölçmek.
- Ölçeklenebilirlik sınırlamalarını değerlendirmek.

### Mühendislik kararları

- Uygun graph gösterimi seçmek.
- Gösterim seçimlerini kanıtla gerekçelendirmek.
- İş ve teknik ödünleşimleri değerlendirmek.
- Eğitsel uygulamaların sınırlamalarını belirlemek.

## 4. Ön Koşullar

- Python temelleri: fonksiyonlar, sözlükler, listeler, kümeler, döngüler ve assertion'lar.
- `pyproject.toml` gereği Python 3.12.
- Proje ortamı ve bağımlılık yönetimi için uv.
- Notebook çalıştırma için JupyterLab ve ipykernel.
- Referans doğrulaması ve görselleştirme için NetworkX ve Matplotlib; ikisi de mevcut proje bağımlılıklarıdır.
- Genişletilmiş benchmark iş yükleri için yeterli kullanılabilir bellek.

Mevcut proje ortamını depo kökünden `uv sync` ile kurun. Bu dokümantasyon güncellemesi için bağımlılık değişikliği gerekmez.

## 5. Graph Modelleme Sözleşmesi

### Modelleme varsayımları

İlk iş modeli aşağıdaki önerilen varsayımları kullanır:

- Her banka hesabının benzersiz tanımlayıcısı vardır.
- İşlemlerin kaynağı ve hedefi vardır.
- İşlem ilişkileri yönlüdür.
- Tüm işlem tutarları aynı para birimini kullanır.
- Tüm kayıtlar tek gözlem dönemine aittir.
- İşlemi olmayan hesaplar korunmalıdır.
- Aynı sıralı hesap çifti arasındaki birden fazla işlem toplulaştırma gerektirebilir.

Ayrıntılı graph modelleme sözleşmesi Bölüm 03'te tanımlanmıştır.

### Biçimsel sözleşme (Bölüm 03)

| Kural | Karar |
|---|---|
| Vertices | Hesap ana veri kümesinden benzersiz, boş olmayan, büyük/küçük harfe duyarlı string hesap tanımlayıcıları |
| Edges | Directed, weighted simple graph; sıralı hesap çifti başına bir edge |
| Edge weights | Kuruş (TRY) cinsinden pozitif tamsayı brüt transfer tutarları; net bakiye, mesafe, risk veya yönlendirme maliyeti değil |
| Tekrarlanan işlemler | Farklı işlem kimliklerine sahip geçerli transferleri toplulaştır; kaynak kayıtları değiştirme |
| Yinelenen işlem tanımlayıcıları | `ValueError` ile reddet |
| Bilinmeyen hesaplar ve geçersiz işlemler | `ValueError` ile reddet; bilinmeyen vertex'leri asla örtük biçimde oluşturma |
| Self-loops | Bu lab'da izin verilmez |
| Cycles ve karşılıklı edges | İzin verilir; referans veri kümesinin kendisi acyclic'tir |
| İzole vertices | İşlemi olmayan hesapları koru |
| Boş graph | İki veri kümesi de boşsa izin verilir |
| Eksik edge | Ağırlık sorgularında `None`; geçerli vertex'lerde varlık sorguları için `False` |
| Sorguda bilinmeyen vertex | `KeyError` üret |
| Density | Toplulaştırılmış directed edge'leri ve V(V-1) olası edge'i kullan; V < 2 için density değerini 0.0 tanımla |

Boolean, sıfır, negatif ve tamsayı olmayan tutarlar geçersizdir. Tam doğrulama politikası, matematiksel tanımlar ve gösterim semantiği için notebook'un Bölüm 03'üne bakın.

## 6. Teknik Yaklaşım

### Mühendislik metodolojisi

İş Problemi Tanımı
→ Graph Modelleme
→ Gösterim Seçimi
→ Python Uygulaması
→ Doğruluk Doğrulaması
→ Karmaşıklık Analizi
→ Performans Değerlendirmesi
→ Mühendislik Kararı

### Mühendislik kısıtları

- Python 3.12 kullanın.
- Temel graph gösterimleri için Python Standard Library veri yapılarını kullanın.
- NetworkX'i ana uygulama olarak kullanmayın.
- Deterministic sentetik veri kümeleri kullanın.
- Gereksiz mimari soyutlamalardan kaçının.
- Optimizasyondan önce doğruluğu doğrulayın.
- Benchmark sırasında güvenli bellek sınırları uygulayın.

### Uygulama kararları

| Karar | Seçim |
|---|---|
| Temel uygulama | Python Standard Library |
| Adjacency List | İç içe sözlükler: `dict[str, dict[str, int]]` |
| Adjacency Matrix | İç içe listeler: `list[list[int | None]]` ve vertex-to-index eşlemesi |
| Eksik matrix edge'i | `None` |
| Parasal gösterim | Tamsayı alt para birimleri |
| Referans doğrulaması | NetworkX |
| Görselleştirme | NetworkX ve Matplotlib |
| Benchmark kapsamı | Sentetik iş yükleri; çalıştırma süresi ve izlenen Python tahsisleri ayrı ölçülür |

NetworkX, özel graph uygulamalarının yerini almaz.

## 7. Graph Gösterimi Seçimi

### Beklenen iş yükü

Mühendislik ekibi şu graph işlemlerini bekler:

| İşlem | Örnek |
|---|---|
| Graph oluşturma | İşlem ağı oluşturma |
| Edge lookup | A'nın B'ye para transfer edip etmediğini kontrol etme |
| Neighbor lookup | A'dan para alan hesapları getirme |
| Incoming neighbor lookup | B'ye para gönderen hesapları getirme |
| Ağırlık getirme | A'dan B'ye toplam transfer tutarını getirme |
| Degree hesaplama | Incoming ve outgoing ilişkileri sayma |
| Density hesaplama | Ağ bağlantılılığını ölçme |
| Görselleştirme | Hesap ilişkilerini gösterme |

Farklı graph gösterimleri, iş yüküne göre farklı performans gösterebilir.

Bu nedenle gösterim seçimi, bu işlemlerin beklenen sıklığını ve hesaplama maliyetini dikkate almalıdır.

### Mühendislik sorusu

Bankacılık işlem ağı için hangi graph gösterimi daha uygundur?

Yanıt varsayımlara veya kişisel tercihe dayanmamalıdır.

Şunlarla desteklenmelidir:

- İş gereksinimleri.
- Graph özellikleri.
- Beklenen iş yükü.
- Doğruluk doğrulaması.
- Zaman karmaşıklığı.
- Alan karmaşıklığı.
- Performans ölçümleri.
- Ölçeklenebilirlik sınırlamaları.

Notebook, nihai mühendislik kararı için planlanan Bölüm 12'ye atıf yapar. Bu bölüm mevcut sürümde bulunmaz.

### Seçim değerlendirmeleri

| İşlem veya değerlendirme | Adjacency List | Adjacency Matrix |
|---|---|---|
| Gösterim alanı | O(V + E) | O(V²), ayrıca vertex eşlemesi |
| Edge lookup | Normal hashing koşullarında beklenen O(1) | Vertex-to-index eşlemesiyle beklenen O(1) |
| Outgoing komşuları listeleme | Out-degree ile orantılı | V hücreli bir satırı tara |
| Sparse iş yükü | Saklama ve komşuları listeleme önemliyse aday | V² saklama maliyetini değerlendir |
| Dense iş yükü | Sözlük overhead'ini değerlendir | Yoğunluk ve doğrudan indeksli erişim önemliyse aday |

Bunlar ölçülmüş hızlanma iddiaları değil, teorik özelliklerdir. Oluşturma, ön işleme, incoming sorgular ve degree hesaplamaları gerçek uygulamaya ve iş yüküne bağlıdır. Evrensel bir kazanan varsaymak yerine Bölüm 10 ve 11'in kanıtlarını kullanın.

## 8. Notebook Yapısı

| Bölüm | Konu | Durum |
|---|---|---|
| 00 | Öğrenme Hedefleri | Kısa notebook özetiyle değiştirildi; ayrıntılı hedefler README Bölüm 3'te |
| 01 | İş Problemi Tanımı | README Bölüm 2'ye taşındı; gereksinimler ve iş yükü Bölüm 11 ve 7'de |
| 02 | Sentetik İşlem Veri Kümesi | Mevcut |
| 03 | Graph Modelleme ve Tasarım Kararları | Mevcut |
| 04 | Adjacency List Uygulaması | Mevcut |
| 05 | Adjacency Matrix Uygulaması | Mevcut |
| 06 | Vertex Degree Analizi | Mevcut |
| 07 | Graph Density Analizi | Mevcut |
| 08 | Graph Görselleştirme | Mevcut |
| 09 | Doğruluk ve Edge Case Testleri | Mevcut |
| 10 | Zaman ve Alan Karmaşıklığı Analizi | Mevcut |
| 11-A | Benchmark Altyapısı | Mevcut |
| 11-B | Çalıştırma Süresi Benchmark'ı | Mevcut |
| 11-C | Bellek Benchmark'ı | Mevcut |
| 11-D | Sonuçlar ve Hipotez Değerlendirmesi | Mevcut |
| 12 | Mühendislik Kararı | Planlandı; mevcut değil |

### Notebook'u çalıştırma

Proje ortamı kurulmuşken depo kökünden:

```text
uv sync
uv run jupyter lab labs/lab01/lab01_graph_fundamentals.ipynb
```

Sonraki bölümler önceki değişkenleri yeniden kullandığı için hücreleri sırayla çalıştırın. Genişletilmiş benchmark bölümlerini çalıştırmadan önce benchmark güvenlik sınırlarını ve kullanılabilir belleği inceleyin. Kayıtlı çıktılar, temiz kernel'de başarılı çalıştırmanın kanıtı değildir; zaman ve bellek sonuçları çalıştırma ortamına bağlıdır.

## 9. Kapsam Kısıtları

### Kapsam içinde

- Sentetik banka hesapları.
- Sentetik işlem kayıtları.
- Directed graph gösterimi.
- Weighted graph gösterimi.
- Adjacency list uygulaması.
- Adjacency matrix uygulaması.
- Graph ilişki sorguları.
- Vertex degree analizi.
- Graph density analizi.
- Graph görselleştirme.
- Doğruluk doğrulaması.
- Karmaşıklık analizi.
- Performans benchmarking.
- Mühendislik kararları.

### Temel sınıf alıştırması

- İş problemi analizi.
- Graph modelleme.
- Adjacency list uygulaması.
- Adjacency matrix uygulaması.
- Vertex degree analizi.
- Graph density analizi.
- Temel görselleştirme.
- Temel doğruluk doğrulaması.
- Graph gösterimi seçimi.

### Genişletilmiş alıştırma

- İleri edge case testleri.
- NetworkX referans doğrulaması.
- Sentetik graph üretimi.
- Sparse ve dense graph benchmarking.
- Çalıştırma süresi ölçümü.
- Bellek tahsisi ölçümü.
- Ölçeklenebilirlik analizi.
- Bağımsız öğrenci görevleri.

## 10. Kapsam Dışı

- Gerçek zamanlı işlem işleme.
- Dolandırıcılık tespit algoritmaları.
- Kara para aklamayı önleme kararları.
- Veritabanı entegrasyonu.
- Graph database uygulaması.
- Distributed graph processing.
- Dynamic programming.
- Graph traversal algoritmaları.
- Shortest path algoritmaları.
- Production bankacılık entegrasyonu.

Bu konular gelecekteki laboratuvar alıştırmalarında tanıtılabilir.

## 11. Kabul Kriterleri

### Fonksiyonel gereksinimler

| ID | Gereksinim |
|---|---|
| FR-001 | Her geçerli banka hesabını temsil et. |
| FR-002 | Yönlü işlem ilişkilerini temsil et. |
| FR-003 | Transfer edilen parasal tutarları koru. |
| FR-004 | Adjacency list oluştur. |
| FR-005 | Adjacency matrix oluştur. |
| FR-006 | Vertex sayısını hesapla. |
| FR-007 | Edge sayısını hesapla. |
| FR-008 | Edge'in var olup olmadığını belirle. |
| FR-009 | Outgoing komşu hesapları getir. |
| FR-010 | Incoming komşu hesapları getir. |
| FR-011 | Edge weight'leri getir. |
| FR-012 | In-degree ve out-degree hesapla. |
| FR-013 | İzole hesapları belirle. |
| FR-014 | Graph density hesapla. |
| FR-015 | İşlem ağını görselleştir. |
| FR-016 | Gösterim eşdeğerliğini doğrula. |

### Fonksiyonel olmayan gereksinimler

#### Doğruluk

Her iki graph gösterimi aynı hesapları, yönlü ilişkileri ve edge weight'leri korumalıdır.

#### Performans

Çözüm verimli graph oluşturma, edge lookup ve komşu sorgularını desteklemelidir.

Mühendislik kararı vermeden önce performans özellikleri ölçülüp karşılaştırılmalıdır.

#### Ölçeklenebilirlik

Çözüm, artan vertex ve edge sayılarının çalıştırma süresini ve bellek gereksinimlerini nasıl etkilediğini değerlendirmelidir.

#### Bakım kolaylığı

Uygulama okunabilir Python kodu, açıklayıcı tanımlayıcılar ve açık sorumluluklar kullanmalıdır.

#### Tekrarlanabilirlik

Aynı sentetik girdi verileri, desteklenen çalıştırma ortamlarında semantik olarak eşdeğer sonuçlar üretmelidir.

#### Test edilebilirlik

Graph işlemleri deterministic doğruluk doğrulamasını ve ilgili edge case testlerini desteklemelidir.

#### Güvenlik ve gizlilik

Çözüm yalnızca sentetik hesap ve işlem kayıtları kullanmalıdır.

Gerçek müşteri bilgileri ve gizli bankacılık verileri kullanılmamalıdır.

### Başarı kriterleri

Laboratuvar şu koşullarda başarılıdır:

- Her geçerli hesap temsil edilir.
- İşlem yönü korunur.
- Edge weight semantiği tutarlıdır.
- Her iki gösterim aynı graph'ı tanımlar.
- İzole hesaplar korunur.
- Graph sorguları doğru sonuçlar döndürür.
- İlgili edge case'ler ele alınır.
- Hesaplama karmaşıklığı açıklanır.
- Performans özellikleri değerlendirilir.
- Gösterim seçimi mühendislik kanıtıyla gerekçelendirilir.

### Doğrulama yaklaşımı

Bağımsız olarak elle hesaplanmış baseline'ı, deterministic assertion'ları, edge case testlerini, NetworkX referans doğrulamasını, teorik karmaşıklık analizini ve Bölüm 02–11-D'nin benchmark kanıtlarını kullanın. Nihai gösterim seçimi, planlanan Bölüm 12 uygulanana kadar açık kalır. Bu kriterler amaçlanan sonuçları tanımlar; bu dokümantasyon güncellemesinde tüm hücrelerin çalıştırıldığı iddiası değildir.

## 12. Geliştirme Yol Haritası

| Aşama | Açıklama | Durum |
|---|---|---|
| Aşama 01 | İş Problemi ve Öğrenme Hedefleri | Belgelendi |
| Aşama 02 | Sentetik Veri Kümesi ve Graph Modelleme | Notebook'ta mevcut |
| Aşama 03 | Adjacency List ve Adjacency Matrix | Notebook'ta mevcut |
| Aşama 04 | Vertex Degree, Density ve Görselleştirme | Notebook'ta mevcut |
| Aşama 05 | Doğruluk ve Karmaşıklık Analizi | Notebook'ta mevcut |
| Aşama 06 | Benchmark Altyapısı, Zaman, Bellek ve Hipotez Değerlendirmesi | Notebook'ta mevcut |
| Aşama 07 | Nihai Mühendislik Kararı (Bölüm 12) | Bekliyor |

Bu aşamalar, onaylanmış veya tamamlanmış geliştirme kilometre taşlarının tarihsel kaydı değil, mevcut notebook yapısının dokümantasyon özetidir. Runtime doğruluğunu onaylamak için ayrı doğrulama çalıştırması gerekir.

## 13. Beklenen Öğrenme Çıktıları

Laboratuvar sonunda katılımcılar graph veri yapılarını nasıl uygulayacaklarını ve farklı gösterimlerin farklı mühendislik iş yüklerine neden uygun olduğunu anlamalıdır.

Bu laboratuvarda kullanılan tüm veri kümeleri sentetiktir.

