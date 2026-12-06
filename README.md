# yer-dizini

Navigasyon uygulamasının Türkiye mekan arama dizini (statik JSON, GitHub Pages ile sunulur). 2,38 milyon mekan.

- Kaynaklar:
  - Overture Maps Foundation, Places teması 2026-11-18.0 (güven ≥ 0,5). Lisans: CDLA-Permissive-2.0 / Apache-2.0 / CC0.
  - Foursquare OS Places 2026-11-17 (açık ve son 2 yılda güncellenmiş kayıtlar; konut/yol/yapı elenmiş). Lisans: Apache-2.0. © Foursquare Labs, Inc.
- Yapı: `<lon>_<lat>/<önek>.json`: 1°x1° karo ve ad kelimelerinin ilk 2 (büyük parçalarda 3) harfi. Kayıt: `[ad, lon, lat, adres, kategori no, tel?, web?]`; kategori adları `indeks.json` içinde (`fsq:` önekliler Foursquare).
- Üretim: navigasyon deposundaki `araclar/yer_dizini_oku.py`, `araclar/yer_dizini_fsq.py`, `araclar/yer_dizini.py`.
- Depo geçmişsiz tutulur (her yenilemede tek işlem), GitHub Pages 1 GB sınırı için.
