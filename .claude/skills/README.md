# Beceriler (Skills)

Bu klasördeki beceriler, bu depoda açılan Claude Code oturumlarında otomatik yüklenir.

## Kendi becerilerim
| Beceri | Ne işe yarar |
|---|---|
| `instagram-marka-kiti` | Instagram profil/web logosu, öne çıkanlar, SSS/iletişim hikâyeleri, biyografi |
| `urun-gorseli-sadelestirme` | Sade 2048×2048 ürün görselleri ve Meta statik reklamları |
| `beceri-bul` | Bir iş için uygun beceriyi bulma, inceleme, ekleme |

## GitHub'dan alınanlar

| Kaynak (commit) | Lisans | Beceriler |
|---|---|---|
| [AgriciDaniel/claude-ads](https://github.com/AgriciDaniel/claude-ads) (`fc3908e`) | MIT | **Reklam (Meta/TikTok):** `ads` (ana), `ads-meta`, `ads-tiktok`, `ads-creative`, `ads-create`, `ads-generate`, `ads-photoshoot`, `ads-competitor`, `ads-budget`, `ads-plan`, `ads-audit`, `ads-landing`, `ads-math`, `ads-test`, `ads-report`, `ads-optimize`, `ads-dna`, `ads-research` |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) (`2bf95ed`) | MIT | **Pazarlama ve metin:** `copywriting`, `copy-editing`, `cro`, `ad-creative`, `social`, `image`, `offers`, `popups`, `emails`, `sms`, `marketing-psychology`, `product-marketing`, `influencer-marketing`, `ab-testing`, `content-strategy`, `launch`, `pricing`, `analytics`, `customer-research`, `competitors`, `video`, `marketing-ideas`, `lead-magnets` |
| [nexscope-ai/eCommerce-Skills](https://github.com/nexscope-ai/eCommerce-Skills) (`c5ba892`) | MIT | **Shopify ve e-ticaret:** `shopify-*` (17 adet), `product-description-generator`, `product-title-optimization`, `product-page-seo`, `product-launch-strategy`, `product-differentiation-shopify`, `profit-margin-calculator-shopify`, `ecommerce-*` (8 adet), `conversion-rate-optimization`, `customer-feedback-analysis`, `product-review-analysis`, `influencer-outreach`, `dropshipping-product-research` |
| [anthropics/skills](https://github.com/anthropics/skills) (`e4bb5d9`) | Klasördeki LICENSE.txt | **Tasarım:** `canvas-design`, `frontend-design`, `theme-factory` |

Lisans metinleri `_lisanslar/` klasöründe.

### Notlar
- Hepsi indirmeden önce tarandı: gizli karakter, `curl | bash`, dışarı veri gönderen script yok.
- Nexscope becerilerinin sonunda kendi sitelerinin reklam linki var, zararsız.
- `ads-generate` / `ads-photoshoot` görsel üretimi için bir görsel sağlayıcı API anahtarı ister; anahtarı asla depoya yazma.
- **Alınmayanlar:** `motiful/product-shots` (ürün fotoğraflarını tanınmayan ücretli bir dış servise gönderiyor ve ürünü AI ile yeniden çiziyor), marketingskills `ads` (claude-ads `ads` ile aynı isim). claude-ads'in isteğe bağlı Python motoru (`claude_ads_core`) dahil değil; beceriler onsuz da çalışır.
- Not: 10 nexscope becerisinde eksik olan `name/description` başlığı eklendi.
