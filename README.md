# gtfs — open public-transport catalog

Every public-transport operator we can find, organised **country → city → operator**, each with a `feed.json` (GTFS URL + license + bbox). Scraped from open catalogs + agency/gov sites, LLM-normalized when the source isn't already GTFS. Priority: 🇫🇷 France, 🇺🇸 USA.

**30867 feeds · 20260 cities · 117 countries** · updated automatically.

## Layout
```
<COUNTRY>/<city>/<operator>/feed.json
```

`feed.json` = agency + GTFS url + license + bbox (the exchange format). Each operator folder also ships a `fetch.sh` that downloads *that* operator's GTFS to `gtfs.zip` (validates `stops.txt`). `./fetch_all.sh [COUNTRY]` runs them all. Flat index: `catalog.csv`.

## Coverage

| Country | Feeds | Cities | Operators |
|---|--:|--:|--:|
| 🇫🇷 France | 4071 | 2942 | 3091 |
| 🇺🇸 United States | 2534 | 1027 | 2479 |
| 🇩🇪 Germany | 7894 | 7218 | 7894 |
| 🇬🇧 United Kingdom | 4058 | 3379 | 4058 |
| 🇯🇵 Japan | 2409 | 602 | 2409 |
| 🇨🇭 Switzerland | 1829 | 1352 | 1829 |
| 🇽🇽 XX | 1630 | 1 | 1619 |
| 🇨🇿 Czechia | 1424 | 1252 | 1424 |
| 🇳🇱 Netherlands | 738 | 672 | 738 |
| 🇦🇹 Austria | 518 | 15 | 42 |
| 🇮🇳 India | 365 | 71 | 364 |
| 🇩🇰 Denmark | 360 | 334 | 360 |
| 🇨🇦 Canada | 340 | 152 | 339 |
| 🇸🇻 SV | 295 | 1 | 295 |
| 🇪🇸 Spain | 243 | 112 | 236 |
| 🇮🇹 Italy | 241 | 126 | 240 |
| 🇵🇱 Poland | 184 | 117 | 179 |
| 🇱🇺 Luxembourg | 158 | 141 | 146 |
| 🇧🇷 Brazil | 149 | 81 | 149 |
| 🇸🇪 Sweden | 141 | 46 | 141 |
| 🇮🇪 Ireland | 116 | 27 | 116 |
| 🇫🇮 Finland | 114 | 23 | 114 |
| 🇦🇺 Australia | 108 | 46 | 105 |
| 🇱🇹 Lithuania | 85 | 31 | 85 |
| 🇳🇴 Norway | 64 | 25 | 64 |
| 🇵🇹 Portugal | 58 | 34 | 48 |
| 🇱🇻 Latvia | 45 | 11 | 45 |
| 🇹🇭 Thailand | 32 | 13 | 32 |
| 🇭🇺 Hungary | 30 | 20 | 30 |
| 🇪🇪 Estonia | 29 | 19 | 29 |
| 🇷🇴 Romania | 29 | 18 | 24 |
| 🇭🇷 Croatia | 29 | 22 | 29 |
| 🇺🇦 UA | 29 | 21 | 29 |
| 🇸🇰 Slovakia | 28 | 20 | 28 |
| 🇸🇮 Slovenia | 26 | 18 | 26 |
| 🇹🇷 Turkey | 26 | 22 | 26 |
| 🇳🇿 New Zealand | 25 | 11 | 24 |
| 🇧🇪 Belgium | 24 | 13 | 24 |
| 🇨🇳 CN | 22 | 13 | 22 |
| 🇹🇼 Taiwan | 20 | 12 | 19 |
| 🇷🇸 Serbia | 18 | 12 | 18 |
| 🇲🇾 Malaysia | 16 | 15 | 16 |
| 🇨🇾 Cyprus | 15 | 11 | 15 |
| 🇵🇭 Philippines | 15 | 7 | 14 |
| 🇨🇴 CO | 13 | 5 | 9 |
| 🇮🇩 Indonesia | 12 | 5 | 12 |
| 🇭🇰 Hong Kong | 11 | 1 | 11 |
| 🇸🇬 Singapore | 10 | 3 | 8 |
| 🇬🇷 Greece | 9 | 5 | 9 |
| 🇧🇸 BS | 9 | 1 | 9 |
| 🇧🇬 Bulgaria | 8 | 5 | 8 |
| 🇵🇪 PE | 7 | 5 | 7 |
| 🇲🇽 Mexico | 7 | 5 | 6 |
| 🇪🇬 EG | 7 | 4 | 7 |
| 🇨🇱 Chile | 7 | 4 | 6 |
| 🇲🇩 MD | 7 | 5 | 7 |
| 🇦🇷 Argentina | 7 | 5 | 7 |
| 🇩🇿 DZ | 6 | 4 | 6 |
| 🇳🇬 Nigeria | 6 | 3 | 6 |
| 🇧🇦 BA | 6 | 3 | 6 |
| 🇰🇪 KE | 6 | 2 | 6 |
| 🇻🇳 VN | 6 | 2 | 6 |
| 🇲🇦 MA | 5 | 3 | 5 |
| 🇺🇾 UY | 5 | 2 | 4 |
| 🇬🇭 Ghana | 5 | 2 | 5 |
| 🇰🇷 South Korea | 5 | 4 | 5 |
| 🇪🇹 ET | 4 | 1 | 4 |
| 🇿🇦 South Africa | 4 | 3 | 4 |
| 🇨🇷 CR | 4 | 4 | 4 |
| 🇮🇱 Israel | 4 | 4 | 4 |
| 🇧🇴 BO | 4 | 3 | 4 |
| 🇬🇪 GE | 4 | 2 | 4 |
| 🇲🇰 MK | 3 | 2 | 3 |
| 🇱🇰 LK | 3 | 2 | 3 |
| 🇦🇱 AL | 3 | 3 | 3 |
| 🇷🇺 RU | 3 | 2 | 3 |
| 🇨🇮 CI | 3 | 1 | 3 |
| 🇷🇼 RW | 3 | 1 | 3 |
| 🇻🇪 VE | 3 | 2 | 3 |
| 🇰🇿 KZ | 3 | 2 | 3 |
| 🇵🇦 PA | 3 | 2 | 3 |
| 🇹🇿 TZ | 3 | 1 | 3 |
| 🇸🇳 SN | 3 | 1 | 3 |
| 🇵🇾 PY | 3 | 1 | 3 |
| 🇳🇵 NP | 3 | 1 | 3 |
| 🇧🇩 BD | 3 | 1 | 3 |
| 🇲🇲 MM | 3 | 1 | 3 |
| 🇩🇴 DO | 3 | 1 | 3 |
| 🇪🇨 EC | 3 | 1 | 3 |
| 🇵🇰 PK | 3 | 1 | 3 |
| 🇬🇹 GT | 3 | 1 | 3 |
| 🇺🇿 UZ | 3 | 1 | 3 |
| 🇲🇱 ML | 2 | 2 | 2 |
| 🇲🇨 MC | 2 | 2 | 2 |
| 🇦🇪 AE | 2 | 2 | 2 |
| 🇹🇳 TN | 2 | 2 | 2 |
| 🇮🇸 Iceland | 2 | 2 | 2 |
| 🇷🇪 RE | 2 | 2 | 2 |
| 🇨🇩 CD | 2 | 1 | 2 |
| 🇨🇲 CM | 2 | 2 | 2 |
| 🇰🇭 KH | 2 | 1 | 2 |
| 🇿🇲 ZM | 2 | 1 | 2 |
| 🇧🇲 BM | 1 | 1 | 1 |
| 🇦🇲 AM | 1 | 1 | 1 |
| 🇭🇳 HN | 1 | 1 | 1 |
| 🇸🇦 SA | 1 | 1 | 1 |
| 🇬🇱 GL | 1 | 1 | 1 |
| 🇱🇦 LA | 1 | 1 | 1 |
| 🇲🇪 ME | 1 | 1 | 1 |
| 🇲🇺 MU | 1 | 1 | 1 |
| 🇴🇲 OM | 1 | 1 | 1 |
| 🇵🇷 PR | 1 | 1 | 1 |
| 🇺🇬 UG | 1 | 1 | 1 |
| 🇦🇴 AO | 1 | 1 | 1 |
| 🇽🇰 XK | 1 | 1 | 1 |
| 🇯🇪 JE | 1 | 1 | 1 |
| 🇲🇴 MO | 1 | 1 | 1 |

## How it works

Feeds are merged from multiple open registries + national access points, then placed to country/city by geohash or a stop coordinate:

- `scripts/ingest_mdb.py` — Mobility Database catalog
- `scripts/scrape_transitland.py` — Transitland Atlas (Interline), ~4000 feeds, superset of MDB
- `scripts/scrape_france.py` — transport.data.gouv.fr (FR national aggregator)
- `scripts/scrape_<cc>.py` — per-country National Access Points (EU-mandated NAPs etc.)
- `scripts/resolve_unplaced.py` — download GTFS, read a stop lat/lon, reverse-geocode any feed still missing a country
- `scripts/llm_normalize.py` — non-GTFS sources (PDF/HTML/CSV) → GTFS via an LLM
- `scripts/build_repo.py` — regenerates this tree, `catalog.csv`, and the table above


`XX` = feeds whose country couldn't be determined yet (unreachable feed / no stops). CI reruns weekly (`.github/workflows/refresh.yml`). See `CONTRIBUTING.md` to add a network.
