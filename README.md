# Konya Ereğli

Konya'nın Ereğli ilçesini tanıtan bir web sitesi: ilçenin tarihi, gezilecek yerleri ve kirazı.
Web Teknolojileri dersi dönem ödevi (Seçenek A, bireysel).

**Öğrenci:** Kaan Yücel

**Canlı site:** https://kaanyucel42.github.io/konya-eregli/

## Sayfalar

| Sayfa | Dosya | İçerik |
|---|---|---|
| Ana Sayfa | `index.html` | Giriş, ilçe hakkında rakamlar, diğer sayfalara kartlar, kiraz |
| Tarih | `tarih.html` | Adın kökeni, dönemler tablosu, eski fotoğraflar |
| Gezilecek Yerler | `gezilecek-yerler.html` | İvriz Kaya Anıtı, İvriz Barajı, Akgöl, tren garı, Ulu Cami, Kore Parkı |
| İletişim | `iletisim.html` | İletişim formu, ulaşım bilgileri |
| Teşekkürler | `tesekkurler.html` | Form gönderilince açılan sayfa |

Her sayfada aynı üst menü ve alt bilgi var; açık olan sayfanın menü bağlantısı kırmızı görünür.

## Kullanılan Teknolojiler

Sadece **HTML5** ve **CSS3** kullanıldı, JavaScript yok.

- Anlamsal etiketler: `header`, `nav`, `main`, `section`, `article`, `aside`, `figure`, `figcaption`, `footer`
- Tablo (`table`, `caption`, `thead`, `tbody`, `th scope`), tanım listesi (`dl`), sıralı liste (`ol`)
- Form: `required`, `minlength`, `type="email"`, `select`, `radio`, `fieldset` / `legend`;
  form gönderilince `action="tesekkurler.html"` ile teşekkür sayfası açılır
- CSS: değişkenler, Grid, Flexbox, `grid-column: span 2` ile geniş kart, `::after` ile isim zinciri okları,
  CSS ile çizilmiş kiraz, `filter: sepia()` ile eski fotoğraflar, `@media` ile tablet ve telefon uyumu
- Fontlar: Bitter (başlıklar) ve Source Sans 3 (metinler), Google Fonts

## Tasarım

- Logo, Ereğli tren garının üzerindeki "EREĞLİ" tabelasından esinlendi (çift çizgili çerçeve).
- Ana renk Ereğli kirazından gelen kiraz kırmızısı, ikinci renk ovayı hatırlatan buğday sarısı.
- Eski fotoğraflar kartpostal gibi beyaz çerçeveli ve hafif sepya tonlu.

## Fotoğraflar

Fotoğraflar Wikimedia Commons'tan alındı, her fotoğrafın altında fotoğrafçısı ve lisansı yazıyor.

| Dosya | Fotoğrafçı | Lisans |
|---|---|---|
| `images/ulu-cami.jpg` | Guneyyy1453 | CC BY-SA 4.0 |
| `images/tren-gari.jpg` | Seyhan668 | CC BY-SA 4.0 |
| `images/ivriz-kabartmasi.jpg` | Klaus-Peter Simon | CC BY 3.0 |
| `images/ivriz-baraji.jpg` | Klaus-Peter Simon | CC BY 3.0 |
| `images/ivriz-vadisi.jpg` | Mark Landon | CC BY 4.0 |
| `images/akgol-flamingolar.jpg` | Ekrem07 | CC BY-SA 4.0 |
| `images/akgol-havadan.jpg` | Ekrem07 | CC BY-SA 4.0 |
| `images/kore-parki.jpg` | Nedim Ardoğa | CC BY-SA 3.0 |
| `images/istasyon-acilisi-1904.jpg` | Bilinmiyor | Kamu malı |
| `images/istasyon-caddesi-1920.jpg` | Bilinmiyor | Kamu malı |

## Klasör Yapısı

```
├── index.html
├── tarih.html
├── gezilecek-yerler.html
├── iletisim.html
├── tesekkurler.html
├── css/
│   └── stil.css
├── images/        fotoğraflar
└── README.md
```
