# Sinyalbot 📈

![Yapay zekâ ile](https://img.shields.io/badge/built%20with-AI%20(vibe%20coding)-8a2be2) ![Python](https://img.shields.io/badge/python-3.14-3776ab) ![Test](https://img.shields.io/badge/tests-313%20passing-brightgreen) ![Lisans](https://img.shields.io/badge/license-all%20rights%20reserved-red)

🇬🇧 [English](README.md) · 🇹🇷 Türkçe

> 🤖 **Bu proje yapay zekâ ile "vibe coding" yöntemiyle yapıldı.** İşi düz Türkçe/İngilizce yönlendirdim: fikir, tasarım, kararlar, test ve geri bildirim bende. Kod ve testleri bir yapay zekâ kodlama asistanı (Claude Code) yazdı. Ayrıntı: [Nasıl yapıldı](#nasıl-yapıldı).

> ⚠️ **Yatırım tavsiyesi değildir.** Kişisel ve eğitim amaçlı proje. Hiçbir zaman emir göndermez. Kaynak kod gizlidir; bu depo bir vitrindir.

**Borsa İstanbul ve NASDAQ'ı izleyen, nadir ve sade dille "gir / girme / çık" sinyali gönderen kişisel bir Telegram botu. Her sinyalde grafik, tam zarar-kes seviyesi ve kuralın geçmiş kanıtı yer alır.**

<p align="center">
  <img src="images/telegram-signal.png" width="380" alt="Telegram sinyali, kanıt ve çıkış uyarısı">
</p>

## Ne yapar

- **Nadir, kanıta bağlı sinyal.** Bir kural ancak ayarlanmadığı yıllarda yapılan ileri yürüyen sınamayı geçerse sinyal gönderebilir. Geçemeyenler (ör. haber kırılımı) kapalıdır. Beklenti: piyasa başına yılda birkaç sinyal, günlük gürültü değil.
- **Sade mesaj:** ne oldu, ne yapmalı (ertesi açılışta al, stopun altında açılırsa *alma*), nerede zarar kes, ne kadar tut, neden dikkatli (piyasa filtresi, yaklaşan faiz/enflasyon/FOMC/CPI günleri).
- **Piyasa filtresi:** endeksin dağıtım günleri ve 200 günlük trendi rengi belirler: 🟢 güçlü, 🟡 fırsat, 🟠 dikkatli.
- **Pozisyon takibi:** `/aldim` ile aldığını kaydedersin; bot stop, 50 günlük ortalama, süre, piyasa rejimi ve hedefi izler, tek bir 🔴 ÇIK mesajı gönderir.
- **Kaçırılmayan uyarılar:** AL, SAT ve KÂR AL mesajları 🚨 bandıyla başlar, telefonu çaldırır ve sohbetin tepesine sabitlenir. Bülten, haber ve yapay zekâ yorumları sessiz gelir. Sabit, pozisyon kapanınca (`/sattim`) ya da sinyal alınmadıysa kuralın elde tutma süresi dolunca kalkar.
- **Kaçan tarama telafisi:** bilgisayar kapanışta uykudaysa kaçan işlem günleri (en çok 5) açılışta taranır, geç sinyaller ⏰ ile işaretlenir.
- **Seans saatleri:** `/saat` borsanın açık olup olmadığını, açılışa/kapanışa kalan süreyi (NASDAQ için Türkiye saatiyle) ve yaklaşan tatil/yarım günleri gösterir.
- **Canlı açıklamalar:** SEC 8-K (NASDAQ) ve KAP (Borsa İstanbul) bildirimleri aynı olay türlerine eşlenir; ayrıca haber akışları, sabah bülteni ve geçmiş sinyallerin nasıl gittiğini gösteren haftalık karne.
- **Yapay zekâ yorum katmanı ("karar kodda, yorumu Claude yapar"):** bot bir kutu klasörüne iş bırakır, zamanlanmış Claude masaüstü görevi kısa yorumu yazar (sinyal bağlamı, günün dikkat listesi, `/yorum` ile istenen teknik okuma), bot da Telegram'a iletir. Yapay zekâ hakkı biterse yalnız yorumlar gecikir, sinyaller kesilmez.
- **Masaüstü kontrol paneli:** her piyasa için aç/kapat anahtarı ve kaynak sağlığı.

<p align="center">
  <img src="images/signal-chart.png" width="640" alt="Kırılım seviyesi ve stoplu sinyal grafiği">
</p>
<p align="center">
  <img src="images/control-panel.png" width="560" alt="İki bot için kontrol paneli">
</p>

*Örnek, gerçek bir geçmiş Borsa İstanbul sinyalinin botun kendi koduyla yeniden oynatılmasıdır.*

## Nasıl yapıldı

- **Teknoloji:** Python, pandas/numpy, matplotlib, Yahoo fiyatları, SEC EDGAR, KAP, RSS, Telegram Bot API, tkinter. Ortak çekirdek + her piyasa için bir uyarlayıcı.
- **Süreç:** beyin fırtınası → yazılı tasarım → plan → önce test ile uygulama; bağımsız yapay zekâ kod incelemeleri ve gerçek geçmiş sinyalleri baştan sona (giriş mesajı → pozisyon → çıkış uyarısı) yeniden oynatan son denetim.
- **Şekillendiren dersler:** hisse listesindeki hayatta kalma yanlılığı, küçük örnek (kurallar "uyarılı kanıtlı" diye etiketli), KAP istek sınırı, canlı sinyal için önbellek tazeliği.
- **313 otomatik test**; sırlar yalnız git dışı `.env` dosyalarında.

## Durum

İki piyasada da kendi kullanımım için yerelde çalışıyor. Kaynak kod gizli.
