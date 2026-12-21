# 🌿 YeşilKiler AI — Akıllı Mutfak & Sıfır Atık Platformu

YeşilKiler AI; mutfağınızdaki gıdaları takip etmenizi, son tüketim tarihi yaklaşan ürünleri zamanında değerlendirmenizi ve gıda israfını azaltmanızı sağlayan, tamamen tarayıcıda çalışan tek dosyalık bir web uygulamasıdır.

🔗 **Canlı demo:** https://tambolatf-lgtm.github.io/yesilkiler-ai/

## ✨ Mevcut (çekirdek) özellikler

- **Gıda Tara & Ekle:** Kamera ile fotoğraf çekme / fotoğraf yükleme, örnek mutfak sahneleri, market fişi (OCR) simülasyonu, sesli ve doğal dil komutu ile Türkçe ürün ayrıştırma.
- **AI Ayrıştırma & Tazelik Sonuçları:** Tespit edilen ürünleri seçme, miktar, saklama alanı ve son tüketim tarihini düzenleyip kilere kaydetme.
- **Akıllı Kilerim:** Saklama alanına ve aciliyet durumuna göre filtreleme, arama, dondurucuya aktarma (+60 gün), tüketildi / silme, hızlı manuel ürün ekleme, acil ürün uyarı şeridi.
- **Akıllı Alışveriş Listesi:** Kilerde zaten bulunan ürünler için çift alım uyarısı.
- **Sıfır Atık Tarifler:** Kilerdeki öncelikli ürünlere göre tarif önerileri, tarif detayı, "Tarifi Yaptım", eksik malzemeleri listeye ekleme.
- **Etki Raporum:** Su, karbon, enerji ve bütçe tasarrufu, haftalık grafik, kategori dağılımı, rozetler, paylaşılabilir / yazdırılabilir sürdürülebilirlik karnesi.

## 🆕 Bu sürümde eklenen özellikler (v4.0)

1. **Akıllı Haftalık Menü Planlayıcı:** Son tüketim tarihi yaklaşan ürünleri haftanın ilk günlerine öncelikli yerleştiren 7 günlük × 3 öğünlük menü. Öğün değiştirme, başka öneri getirme, eksik malzemeleri alışveriş listesine ekleme ve menüyü yazdırma.
2. **Saklama & Tazelik Rehberi:** 23 gıda için buzdolabı / derin dondurucu / kiler raf ömürleri, en iyi saklama yeri, etilen bilgisi, saklama ipuçları ve sıfır atık kurtarma fikirleri; arama ve kategori filtresi.
3. **Hızlı Şablonlar (Hazır Ürün Paketleri):** Kahvaltılık, sebze, meyve, kiler temelleri, süt ürünleri ve protein paketlerini tek tıkla, gerçekçi raf ömürleriyle kilere ekleme (kilerde zaten olanlar atlanır).
4. **Akıllı Alışveriş Senkronizasyonu:** Süresi dolan / bugün-yarın bitecek ürünleri öneri olarak gösterme ve işaretlenen ürünleri **"Satın Alındı → Kilere Ekle"** ile tek tıkla kilere aktarma.
5. **Veri & Yedekleme Merkezi:** JSON yedek indirme, JSON yedekten geri yükleme, kileri CSV (Excel uyumlu) olarak indirme ve son tüketim tarihlerini takvim hatırlatıcısı (.ics) olarak dışa aktarma.
6. **Koyu Tema, Ürün Düzenleme, Sıralama ve Klavye Kısayolları:** Kalıcı koyu tema, kilerdeki ürünleri düzenleme, SKT / tazelik / isim / kategoriye göre sıralama, `1-6`, `/`, `N`, `A`, `D`, `Esc` kısayolları.

## 🛠️ Düzeltilen hatalar

- Gece 00:00–03:00 arasında tarihlerin bir gün geri hesaplanması (UTC dönüşümü) düzeltildi.
- Tüm ürünler silindiğinde sayfa yenilenince demo verilerin geri gelmesi düzeltildi.
- Tespit edilen ürünlerde seçim kaldırıldığında seçimin geri gelmesi ve elle değiştirilen son tüketim tarihinin sıfırlanması düzeltildi.
- Sesli/doğal dil komutlarında virgülle sayılan ürünlerin atlanması ve "somon ekmek" ifadesinde miktarın "1 somon" olması düzeltildi.
- API anahtarı olmadan yapılan ve konsola 403 hatası düşüren yapay zekâ istekleri kaldırıldı (yerel analiz/tarif motoru doğrudan kullanılır).
- Tarif üretiminde yerel yedek tariflerin listeyi sürekli büyütmesi ve en acil ürünler yerine kilerdeki ilk ürünlerin seçilmesi düzeltildi.
- "Demo Sıfırla" sonrası filtre butonlarının eski durumda kalması düzeltildi; yanlışlıkla sıfırlamaya karşı onay eklendi.
- Haftalık grafikte gün etiketlerinin gerçek günlerle uyuşmaması düzeltildi.
- Eksik favicon nedeniyle oluşan 404 hatası giderildi.
- Kullanıcı tarafından girilen metinler için HTML kaçışı (güvenlik) eklendi.

## 🚀 Çalıştırma

Kurulum gerekmez. `index.html` dosyasını tarayıcıda açmanız yeterlidir. Veriler yalnızca kendi tarayıcınızda (localStorage) saklanır.

Yerel sunucu ile denemek için:

```bash
python3 -m http.server 8000
# ardından http://localhost:8000 adresini açın
```

## 🧱 Teknolojiler

HTML, JavaScript, Tailwind CSS (CDN), Font Awesome, Inter yazı tipi. Sunucu gerektirmez; GitHub Pages üzerinde yayınlanır.
