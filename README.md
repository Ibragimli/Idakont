# İDAKONT — statik sayt

İdakont Lojistik A.Ş. üçün bir səhifəlik statik sayt (HTML + CSS).
Köhnə ASP.NET MVC saytının (`IDAGroupMVC/`) dizaynına əsaslanır. Backend, baza və admin panel yoxdur.
Cloudflare Pages-də pulsuz yerləşdirmək üçün hazırlanıb.

## Quruluş

```
site/
  index.html     — bütün səhifə (türkcə)
  styles.css     — dizayn və mobil uyğunluq
  _headers       — Cloudflare üçün təhlükəsizlik və keş başlıqları
  images/
    logo.png     — loqo (menyu və favicon)
    hero.webp    — header-dəki gəmi fonu
    about.jpg    — Hakkımızda şəkli
    contact.png  — İletişim şəkli
```

Səhifənin bölmələri: **Ana Sayfa** (header), **Hizmetler**, **Hakkımızda**, **İletişim**, footer.
Əlaqə formasız işləyir: `mailto:` və `tel:` linkləri.

Xarici asılılıqlar yalnız CDN-dəndir: Google Fonts (Raleway) və Font Awesome 6 (ikonlar). Build mərhələsi yoxdur.

## Lokal baxış

`site/index.html` faylını iki kliklə brauzerdə açın.

Mobil görünüş üçün brauzerdə `F12`, sonra `Ctrl+Shift+M` basın.

## Məzmunu dəyişmək

Bütün mətnlər birbaşa `site/index.html` faylındadır:

| Nə | Harada |
|---|---|
| E-poçt | `info@idakont.com`. Bütün `mailto:` linklərində və görünən mətndə dəyişin |
| Telefon | `+902128710881`. `tel:` linklərində və görünən mətndə dəyişin |
| Ünvanlar | footer, `ADRES BİLGİSİ` bölməsi |
| Hakkımızda mətni | `id="hakkimizda"` bölməsi |
| Xidmət kartları | `id="hizmetler"` bölməsi |

Rənglər `site/styles.css` faylının əvvəlində, `:root` blokundadır.

Şəkli dəyişmək üçün eyni adla `site/images/` qovluğuna qoyun.
Böyük foto üçün təxminən 1920px en və `.webp` formatı tövsiyə olunur.

## Cloudflare Pages-ə yerləşdirmə

### Variant A: GitHub ilə (avtomatik yenilənmə)

1. Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**
2. `Idakont` repo-sunu seçin.
3. Ayarlar:
   - **Production branch:** `static-site`
   - **Framework preset:** None
   - **Build command:** boş qalır
   - **Build output directory:** `site`
4. **Save and Deploy**

Bundan sonra `static-site` branch-inə hər push saytı avtomatik yeniləyir.

### Variant B: əl ilə yükləmə

Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Upload assets** → `site` qovluğunun içindəkiləri yükləyin.

### Domeni bağlamaq

Pages layihəsi → **Custom domains** → **Set up a custom domain** → domeni yazın.
Domen Cloudflare-dədirsə, DNS qeydi avtomatik yaradılır.

## Branch-lər

- `master` — köhnə ASP.NET MVC layihəsi (dəyişdirilməyib)
- `static-site` — bu statik sayt
