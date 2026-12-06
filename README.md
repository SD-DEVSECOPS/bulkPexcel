# Thesis related projects, merging excels

Görsel uzaysal ihmal araştırmalarında dijital test sonuçlarını hasta listesine aktarmak, kâğıt üzerindeki çizgi bölme testlerini ölçmek ve iki kaynağın sonuçlarını hasta numarasıyla birleştirmek için üç tarayıcı aracı.

| Ne yapmak istiyorsunuz? | Aracı açın |
| --- | --- |
| Dijital Çizgi Bölme ve Yıldız Silme sonuçlarını ana hasta listesine eklemek | [Dijital test sonuçlarını birleştir](https://sd-devsecops.github.io/bulkPexcel/Creator.html) |
| Kâğıt çizgi bölme testinin fotoğraflarından hastanın sapmasını ölçmek | [Kâğıt çizgi bölme testini ölç](https://sd-devsecops.github.io/bulkPexcel/paper-line-bisection.html) |
| Ana tez tablosunu ve kâğıt testi özetini hasta numarasıyla eşleştirip sütunları sıralamak | [Hasta numarasıyla birleştir](https://sd-devsecops.github.io/bulkPexcel/hasta-no-birlestir.html) |

## Dijital test dosyalarını birleştirme

Her test ayrı bir dosya ürettiğinde sonuçları elle kopyalamak ve doğru hasta satırını bulmak zaman alır. Bu araç, dosyanın içeriğinden test türünü tanır. Ad, soyad ve yaşı kullanarak sonuçları ilgili hastanın satırına yerleştirir. Eksik ikinci adları, Türkçe karakter farklarını ve küçük yazım hatalarını eşleştirmede dikkate alır.

1. Hasta adı ve yaş sütunlarını içeren ana Excel dosyasını (.xlsx) seçin.
2. Dijital test dosyalarını (.csv veya .xlsx) topluca seçin. Belirsiz eşleşmelerde hastayı listeden seçebilir veya dosyayı atlayabilirsiniz.
3. **Birleştirilmiş Excel’i indir** düğmesine basın. Mevcut sütunların sağına önce Çizgi Bölme, ardından Yıldız Silme sonuçları eklenir. Her hasta kendi satırında kalır.

Yeni testler geldikçe son indirdiğiniz birleşik Excel’i ana dosya olarak seçin. Aynı hastanın aynı testi zaten doluysa önceki kayıt korunur.

## Kâğıt çizgi bölme testini fotoğraftan ölçme

Bu araç, her çizginin orta noktasını cetvelle bulup hastanın sapmasını tek tek hesaplama işini azaltır. Farklı uzunluklarda 20 çizgi içeren standart formu kullanır. Başlığa en yakın çizgi 1. çizgidir.

1. Fotoğrafları topluca seçin. Dosya adı hasta adı olarak alınır ve ekranda düzeltilebilir. Önceki sonuçlara hasta eklemek için **Başlangıç Excel’i** alanında son indirdiğiniz kâğıt testi Excel’ini seçin. İlk kullanımda bu alanı boş bırakabilirsiniz.
2. Her formda önerilen noktaları kontrol edin. Turkuaz noktalar çizginin uçlarını, sarı işaret orta noktayı, pembe çarpı hastanın kalem izini gösterir. Gerektiğinde sayfanın yönünü, çizgi uçlarını veya kesişim noktasını düzeltin. İşaretlenmemiş çizgiyi **Boş**, görüntüden değerlendirilemeyen çizgiyi **Ölçülemedi** olarak kaydedin.
3. Her formu onaylayarak sıradakine geçin. **Onaylanan formları Excel’e indir** düğmesiyle `paper_linebisection_test_results.xlsx` dosyasını indirin.

**Hasta özeti** sekmesinde her hasta bir satırdır. Ölçülen, boş ve ölçülemeyen çizgilerin sayı ve yüzdeleri, sağa, sola ve merkeze yapılan işaretlemeler, yönlü ortalama sapma, mutlak ortalama sapma ve standart sapma yer alır. **Çizgiler** sekmesinde her çizginin uzunluğu, durumu, yüzde sapması ve tahmini milimetre karşılığı bulunur.

### Sapma nasıl hesaplanır?

Yüzde sapma, orta noktadan yönlü uzaklığın çizginin yarı uzunluğuna bölünüp 100 ile çarpılmasıyla hesaplanır. Sağ pozitif, sol negatiftir. Yirmi çizginin tamamı Excel’de gösterilir. Hasta özetindeki hesaplamalara yalnızca **2–19. çizgiler** katılır. Tamamlama yüzdesinin paydası 18, yön yüzdelerinin paydası bu 18 çizgi içinde ölçülebilenlerin sayısıdır.

## Tez tablosunu ve kâğıt testi özetini hasta numarasıyla birleştirme

Bu araç, ana tez Excel’indeki `Hasta no` ile kâğıt testi Excel’inin **Hasta özeti** sekmesindeki `Numara` alanını eşleştirir. Her hasta birleşik tabloda bir satırda yer alır. Yalnızca bir dosyada bulunan hastalar da tabloya eklenir ve diğer kaynağa ait hücreleri boş kalır.

1. Ana tez Excel’ini ve kâğıt testi sonuç Excel’ini seçin. Her iki dosyada da hasta numaraları benzersiz olmalıdır.
2. **Öncelikli sütunlar** bölümünde öne almak istediğiniz alanları arayıp istediğiniz sırayla ekleyin. İlk üç sütun **A = Numara, B = Hasta No, C = Hasta** olarak sabittir. Örneğin önce kâğıt testinin yönlü ortalamasını, ardından yaşı seçerseniz bu alanlar sırasıyla D ve E sütunlarına yerleşir.
3. **Birleşik Excel’i indir** düğmesiyle `hasta_no_birlesik.xlsx` dosyasını indirin. Öncelik seçmezseniz D’den itibaren önce ana tez sütunları, ardından kâğıt testi sütunları kendi sıralarıyla gelir.

Üç araç da dosyaları cihazınızdaki tarayıcıda işler. GitHub Pages bağlantısını açtıktan sonra hasta dosyalarını sayfadaki dosya seçme alanından seçmeniz yeterlidir.
