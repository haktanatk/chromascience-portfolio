# Proje mimarisi

[Proje sunumuna dön](../README.md)

ChromaScience; katalog, içerik, sohbet ve talep yönetimini aynı uygulama içinde bir araya getiren, servis katmanıyla ayrıştırılmış bir Flask projesidir.

## Katmanlar

```mermaid
flowchart TD
    Visitor[Ziyaretçi arayüzü] --> Controllers[Controller katmanı]
    Team[Ekip çalışma alanları] --> Controllers
    Controllers --> Services[Servis katmanı]
    Services --> Models[Veri modelleri]
    Models --> Database[(MySQL)]
    Services --> Assistant[Senaryo motoru ve yapay zeka]
    Services --> Knowledge[Katalog ve bilgi tabanı]
    Services --> Notifications[E-posta bildirimleri]
```

| Bölüm | İçerik |
| --- | --- |
| Uygulama fabrikası | Uygulama bileşenlerinin ve modüllerin bir araya getirilmesi |
| Models | Ürünler, markalar, kategoriler, sayfalar, talepler, sohbetler ve kullanıcılar |
| Controllers | Formlar, katalog sayfaları, ekip işlemleri ve uygulama etkileşimlerinin karşılanması |
| Services | Chatbot, kaynak arama, canlı destek, e-posta, medya ve içerik kuralları |
| Templates | Ziyaretçi ve ekip ekranlarının Jinja2 ile oluşturulması |
| Static | Ortak tasarım sistemi ve JavaScript etkileşimleri |
| Importers | Önceki içerik yapısının ve bağlantıların yeni modele taşınması |
| Tests | İzole veriler ve dış servis yerine kullanılan test nesneleriyle doğrulama |

## Birlikte çalışan iş alanları

**Katalog:** Ürünler marka ve kategori bilgileriyle ilişkilidir. Teknik özellikler, belgeler, görseller ve ilgili ürünler aynı ürün kaydı etrafında sunulur.

**İçerik:** Kurumsal sayfalar, hizmetler, teknik rehberler ve menü yerleşimi düzenlenebilir. Teknik rehberler ilgili ürün ve kategorilerle bağlanabilir.

**Müşteri iletişimi:** Formlar, teklif sepeti ve sohbet akışı talep kaydı oluşturabilir. Sohbet oturumları temsilciye devredilebilir; talep ve görüşme geçmişleri ayrı sorumluluklarla tutulur.

**Bilgi tabanı:** Güncel katalog ve şirket bilgileri, eklenen belgelerle birlikte müşteri asistanının kaynaklarını oluşturur. Kaynak arama ve yanıt oluşturma ayrı adımlar olarak ele alınır.

**Bildirimler:** Talep türü ve sorumlu ataması bildirim alıcılarını belirler. Gönderim sonucu kayıtta izlenir; ileti gönderilemese de talep kaydı korunur.

**Analiz:** Sayfa ve ürün görüntülemeleri, aramalar, sepete eklemeler ve fiyat talepleri dönemsel raporlarda bir araya getirilir. Böylece katalog ilgisi ile talep oluşturma adımları birlikte değerlendirilebilir. [Analiz alanı ve katkıları](ANALYTICS.md).

## Arayüz yaklaşımı

Ziyaretçi ekranları ürün keşfi ve talep oluşturmayı, ekip ekranları ise takip ve iş paylaşımını öne çıkarır. Ortak tasarım dili, mobil uyumluluk ve içerik önizlemesi bu iki kullanımın tutarlı kalmasını sağlar.

## Doğrulama

Otomatik testler; rol ve izinler, talep yaşam döngüsü, chatbot soruları, temsilci devri, bildirim davranışı, içerik önizlemesi ve bağlantı yönlendirmelerini kapsar. Gerçek müşteri kayıtları ve gönderim hesapları test verisi olarak kullanılmaz.
