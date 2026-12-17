# Müşteri ve ekip akışları

[Proje sunumuna dön](../README.md)

## Üründen fiyat talebine

```mermaid
flowchart LR
    Product[Ürün keşfi] --> Basket[Teklif sepeti]
    Basket --> Request[Talebin kaydedilmesi]
    Request --> Inbox[Talep çalışma alanı]
    Request --> Notice[İlgili kişilere e-posta]
    Inbox --> Assign[Sorumlu atama ve takip]
    Assign --> Archive[Tamamlama ve arşiv]
```

Ziyaretçi ürünleri ve adetleri tek talepte toplayabilir. Ekip; talep türünü, ürünleri, müşterinin paylaştığı iletişim bilgisini ve sürecin durumunu aynı kayıtta görür. Talep bir çalışana atanabilir; öncelik, takip tarihi ve iç notlar süreç boyunca güncellenebilir.

## Asistandan canlı temsilciye

![Kurgusal bilgilerle canlı destek görünümü](screenshots/live-support-demo.png)

*Bu görseldeki kişi ve e-posta bilgileri temsili olarak değiştirilmiştir. Telefonlar maskelidir ve gerçek IP bilgisi gösterilmez.*

```mermaid
flowchart TD
    Question[Ziyaretçinin sorusu] --> Assistant[Müşteri asistanı]
    Assistant --> Sources[Katalog ve bilgi tabanı]
    Sources --> Answer[Kaynaklara dayalı yanıt]
    Assistant --> Lead[Teklif veya servis talebi]
    Assistant --> Human[Canlı temsilci isteği]
    Human --> Waiting[Bekleyen görüşmeler]
    Human --> Notification[Ekibe e-posta bildirimi]
    Waiting --> Agent[Temsilcinin görüşmeyi devralması]
    Agent --> History[Mesaj geçmişi ve görüşme arşivi]
```

Temsilci, önceki mesajları görerek konuşmaya devam edebilir. Bekleyen görüşmeler ve müsait temsilciler, işin ekip içinde takip edilmesine yardımcı olur. Görüşme tamamlandığında mesaj geçmişi korunarak arşivlenir.

## Bildirimlerin rolü

| Olay | Desteklenen bildirim |
| --- | --- |
| Yeni fiyat veya teklif talebi | Tanımlı satış alıcılarına e-posta |
| Teknik servis talebi | İlgili servis alıcılarına e-posta |
| İletişim formu veya sohbet talebi | Talep türüne göre tanımlı alıcılara e-posta |
| Canlı temsilci isteği | Görüşmeyi takip edecek ekibe e-posta |
| Çalışana talep atama | Bildirim tercihi açıksa ilgili çalışana e-posta |

Bildirim sistemi, ilgili alıcılar ve gönderim hesabı yapılandırıldığında çalışır. E-posta talebin yerine geçmez: kayıt panelde tutulur ve gönderim sonucu ayrıca izlenir. Gönderim sorunları görülebilir, uygun talepler için yeniden gönderim yapılabilir.
