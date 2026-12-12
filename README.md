# erenkeles uygulama sayfaları (GitHub Pages)

Her uygulamanın gizlilik ve destek sayfaları. Adres:
`https://erenkeles47.github.io/cinetrack-site/`

| Uygulama | Klasör | Gizlilik politikası |
| --- | --- | --- |
| CineTrack | `cinetrack/` | `/cinetrack-site/cinetrack/` |
| Bead Sort (Boncuk Sırala) | `bead-sort/` | `/cinetrack-site/bead-sort/` |

## CineTrack

- Gizlilik politikası: `cinetrack/index.html` → https://erenkeles47.github.io/cinetrack-site/cinetrack/
- Hesap silme: `cinetrack/hesap-silme.html` → https://erenkeles47.github.io/cinetrack-site/cinetrack/hesap-silme.html
- Metinler ana depodaki `docs/GIZLILIK.md` dosyasından üretilir:
  `python3 tool/site/gen.py app.erenkeles@gmail.com <bu deponun kökü>`
- Kökteki `index.html`, `hesap-silme.html` ve dil klasörleri (`tr/`, `en/` …) yalnızca **eski CineTrack
  adreslerini** yeni klasöre yönlendiren küçük sayfalardır (eski uygulama sürümleri ve Play bağlantıları
  bozulmasın diye). Silmeyin; kök `index.html` ileride tüm uygulamaları listeleyen bir sayfa olacaksa
  önce Play Console'daki CineTrack gizlilik adresinin yeni adrese çevrildiğinden emin olun.

## Bead Sort

- `bead-sort/index.html`: İngilizce; tarayıcı dili tr, es, pt, de, ru veya zh
  ise o dilin klasörüne yönlendirir.
- Dil klasörleri: `en/ tr/ es/ pt/ de/ ru/ zh/`.
- Yeni uygulama için aynı düzende yeni bir klasör açılır.
