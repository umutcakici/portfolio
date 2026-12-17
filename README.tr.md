# Umut Çakıcı

[English](https://github.com/umutcakici/portfolio/blob/main/README.md) · [Türkçe](https://github.com/umutcakici/portfolio/blob/main/README.tr.md) · [Portföyü aç](https://umutcakici.github.io/portfolio/?lang=tr)

**Ürün geliştirme ve otomasyon** · Belgrad, Sırbistan

Kullanıcı akışlarını tasarlıyor, Claude Code, Codex ve Gemini ile geliştirmeyi yönlendiriyorum. Sonucu kendim deniyor ve neyin yayımlanacağına karar veriyorum.

## [Popustomat](https://umutcakici.github.io/portfolio/?lang=tr#popustomat)

Sırbistan’da web ve Telegram üzerinden fiyat takibi için Popustomat’ı geliştirdim. Kullanıcı bugünkü fiyatı önceki en düşük fiyatla karşılaştırıp bir hedef belirleyebiliyor.

Fiyat toplamayı ve ürün başlıklarının çevirisini otomatikleştirdim. Çeviri model kodunu ya da ölçü birimini değiştirirse özgün başlık kalıyor. Böylece 50 mm’lik bir parça 50 cm diye görünmüyor.

<a href="assets/history.png"><img src="assets/history.png" alt="Fiyat geçmişi. Örneğin bir kulaklığın önceki en düşük fiyatı 2.944 dinardı. Son kayıtta 2.277 dinara düştü." width="760"></a>

Örneğin bir kulaklığın önceki en düşük fiyatı 2.944 dinardı. Son kayıtta 2.277 dinara düştü.

Dil ve para birimini ayrı tuttum. Belgrad’da arayüzü İngilizce kullanan biri fiyatı dinar cinsinden, yaklaşık karşılığını da avro olarak görebiliyor.

<a href="assets/mobile.png"><img src="assets/mobile.png" alt="İki para birimi. Mobilde dinar fiyatının altında yaklaşık avro karşılığı görünüyor." width="215"></a> <a href="assets/target.png"><img src="assets/target.png" alt="Hedef fiyat. Televizyon 32.999 dinar. Hedef fiyatı 29.600 dinar olarak kaydettim." width="215"></a> <a href="assets/services.png"><img src="assets/services.png" alt="Belgrad çıkışlı uçuşlar. Air Serbia teklifini Hizmetler’e koydum. Kartta reklam etiketi ve dış bağlantı var." width="215"></a>

Air Serbia teklifini Hizmetler’e koydum. Kartta reklam etiketi ve dış bağlantı var.

[Canlı site](https://popustomat.com/) · [Telegram Mini Uygulaması](https://t.me/Popustomat_bot)

## [Sıhhiye](https://umutcakici.github.io/portfolio/?lang=tr#sihhiye)

Sıhhiye’yi ileri yaştaki kişilerin ve ailelerinin hesap açmadan, çevrimdışı ilaç takibi yapabilmesi için tasarladım. Aynı ilacı arayınca farklı boylarda kutular çıkabiliyor. Bu yüzden saat seçiminden önce bir kontrol ekledim. Kullanıcı, adı ve dozu elindeki kutuyla karşılaştırıp onaylıyor.

<a href="assets/search.png"><img src="assets/search.png" alt="Benzer adlar. Aynı aramada 20 ve 30 tabletlik kutular çıkıyor." width="215"></a> <a href="assets/confirmation.png"><img src="assets/confirmation.png" alt="Kutuyla karşılaştırma. Kullanıcı onay vermeden önce adı ve dozu kutudaki bilgilerle karşılaştırıyor." width="215"></a> <a href="assets/schedule.png"><img src="assets/schedule.png" alt="Hatırlatma saatleri. Webde saat seçilebiliyor. Bildirim almak için telefon uygulaması gerekiyor." width="215"></a>

Webde saat seçilebiliyor. Bildirim almak için telefon uygulaması gerekiyor.

Mobil uygulama kapalı betada. Açık depoda SQLite katalog şeması ve küçük bir metin eşleştirme pilotu var. Pilot, kamerayla tanıma başarısını ölçmedi.

[Open Core](https://github.com/umutcakici/sihhiye-open-core) · [SQLite şeması](https://github.com/umutcakici/sihhiye-open-core/blob/main/schemas/medication_catalog_schema.sql) · [BİLGE 1B pilotu](https://github.com/umutcakici/sihhiye-open-core/blob/main/benchmarks/bilge_1b_pilot_2026-12-14.md)

Popustomat ekranları 17 Aralık 2026’da canlı siteden alındı. Fiyatlar o ana ait. Sıhhiye ekranları yerel web sürümünden, deneme verileriyle alındı.

---

[E-posta](mailto:umutcakicix@outlook.com) · [GitHub](https://github.com/umutcakici) · [Portföy](https://umutcakici.github.io/portfolio/?lang=tr)

Yapay zekâ desteğiyle yazılan taslaklar düzenlendi ve kontrol edildi. Bilge ile geliştirilmiştir — <https://bilge.gov.tr/license>
