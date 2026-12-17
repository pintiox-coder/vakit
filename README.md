# Vakit — destek ve gizlilik sitesi

Vakit: Namaz Vakitleri uygulamasının küçük, statik web sitesi. App Store'un istediği destek ve gizlilik
adresleri buradadır. Sunucu kodu, JavaScript, çerez, analiz aracı ya da dış kaynak (font, CDN) yoktur; tek bir
stil dosyası (`assets/site.css`) vardır.

## Sayfalar

| Adres | Dosya |
|---|---|
| pintio.net/vakit/ | `index.html` |
| pintio.net/vakit/destek/ | `destek/index.html` |
| pintio.net/vakit/gizlilik/ | `gizlilik/index.html` |
| pintio.net/vakit/kvkk/ | `kvkk/index.html` |
| pintio.net/vakit/en/ | `en/index.html` |
| pintio.net/vakit/en/support/ | `en/support/index.html` |
| pintio.net/vakit/en/privacy/ | `en/privacy/index.html` |

Bütün bağlantılar göreli olduğu için site hem `pintio.net/vakit/` hem `pintiox-coder.github.io/vakit/`
altında olduğu gibi çalışır.

Gizlilik, privacy ve KVKK sayfaları Vakit deposundaki `docs/gizlilik/` metinlerinin birebir HTML hâlidir.
Metin değişirse bu sayfalar da aynı metinle güncellenmelidir.

## pintio.net/vakit/ altına bağlamanın iki yolu

### (a) pintio.net başka bir yerde barındırılıyorsa

Bu klasörün içeriğini (`README.md` dışında her şey) oradaki sitenin `vakit/` klasörüne kopyalayın.
Başka bir ayar gerekmez.

### (b) pintio.net GitHub Pages'e bağlanacaksa

1. Bu klasörü GitHub'da `vakit` adlı bir depoya yükleyin ve depo ayarlarında **Pages** bölümünden
   "Deploy from a branch" → `main` / `(root)` seçin. Site önce `pintiox-coder.github.io/vakit/` adresinde açılır.
2. Alan adını **kullanıcı sitesine** verin: `pintiox-coder.github.io` adlı depoyu açın (yoksa oluşturun),
   ayarlarda **Pages → Custom domain** alanına `pintio.net` yazın.
3. Bundan sonra `vakit` proje sitesi kendiliğinden `pintio.net/vakit/` adresinden açılır. Bu depoya
   `CNAME` dosyası koymayın; alan adı yalnız kullanıcı sitesinde tanımlanır.
4. Alan adı sağlayıcınızın DNS ayarları:

   | Tür | Ad | Değer |
   |---|---|---|
   | A | @ | 185.199.108.153 |
   | A | @ | 185.199.109.153 |
   | A | @ | 185.199.110.153 |
   | A | @ | 185.199.111.153 |
   | AAAA | @ | 2606:50c0:8000::153 |
   | AAAA | @ | 2606:50c0:8001::153 |
   | AAAA | @ | 2606:50c0:8002::153 |
   | AAAA | @ | 2606:50c0:8003::153 |
   | CNAME | www | pintiox-coder.github.io |

5. DNS yayıldıktan sonra (birkaç dakika ile 24 saat arası) Pages ayarlarında **Enforce HTTPS** kutusunu işaretleyin.
   İsterseniz GitHub hesap ayarlarında (Pages → Verified domains) alan adını doğrulayın; başkasının bu alan adını
   kullanmasını engeller.
