# Nereye Gitsem — Veri / Data

**Türkçe:** [Nereye Gitsem](https://github.com/cihadaslan/nereyegitsem) uygulamasının herkese açık İstanbul seçkisi verisi. Uygulama her açılışta bu depodaki dosyaları indirir, yani buradaki güncellemeler yeni APK kurmadan uygulamaya ulaşır.

**English:** Public curated Istanbul data for the [Nereye Gitsem](https://github.com/cihadaslan/nereyegitsem) app. The app downloads these files on launch, so updates here reach it without a new APK.

## Dosyalar / Files

| Dosya / File | İçerik / Contents |
|---|---|
| `haftanin-seckisi.json` | Haftanın seçkisi: sergiler, konserler, yeni açılan yerler, sezon açılışları / Weekly picks: exhibitions, concerts, new openings, season openings |

### `haftanin-seckisi.json`

```jsonc
{
  "surum": 1,                 // biçim sürümü / schema version
  "hafta": "2026-12-12",      // haftanın ilk günü / first day of the week
  "baslik": "12–20 Aralık",
  "guncellendi": "2026-12-11",
  "not": "…",
  "ogeler": [{
    "id": "2026-12-…",        // benzersiz / unique
    "tur": "sergi | konser | yeni_mekan | sezon | etkinlik",
    "ad": "…", "yer": "mekan adı / venue", "ilce": "…",
    "tarih": "okunur tarih / readable date",
    "baslangic": "YYYY-AA-GG", // isteğe bağlı / optional
    "bitis": "YYYY-AA-GG",     // bu tarihten sonra gizlenir / hidden after this date
    "aciklama": "…",
    "deneyim_id": "…",        // isteğe bağlı: uygulamadaki yer / optional: place in the app
    "link": "https://…",      // isteğe bağlı / optional
    "one_cikan": true          // isteğe bağlı / optional
  }]
}
```

Seçki her hafta güncellenir. Tarihler ve programlar değişebilir; gitmeden mekanın sitesinden kontrol edin.
Picks are refreshed weekly. Dates and programmes can change; check the venue before you go.
