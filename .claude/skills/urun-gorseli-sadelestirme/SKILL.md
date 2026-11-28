---
name: "urun-gorseli-sadelestirme"
description: "HeyGidiGift gibi Shopify mağazalarında bir ürünün site görsellerinden sade, sayfa rengine uyumlu 2048×2048 ürün görselleri veya Meta statik reklamları hazırlarken kullan."
---

# Ürün Görseli Sadeleştirme (+ Meta statik reklam)

Kullanıcı Türkçe ve samimi konuşur ("kanka"). Marka: HeyGidiGift (heygidigift.com). Renkler: ink #1B1340, mor #4B2FC9, sarı #FFC83D, metin #4A4466. Fontlar: başlık DynaPuff, gövde Nunito.

## 1. Ürünü ve sayfayı tanı
- Ürün verisi: tarayıcıda `fetch(location.pathname + '.js')` → başlık, fiyat, varyantlar, medya listesi, açıklama. Görsellerdeki tüm yazılar SADECE bu açıklamadaki bilgilere dayanmalı.
- Sayfa zemin rengi: `getComputedStyle(document.querySelector('section.product-section')).backgroundColor`. Görsel zeminini bunun bir ton açığı yap, gölgeleri de aynı renk ailesinden seç (mor gölge yeşil sayfada kötü durur). Örnek: tablo #FBEDEF → #FDF6F7, yılan #EFF5E4 → #F7FAF0, ZipStringer #EEF3FF → #F6F8FF.
- Stok durumunu kontrol et ("Mevcut değil" yazan modeli reklamda öne çıkarma).

## 2. Görselleri çalışma alanına al
- Bulut kabuğu cdn.shopify.com'a erişemez (403). Kullanıcının bilgisayarındaki klasör izni de reddedilebilir.
- Çalışan yol: yerleşik tarayıcıda görselleri fetch et, canvas ile JPEG 0.95'e çevir, base64'ü `window.__x` içinde birleştir ve indeksleri kaydet. Sonra 240.000 karakterlik parçalar hâlinde döndür (`'X00|'+slice+'|E'`). Büyük sonuçlar /tmp/claude-tool-results/ altına kaydedilir. Regex ile parçaları toplayıp çöz. Tek parça satır içi gelirse sonuna `'#'.repeat(230000)` ekleyip tekrar iste.
- Önce 900px'lik küçük bir kontakt sayfası çekip görsellere göz at, sonra sadece gerekenleri tam çözünürlükte al.

## 3. Büyütme ve kesim
- Büyütme: `pip install spandrel` (torch'u da getirir). Model: github releases'tan `realesr-general-x4v3.pth`. Kaynağı 256px karolar hâlinde 4x büyüt, sonra /2 ile 2x kaydet. 1254px'lik görsel CPU'da yaklaşık 20 saniye sürer.
- Kesim: `rembg` (`isnet-general-use`; gerekirse `u2net` ile max). Maskede connected components ile nesneleri ayır. Etiket, ok ve yazıları bileşen seçimiyle dışarıda bırak.
  - Delikli maskede (şeffaf ürün, kırmızı ağ deseni) floodfill ile delikleri doldur.
  - Dışarı taşan ince ipleri MORPH_OPEN (31px) ile at.
  - Kare çerçeveli ürünlerde (tablo) kenarları gradyan profiliyle yakala; minAreaRect veya hull duvara taşar.
  - Kutu kenarında kalan koyu yeşil duvar pikselleri: G-R>6 olan pikselleri kenar bandından sil, ince artıkları 9px opening ile temizle.
- Fotoğraf panellerini (kolaj karoları) arka plan rengine göre bileşen analiziyle bul. Sadece üstünde yazı olmayan karoları kullan.

## 4. Tasarım (HTML + Chrome screenshot)
- Playwright ile /usr/bin/google-chrome kullan. Ürün görseli 2048×2048; reklamda 1080×1350 ve 1080×1920, device_scale_factor 2.
- Fontlar: `npm pack @fontsource/dynapuff @fontsource/nunito`. unicode-range'e mutlaka U+0131 ekle (latin dosyasında). Latin-ext aralığını U+0100-0130,U+0132-024F yap. Aksi hâlde "ı" yedek fonttan gelir.
- Kullanıcının sevdikleri: sade zemin, büyük net başlık, küçük eyebrow etiketi, sarı "pill", beyaz kartlar, numaralı adımlar.
- TEKRARDAN KAÇIN: aynı kesim fotoğrafı birden fazla görselde kullanma. Her görselin ayrı bir işi olsun: varyant 1, varyant 2 (farklı yerleşim ve başlık), nasıl oynanır, neler yapılır, her yerde/kullanım, kutu içeriği, bilmen gerekenler.
- Mevcut görsellerdeki yazısız fotoğrafları ve ikonları da kullan, ama baskılı yazıyı veya logoyu kesip kullanma.
- Ürünü yeniden çizme veya AI ile değiştirme; satıcının kendi fotoğrafını kes, büyüt, yerleştir.
- Her render'dan sonra önizlemeyi kontrol et: taşma (kenar piksel kontrolü), başlıkla çakışma, boşluk dengesi, telefonda okunur yazı boyutu.

## 5. Meta statik reklam
- Format: akış için 4:5 (1080×1350), Stories/Reels için 9:16 (1080×1920). 9:16'da üst ~270px ve alt ~370px'e önemli yazı koyma.
- İki farklı konsept ve iki farklı teklif hazırla (A/B testi için). Fiyat yazma.
- Altta: Ücretsiz kargo · Kapıda ödeme · 14 gün iade çipleri ve sarı CTA.
- Logo: sitedeki header SVG'si (eb-logo-…svg), beyaz yuvarlak çip içinde.

## 6. Dürüstlük ve risk kontrolleri (her seferinde)
- "X alana X bedava" gibi teklifleri fiyatlarla doğrula. Tutmuyorsa yazma; fiyat düzeltmesi veya doğru ifade öner (ör. "%40'a varan indirim" üstü çizili fiyata göre tutuyorsa).
- Örümcek Adam, Shark Tank, "1 milyon müşteri", başka markanın yorumları ve sitedeki iade süresiyle çelişen garanti gibi unsurları yeni görsellere taşıma; kullanıcıya kısaca belirt.
- Görsellerdeki parça sayısı ve kutu içeriği gibi bilgilerin site metniyle tutarlı olup olmadığını kontrol et, çelişkiyi bildir.

## 7. Teslim
- JPG kalite 93, subsampling 0. Dosya adları `urun-01-...jpg`. Hepsi bir zip'te.
- Sayfa renginde bir mockup üretip kontrol et.
- Shopify bağlıysa yüklemeyi ve varyant görseli atamayı teklif et.