# LAB 02 — Şüpheli Hesap Ağı Analizi

## 1. Genel Bakış

| Öğe | Değer |
|---|---|
| Lab | 02 |
| Başlık | Şüpheli Hesap Ağı Analizi |
| Oturum | Gün 01 — Oturum 02 |
| Konu | Graph Traversal Algoritmaları |
| Dil | Python 3.12 |
| Biçim | Jupyter Notebook, eğitmen eşliğinde |
| Notebook | `labs/lab02/lab02_graph_traversal.ipynb` |
| Hedef Uygulama Süresi | ~30 dakika (90 dakikalık oturum içinde); gerçek bir sınıfta henüz doğrulanmadı |
| Veri | Tamamen sentetik; gerçek müşteri verisi yok |

Bu lab, yönlü bir işlem graph'ı üzerinde Breadth-First Search (BFS) ve Depth-First Search (DFS) algoritmalarını tanıtır. Katılımcılar, işaretlenmiş bir hesaba bağlı hesapları takip eder ve iki traversal stratejisinin davranışlarını karşılaştırır.

Lab, LAB 01'den bağımsızdır. LAB 01'in modelleme kurallarını yeniden kullanır ancak LAB 01 notebook'unun çalıştırılmasını veya içe aktarılmasını gerektirmez.

## 2. İş Problemi

Bir bankanın Anti-Money Laundering (AML) ekibi, `ACC-001` hesabını şüpheli olarak işaretlemiştir. Ekip, işlem akışları üzerinden bu hesaba bağlı diğer hesapları belirlemelidir.

Lab şu soruları yanıtlar:

- Hangi hesaplar işaretlenmiş hesaptan doğrudan para aldı?
- Hangi hesaplara dolaylı olarak ulaşılabilir?
- Hangi hesaplara iki işlem hop'u içinde ulaşılabilir?
- Ulaşılabilen her hesaba minimum hop sayısı nedir?
- Döngüsel işlemler güvenli biçimde nasıl ele alınabilir?
- BFS ve DFS'nin keşif stratejileri nasıl farklılaşır?

**Yorumlama uyarısı:** Graph bağlantılılığı tek başına dolandırıcılık veya kara para aklama kanıtı değildir. Traversal sonuçları, analist incelemesi için *araştırma adaylarıdır*; bulgu değildir.

## 3. Öğrenme Hedefleri

Bu lab sonrasında katılımcılar:

- Bir queue ile Breadth-First Search (BFS) uygulayabilir.
- Bir stack ile iterative Depth-First Search (DFS) uygulayabilir.
- Tekrarlanan işi önlemek için visited set'i açıkça yönetebilir.
- Bir başlangıç vertex'inden yönlü erişilebilirliği hesaplayabilir.
- Cycle'ları güvenli biçimde ele alabilir.
- Ağırlıksız bir graph üzerinde BFS ile minimum hop mesafesini hesaplayabilir.
- Depth-limited BFS ile hop sınırı uygulayabilir.
- Her iki traversal'ın zaman ve alan karmaşıklığını belirtebilir.
- Verilen bir soru için BFS ve DFS arasında seçim yapabilir.

Temel ilkeler:

- BFS seviye seviye keşfeder; bu nedenle ağırlıksız bir graph üzerinde **minimum hop mesafesini** verir.
- DFS, backtracking yapmadan önce bir yolu mümkün olduğunca derin takip eder. Minimum hop mesafesini garanti **etmez**.

## 4. Ön Koşullar

- Python temelleri: fonksiyonlar, listeler, sözlükler, kümeler.
- LAB 01'de ele alınan temel graph terimleri (vertex, directed edge, adjacency list).
- Ortam: Python 3.12, JupyterLab, NetworkX, Matplotlib (zaten `pyproject.toml` içinde).
- Bağımlılık değişikliği gerekmez.

## 5. Graph Modelleme Sözleşmesi

| Kural | Karar |
|---|---|
| Vertices | Her biri benzersiz bir tanımlayıcıya sahip banka hesapları |
| Edges | Yönlü; kaynaktan hedefe transfer yönü |
| Tekrarlanan işlemler | Aynı sıralı çift arasındaki tekrarlanan transferler tek bir edge oluşturur |
| Tutarlar | Metadata olarak tutulabilir; traversal sırasını veya hop mesafesini asla etkilemez |
| Cycles | İzin verilir |
| Karşılıklı edges | İzin verilir (`A → B` ve `B → A` farklı edge'lerdir) |
| Self-loops | Kapsam dışı |
| İzole / bağlantısız vertices | Desteklenmelidir |
| Traversal | Yalnızca outgoing edge'leri takip eder |
| Başlangıç vertex'i | Hop mesafesi 0 |
| Veri | Yalnızca sentetik; gerçek müşterilerle bağlantılı değil |

## 6. Teknik Yaklaşım

| Karar | Seçim |
|---|---|
| Python | 3.12 |
| Ortam | Jupyter Notebook |
| Gösterim | Sözlük tabanlı adjacency list |
| BFS | Queue olarak `collections.deque` |
| DFS | Iterative; stack olarak Python listesi kullanır |
| Ziyaret takibi | Açıkça tutulan visited set |
| Sıralama | Deterministic (kararlı komşu sıralaması) |
| Görselleştirme | NetworkX ve Matplotlib |
| Doğrulama | Temel `assert` ifadeleri |
| Çalıştırma | Temiz bir kernel'den bağımsız olarak çalışır |
| Bağımlılıklar | Eklenmedi |

NetworkX yalnızca görselleştirme ve isteğe bağlı referans doğrulaması için kullanılır. Özel BFS ve DFS uygulamalarının yerini almaz.

## 7. Algoritma Seçimi

| Soru | Tercih edilen algoritma | Gerekçe |
|---|---|---|
| Her hesaba minimum hop sayısı | BFS | Seviye sıralı keşif, ağırlıksız bir graph üzerinde minimum hop sayısını verir |
| *k* hop içindeki hesaplar | Depth-limited BFS | Hop sınırında genişletmeyi durdurur |
| Bir hesaba herhangi bir şekilde ulaşılabilir mi? | BFS veya DFS | İkisi de aynı erişilebilir kümeyi keşfeder |
| Bir işlem zincirini derinlemesine keşfetme | DFS | Backtracking yapmadan önce bir yolu sonuna kadar takip eder |

Adjacency list üzerindeki karmaşıklık (V ve E, erişilebilir alt graph'ı ifade edebilir):

| Algoritma | Zaman | Yardımcı alan |
|---|---|---|
| BFS | O(V + E) | O(V) |
| Iterative DFS (visited-on-pop) | O(V + E) | En kötü durumda O(V + E); çünkü stack'te bekleyen yinelenen kayıtlar olabilir |
| Depth-limited BFS | O(V_k + E_scan) | O(V_k) |

Bunlar teorik ifadelerdir; bu lab kapsamında zaman veya bellek benchmark'ı yoktur.

## 8. Notebook Yapısı

| Bölüm | Konu |
|---|---|
| 00 | Öğrenme Hedefleri ve İş Problemi |
| 01 | Sentetik Veri Kümesi |
| 02 | Graph Modelleme |
| 03 | BFS Uygulaması |
| 04 | DFS Uygulaması |
| 05 | Hop Tabanlı Hesap Analizi ve Görselleştirme |
| 06 | Doğruluk ve Cycle Yönetimi |
| 07 | Karmaşıklık ve Algoritma Karşılaştırması |
| 08 | Mühendislik Kararı |

Hedef boyut: toplam 25–35 hücre; bunların yaklaşık 15–20'si çalıştırılabilir kod hücresi. Son notebook 33 hücre (16 Markdown, 17 kod) ve üç kısa öğrenci alıştırması içerir.

### Notebook'u çalıştırma

Proje ortamı kurulmuşken (`uv sync`) depo kökünden:

```text
uv run jupyter lab labs/lab02/lab02_graph_traversal.ipynb
```

Hücreleri yukarıdan aşağıya çalıştırın ("Restart & Run All"); sonraki hücreler önceki değişkenleri yeniden kullanır.
Arayüzsüz çalıştırma için:

```text
uv run jupyter nbconvert --to notebook --execute labs/lab02/lab02_graph_traversal.ipynb --output-dir <directory outside the repository>
```

Commit edilmiş notebook'un çıktıları temizlenmiş olarak tutulur.

## 9. Kapsam Kısıtları

- Eğitmen tarafından yönlendirilen 30 dakikalık uygulama.
- Katılımcıların tüm kodu sıfırdan yazması beklenmez.
- Elle okunabilecek küçük sentetik veri kümesi (en az bir cycle ve bir bağlantısız veya izole hesap dahil).
- İki veya üç kısa öğrenci alıştırması.
- Assertion'larla temel doğruluk doğrulaması.
- Benchmark içermeyen kısa karmaşıklık analizi.
- Basit fonksiyonların ötesinde yeni mimari, design pattern, sınıf hiyerarşisi veya soyutlama yok.

## 10. Kapsam Dışı

- Kapsamlı performans benchmark altyapısı
- Memory profiling
- Hipotez değerlendirme framework'ü
- Büyük ölçekli sentetik veri üreticileri
- Recursive DFS uygulaması
- Dijkstra ve Bellman-Ford
- Weighted shortest path algoritmaları
- Strongly connected components
- Production AML puanlama sistemleri
- Machine learning modelleri
- Veritabanı entegrasyonu
- API geliştirme
- Yeni framework soyutlamaları
- Docker altyapısındaki değişiklikler

## 11. Kabul Kriterleri

| # | Kriter | Doğrulama |
|---|---|---|
| AC-1 | BFS doğru minimum hop mesafelerini döndürür | Sentetik graph üzerinde elle hesaplanan mesafelere karşı assertion |
| AC-2 | DFS erişilebilir tüm vertex'leri keşfeder | Beklenen erişilebilir kümeye karşı assertion |
| AC-3 | BFS ve DFS eşdeğer erişilebilir vertex kümeleri döndürür | Küme eşitliği assertion'ı |
| AC-4 | Cycle içeren graph'larda güvenli biçimde sonlanılır | Cycle içeren bir graph üzerinde çalıştırma; traversal tekrarlanan vertex olmadan tamamlanır |
| AC-5 | Bağlantısız vertex'ler erişilebilir olarak raporlanmaz | İzole ve bağlantısız hesapların sonuçlarda bulunmadığına ilişkin assertion |
| AC-6 | Depth-limited BFS maksimum hop sayısına uyar | Döndürülen her mesafe ≤ sınır; sınır 0 yalnızca başlangıcı döndürür; sınır 1 doğrudan alıcıları döndürür; geçersiz `max_hops`, `ValueError` üretir |
| AC-7 | Bilinmeyen başlangıç hesapları açıkça ele alınır | Bir assertion ile belgelenmiş davranış (`KeyError` üretme) |
| AC-8 | Traversal davranışı deterministic'tir | Tekrarlanan çalıştırmalar aynı ziyaret sırasını döndürür |
| AC-9 | Notebook temiz bir kernel'den bağımsız olarak çalışır | "Restart & Run All", LAB 01 olmadan başarılı olur |
| AC-10 | Uygulama onaylanan sınıf kapsamı içinde kalır | Hücre sayıları Bölüm 8 hedefleri içindedir; Bölüm 10 öğeleri yoktur |

## 12. Geliştirme Yol Haritası

| Aşama | Açıklama | Durum |
|---|---|---|
| Aşama 01 | İş Problemi ve Kapsam | Tamamlandı |
| Aşama 02 | Sentetik Veri Kümesi ve Graph Modelleme | Tamamlandı |
| Aşama 03 | BFS ve DFS Uygulaması | Tamamlandı |
| Aşama 04 | Hop Tabanlı Analiz ve Görselleştirme | Tamamlandı |
| Aşama 05 | Doğruluk Testleri ve Karmaşıklık | Tamamlandı |
| Aşama 06 | Mühendislik Kararı ve Doğrulama | Tamamlandı |

Bir sonraki aşamaya geçmeden önce her aşamanın onaylanması gerekir.

## 13. Beklenen Öğrenme Çıktıları

Katılımcılar:

- BFS'nin ağırlıksız bir graph üzerinde neden minimum hop mesafesini verdiğini ve DFS'nin neden vermediğini açıklayabilir.
- Queue ile BFS ve stack ile DFS uygulayabilir ve adımlarını takip edebilir.
- Cycle içeren graph'larda güvenli biçimde sonlanmak için visited set kullanabilir.
- İşaretlenmiş bir hesaba göre doğrudan, dolaylı ve *k* hop içindeki hesapları raporlayabilir.
- BFS, iterative DFS (en kötü durumda O(V + E)) ve depth-limited BFS'nin zaman ve yardımcı alan karmaşıklığını belirtebilir.
- Verilen bir araştırma sorusu için BFS, depth-limited BFS veya DFS seçebilir.
- Traversal çıktısını suistimal kanıtı olarak değil, araştırma adayları olarak değerlendirebilir.

