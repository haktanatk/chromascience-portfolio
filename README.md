# ChromaScience

### Ürün keşfinden müşteri iletişimine uzanan kurumsal web platformu

Laboratuvar cihazları ve kromatografi ürünleri için geliştirilen ChromaScience; ürün kataloğunu, fiyat ve servis taleplerini, yapay zeka destekli asistanı ve canlı temsilci iletişimini tek bir uygulamada birleştirir.

**Python · Flask · MySQL · SQLAlchemy · JavaScript · OpenAI**

[Canlı siteyi incele](https://www.chromascience.com/) · [Proje mimarisi](docs/ARCHITECTURE.md) · [Müşteri ve ekip akışları](docs/WORKFLOWS.md)

Bu depo projenin arayüzünü, mimarisini ve işlevlerini sunan bir portföy çalışmasıdır. Üretim kaynak kodu ve işletim ayrıntıları özel depoda tutulur.

## Ana sayfa

![ChromaScience ana sayfası](docs/screenshots/homepage.jpg)

Ana sayfa; ürün gruplarını, temsil edilen markaları, teknik rehberleri ve iletişim seçeneklerini bir araya getirir. Model koduyla arama ve teklif sepeti, ziyaretçinin katalogdan fiyat talebine geçmesini sağlar. Kromatogram animasyonu, şirketin çalışma alanını arayüzün görsel diline taşır.

Ürün sayfalarında teknik özellikler, görseller, broşürler ve videolar birlikte sunulur. Ziyaretçi birden fazla ürünü seçip adetlerini belirleyerek tek talepte iletebilir.

## Yapay zeka destekli müşteri asistanı

<p align="center">
  <img src="docs/screenshots/chatbot-example.png" width="360" alt="Örnek sohbet: markalar hakkında bilgi verilmesi ve canlı temsilciye geçiş isteği">
</p>

*Kişisel bilgi içermeyen örnek bir sohbet ve temsilciye geçiş görünümü.*

Asistan, yalnızca bir karşılama menüsü olarak çalışmaz. Güncel katalog ve şirket bilgilerini kullanarak ziyaretçinin aradığı ürün, marka, iletişim yolu veya talep süreci hakkında yardımcı olur. Bilgi tabanına eklenen belgeler de yanıtların kaynakları arasındadır.

- **Ürün bilgisi:** marka, model, kategori ve doğrulanmış teknik içerikle ilgili sorulara yardımcı olur.
- **Fiyat talebi:** ziyaretçiyi ürün ve adet bilgisiyle teklif sürecine yönlendirir; konuşma akışından talep kaydı oluşturulabilir.
- **Teknik servis:** cihaz ve sorun bilgisinin alınmasına yardımcı olur.
- **Canlı temsilci:** ziyaretçi insan desteği istediğinde görüşme, ekibin takip edebileceği bekleme durumuna geçer.

Senaryo akışları ile yapay zeka desteği birlikte kullanılır. Fiyat, stok veya teslimat gibi satış ekibinin doğrulaması gereken bilgiler için kesin bilgi üretilmez; ziyaretçi ilgili sürece yönlendirilir.

## Ekip için canlı destek çalışma alanı

Canlı destek alanı, ziyaretçi sohbetlerini tek bir çalışma ekranında toplar. Ekip; bekleyen görüşmeleri, devam eden konuşmaları ve tamamlanan görüşmeleri takip edebilir.

| İşlev | Ekibe sağladığı kullanım |
| --- | --- |
| Bekleyen görüşmeler | İnsan desteği isteyen ziyaretçilerin görülmesi |
| Görüşmeyi devralma | Yetkili temsilcinin sohbeti üstlenerek yanıt vermesi |
| Konuşma geçmişi | Temsilcinin önceki mesajları okuyarak konuya hakim olması |
| Temsilci müsaitliği | Görüşme yönlendirmesinde ekibin uygunluk durumunun kullanılması |
| Arşiv | Tamamlanan görüşmelerin daha sonra incelenebilmesi |

Canlı temsilci istekleri için e-posta bildirimi de desteklenir. Böylece ekibin yalnızca ekranı sürekli açık tutmasına bağlı olmayan bir takip mekanizması sağlanır.

## Teklif ve servis taleplerinin yönetimi

Ürün sayfalarından, teklif sepetinden, iletişim formlarından veya sohbet akışından gelen talepler panelde kayıt altına alınır. Satış ve servis ekipleri bu kayıtları tek bir çalışma alanından takip eder.

1. Ziyaretçi ürünleri ve adetleri seçerek fiyat talebini iletir.
2. Talep, ürün ve iletişim bilgileriyle kayıt altına alınır.
3. Türüne göre tanımlanan ilgili kişilere e-posta bildirimi gönderilir.
4. Ekip talebi bir sorumluya atayabilir, durumunu güncelleyebilir ve takip tarihi belirleyebilir.
5. İç notlar ve işlem geçmişi üzerinden süreç izlenir; tamamlanan talepler arşivlenebilir.

Sorumlu ataması yapıldığında ilgili çalışana ayrıca e-posta gönderilmesi desteklenir. Bildirim sonucu kayıtta takip edilir; e-posta gönderiminde sorun olması talebin kaybolmasına neden olmaz.

## İçerik ve katalog yönetimi

- Marka, kategori ve alt kategori düzeniyle ürün yönetimi.
- Teknik özellik, görsel galerisi, PDF broşür ve video içerikleri.
- Sayfalar, hizmetler, ana sayfa alanları, menüler ve teknik rehberler.
- İçerik değişikliklerini kaydetmeden incelemeye yönelik önizleme.
- Kullanıcıların görevlerine göre düzenlenen rol ve izinler.
- Ziyaret, ürün görüntüleme, arama ve talep dönüşümlerine ilişkin analizler.

## Proje yapısı

Uygulama, Flask uygulama fabrikası ve modüler MVC düzeni üzerine kuruludur. Veritabanı modelleri, istekleri karşılayan controller'lar ve arayüz şablonları birbirinden ayrılır. Chatbot, bilgi tabanı, bildirimler ve SEO gibi iş kuralları servis katmanında toplanır.

| Katman | Sorumluluk |
| --- | --- |
| **Models** | Katalog, içerik, talep, sohbet, kullanıcı ve ayar verileri |
| **Controllers** | Ziyaretçi ve ekip işlemlerinin karşılanması, izin denetimi ve iş akışının başlatılması |
| **Services** | Asistan, bilgi tabanı, temsilci devri, e-posta, içerik işlemleri ve SEO kuralları |
| **Templates** | Jinja2 ile oluşturulan site ve ekip arayüzleri |
| **Static** | Etkileşimler, tasarım sistemi, görsel bileşenler ve fontlar |
| **Importers** | Önceki sistemden içerik ve eski bağlantı eşleştirmelerinin aktarılması |
| **Tests** | İş akışlarının geçici veritabanları ve izole servislerle doğrulanması |

Ürün kataloğu, sohbet ve talep yönetimi aynı veri modelleri üzerinden çalışır. Bu sayede müşteri asistanı katalogdaki güncel kayıtlardan yararlanırken, ziyaretçinin oluşturduğu talepler ekip çalışma alanına aktarılır.

## Teknoloji ve mühendislik yaklaşımı

| Alan | Yaklaşım |
| --- | --- |
| Backend | Python, Flask, SQLAlchemy |
| Veritabanı | Üretimde MySQL; izole testlerde SQLite |
| Arayüz | Jinja2, JavaScript, HTML, CSS |
| Asistan | OpenAI entegrasyonu, senaryo motoru ve belge/katalog tabanlı kaynak arama |
| Medya | WebP dönüşümü, ürün galerileri ve belge içerikleri |
| Arama görünürlüğü | Yapılandırılmış veriler, sitemap, canonical adresler ve eski bağlantı yönlendirmeleri |
| Doğrulama | Talep, sohbet, bildirim, izin ve içerik akışlarını kapsayan otomatik testler |

## Geliştirme kapsamı

Proje; veri modelleme, ziyaretçi arayüzü, içerik yönetimi, müşteri asistanı, canlı destek, e-posta bildirimleri, WordPress içerik geçişi ve canlı yayın süreçlerini kapsar. Amaç, şirketin ürünlerini tanıtmasının yanında müşteri iletişimini ve satış öncesi talep takibini de aynı sistem içinde yönetebilmesidir.
