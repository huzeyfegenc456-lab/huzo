---
name: "instagram-marka-kiti"
description: "Bir markanın (çoğunlukla Shopify mağazası) Instagram profil logosu, web logosu, öne çıkanlar kapakları, SSS/iletişim/video hikâyeleri, biyografi ve isim alanını hazırlarken kullan."
---

# Instagram Marka Kiti

Kullanıcı birden fazla markası için (Rüya Çiçekleri, HeyGidiGift, sıradaki: myhoneyskin) Instagram tarafını baştan sona hazırlatıyor. Türkçe ve samimi konuş ("kanka" diye hitap ediyor). Bu iki markada öğrenilenleri uygula.

## 1. Markayı tanı (soru sormadan önce)
- Shopify bağlıysa: `get-shop-info`, ardından ürünler ve koleksiyonlar için `graphql_query` (`products(first:50){nodes{title}} collections{nodes{title}}`).
- Tema renk ve fontları: `themes(roles:[MAIN])` ile tema id'sini bul. Ardından `theme_bash` ile şunları çek:
  - `grep -n -iE 'font|color' config/settings_data.json`
  - `grep -rhoiE '#[0-9a-f]{6}' assets/*.css sections snippets | sort | uniq -c | sort -rn | head -60`
  - `grep -rhoiE 'fonts.googleapis.com[^"]+' layout snippets sections`
- SSS, kargo ve iade bilgilerini sitedeki gerçek metinden al, asla uydurma.
- Kullanıcının elinde bir logo varsa (yüklediği görsel) onu temel al, kendi kafana göre yeniden çizme.
- Sonra en fazla 3-4 kısa soru sor: stil, öne çıkan başlıkları, video görselinin amacı.

## 2. Kullanıcının sevdikleri ve sevmedikleri
- **Sitenin renklerini ve fontlarını kullan.** Tek renge boğma. Her hikâyeye siteden kendi rengini ver (mor, mavi, pembe, bordo, kahve, gri gibi). Zeminler açık ve sakin tonlarda olsun, doygun pembe göz yoruyor.
- **Logoyu her hikâyeye koyma.** Altta sadece küçük bir `@kullaniciadi` yeterli.
- **Hikâyeler aynı aileden olsun ama birebir aynı olmasın.** Ortak olanlar: başlık fontu, küçük etiket ("SIK SORULANLAR · 1/5"), köşe yuvarlaklığı. Farklı olanlar: yerleşim (sola yaslı, ortalı, yan yana kutular, büyük karolar) ve her konuya özel ikon.
- **İnce çizgi istemiyor.** İkonlar kalın ve dolgun olsun. Profil logosu ile kapakları gerçek boyutta (110px ve 40px daire) önizleyip göster.
- **Profil logosu tercihi:** Beyaz kenarlı (die-cut) ve hafif eğik "çıkartma" stili, açık zemin, yumuşak gölge. Rüya Çiçekleri'nde bunu seçti. Seçenekleri karşılaştırma görseliyle sun.
- **Uzun yazılı yatay logo profil dairesinde okunmaz.** Ya sadece sembol kullan, ya da üstte ikon, altta yazıyı ikiye bölüp alt alta koy. Kullanıcı yazı da isteyebilir, sor.
- **SSS'leri öne çıkanlara koyuyor.** Bu yüzden 4:5 değil, 9:16 (1080×1920) hazırla.

## 3. Teslim edilecekler
- **Öne çıkanlar kapakları:** 1080×1920 PNG. İkon tam ortada, Instagram'ın ortadaki daire kırpmasının içinde.
- **Hikâyeler:** 1080×1920. Güvenli alan: üstten 250px, alttan 340px boşluk bırak.
  - **İletişim:** WhatsApp, e-posta, web sitesi, Instagram DM ve ilçe/şehir konumu (güven veriyor).
  - **Yapım/video:** "İzlemek için bağlantıya dokun" yazısı ve aşağı ok. Altını bağlantı çıkartması için boş bırak. YouTube logosunu kendin çizme; kullanıcı resmi logoyu gönderirse yerleştir.
  - **SSS:** 5 soru, cevaplar siteden.
- **Instagram profil logosu:** 1080×1080 PNG. Daire dışına taşan piksel olmadığını kodla kontrol et.
- **Web logosu:** Şeffaf PNG (yüksek çözünürlük) ve SVG. SVG'de yazıyı fontTools ile path'e çevir. Gerekirse koyu zemin için açık renkli versiyonunu ve favicon'unu da hazırla.
- **Paketleme:** Hepsini zip'le, klasörlere ayır, önce bir karşılaştırma ya da önizleme görseli gönder.
- **Biyografi:** 150 karakter sınırı var, UTF-16 ile say. 3 seçenek sun. Ne sattığını, güven unsurlarını (ücretsiz kargo, kapıda ödeme, konum) ve bir çağrı içersin.
- **İsim alanı:** Aranabilir anahtar kelimeleri ekle, 64 karakter sınırı var (örnek: `Rüya Çiçekleri | Şönil Çiçek & Hediye`). Kısa sürede sık değiştirilemediğini hatırlat.
- **Abartılı iddialar:** "10.000+ müşteri" gibi bir iddiayı `ordersCount` ile kontrol et. Kalıcı "sınırlı süre %50 indirim" gibi ifadelerde Türkiye'deki 30 gün en düşük fiyat kuralını hatırlat (hukuk tavsiyesi olmadığını belirt).

## 4. Teknik notlar (bunlar sorun çıkardı)
- **Türkçe karakter:** Fontsource'taki Fredoka'da Ğ ğ İ Ş ş yok, başka fonta düşüyor. Nunito (800/900), DM Sans, Gabarito ve DynaPuff sorunsuz. Yeni bir font kullanmadan önce "ÇçĞğİıÖöŞşÜü İLETİŞİM" test satırını render edip bak.
- **Fontlar:** Shell'den Google Fonts'a erişim engelli. `npm pack @fontsource/<ad>` ile indir, paketin CSS'ini `file://` ile bağla.
- **Render:** Playwright'ı pip ile kur. `chromium.launch(executable_path='/usr/bin/google-chrome', args=['--allow-file-access-from-files'])` kullan. `document.fonts.ready` bekle ve taşma kontrolü yap (`scrollHeight > clientHeight`).
- **Çıkartma kenarı:** PIL'de alfa kanalını `GaussianBlur(pad*0.55)` sonra eşikle genişlet. `MaxFilter` köşeli kenar yapıyor.
- **Kontrol:** Teslimden önce karşılaştırma görseli üretip kendin bak: taşma, örtüşme, Türkçe harfler, daire kırpması.
- **Design tuvali:** Kullanıcı düzenleyecekse Design artifact'ı kullanılabilir. Asıl istediği ise indirilebilir PNG ve zip.

## 5. Önceki markalar (referans)
- **Rüya Çiçekleri** (ruyacicekleri.com.tr): Şönil çiçek kitleri ve hediyeler.
  - Renkler: bordo #6E1F3A, pudra #F6F0F3, logo kırmızısı #A1012A, mor #7520B3, mavi #15539A, pembe #D91A75, kahve #8A4B2A.
  - Profil logosu: kullanıcının kendi buket logosundan yapılan çıkartma stili.
  - Hikâyeler: her biri farklı renkte, başlıklar Nunito, metinler DM Sans.
- **HeyGidiGift** (heygidigift.com): Oyuncak ve hediye.
  - Stil: mor zemin, sarı butonlar, kalın lacivert kontur ve alt gölge, ayıcık maskot.
  - Fontlar: başlıklarda DynaPuff, metinlerde Nunito.
  - SSS'de kullanıcının kendi S/C düzeni (soru mor kutuda, cevap beyaz kutuda).