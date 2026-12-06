# Trieste Datum — Open Data, MCP Server & AI Endpoints

**Website:** https://triestedatum.org  
**Public MCP server (no sign-in):** `https://triestedatum.org/mcp` · **Claude Directory:** https://claude.ai/directory/trieste-datum · **Glama:** https://glama.ai/mcp/connectors/io.github.the-tergestin/trieste-datum · **mcpservers.org:** https://mcpservers.org/servers/triestedatum-org-world  
**3-Lab Benchmark Report & Dual-Boundary Sample Pack:** [BENCHMARK.md](BENCHMARK.md) (`1,800` blinded responses across Claude, GPT & Gemini, `κ = 0.88`, charts in [`benchmark/charts/`](benchmark/charts/), JSON receipts & SHA-256 commitments in [`benchmark/`](benchmark/))  
**For AIs & programs:** https://triestedatum.org/places/index.json · https://triestedatum.org/world/ · https://triestedatum.org/llms.txt  
**Languages:** [English](https://triestedatum.org/) · [Italiano](https://triestedatum.org/it/) · [Slovenščina](https://triestedatum.org/sl/) · [Deutsch](https://triestedatum.org/de/) · [Hrvatski](https://triestedatum.org/hr/)  
**Guides:** [Guides overview](https://triestedatum.org/guides/) · [Food & drink](https://triestedatum.org/food-and-drink/) · [Shopping](https://triestedatum.org/shopping/) · [Parking](https://triestedatum.org/parking/) · [Getting around](https://triestedatum.org/getting-around/) · [Where to stay](https://triestedatum.org/where-to-stay/) · [Bora & shade](https://triestedatum.org/bora/) · [Things to arrange](https://triestedatum.org/actions/)  
**In Trieste's vicinity:** [Opicina](https://triestedatum.org/vicinity/opicina) · [Duino](https://triestedatum.org/vicinity/duino) · [Muggia](https://triestedatum.org/vicinity/muggia)  
**About & method:** https://triestedatum.org/about/ · https://triestedatum.org/method  
**European Data Portal reuse case:** https://data.europa.eu/dashboard/en/community/data-reusers/data-reuse/reuse-case-trieste-datum-turning-regional-05-m-lidar-topographic  
**Italian national open-data showcase:** https://www.dati.gov.it/node/529  
**Contact & corrections:** `info@triestedatum.org`

Trieste Datum is a copy of Trieste, Italy, being built for AIs: to read, to find their way through, and to act through — and open to people too. It combines Regione Autonoma Friuli Venezia Giulia's 0.5 m LiDAR ground and surface models and regional topographic outlines (DBTfvg) with OpenStreetMap streets, stairs, and pedestrian crossings; Overture Maps Foundation Places for the city-wide shop and food & drink counts; dated official sources on public transport, parking, shopping, food & drink, osmize, vicinity hubs, flat vs. steep areas, Bora climatology, and public channels for **208 things to arrange (446 channels)**; plus 15-minute live coastal, Karst, and offshore Gulf weather, air/sea temperature, sea-level, and alert readings.

## Connect via MCP (Model Context Protocol)

**Endpoint:** `https://triestedatum.org/mcp` (Streamable HTTP, read-only, JSON responses, CORS `*`, **no sign-in / no API key**; supports both MCP `2026-07-28` and `2025` clients).

- **Tools (v1.13.0 — 6 read-only tools):**
  - `search` — find Trieste places, hubs, guides, actions, the area, or **81 everyday & safety subjects in 5 languages (`/world/topics.json`)** (with partial-match fallback, stop-word trimming, umlaut-free German, danger-first routing putting `112` first for emergencies and vet first for hurt pets, explicit `"not known"` bounds for what we do not hold), **by kind** (e.g., `"museums"`, `"muzeji v Trstu"`, hospitals, squares, beaches, stations across 6 municipalities), or **nearest to a latitude/longitude coordinate** (returning straight-line gap, never conflated with a walking route).
  - `fetch` — read a place (`place:<id>`), vicinity hub (`hub:<id>`), connection (`connection:<id>`), **directional ride (`ride:<id>`) or joined walk–ride–walk way (`way:<id>`)**, **single civic action (`act:<slug>`)**, area summary (`area:trieste`), or pre-sliced city guide (`guide:<slug>`, `guide:<slug>:2`, … covering all 6 city guides plus `guide:street-facilities`, `guide:transit-data`, and `guide:skyline`, all ≤40 KB each) with labels, top-level `never_say` guardrails, credits, and a SHA-256 build hash (`/world/build.json`).
  - `walk_between` — return the measured walk between two places oriented in the direction asked (distance, climb/descent swapped on return, steepest 20 m slope, stair flights, verified step counts or `"not known"`, **terrain error bars & cross-source stair verification**, **metres along busy roads with no mapped pavement**, counted crossings on the 61 full-page walks, measured portico/gallery cover metres, walker times, shade/Bora summaries where computed, reviewer/date disclosure on AI-reviewed approaches, **plus joined walk–ride–walk ways across `504` directional rides / `143` stops on `12` lines (`4,788` place pairs, `6,969` ways) — measuring the foot climb while keeping ride/wait/total minutes, fares & frequencies strictly `"not known"`**, and deep-walk alternatives: `way_avoiding_stairs`, bidirectional `with_public_lift` uphill and downhill, and `going_down`; returns `no_known_point` for location-only venues).
  - `reachable_from` — from any of the **313 mapped places**, list all mapped places reachable on foot within up to **30 minutes** under mobility constraints (`avoid_stairs`, `max_slope_pct` of `10`, `8`, or `6%`, `steady` or `everyday` pace, and optional `allow_public_lifts` using the Park San Giusto lift), reading pre-computed 0.5 m LiDAR reach slices (`/world/reach/<id>.json` & `/world/reach-lift/`) with explicit `never_say` guardrails, notes on held walks, and `no_known_point` for location-only venues.
  - `meet_between` — find the **fairest meeting place for two walkers** starting from two different mapped places under stair, slope, pace, and public-lift constraints (reading both reach slices side-by-side and ranking the fairest midpoint first; `/world/#meet`).
  - `live_conditions_at` — couple `/live.json` readings at call time (waterfront & Karst wind/gusts, **air & sea temperature**, **PALOMA offshore platform weather** in the Gulf of Trieste via `offshore` block, ISPRA harbour wind vane coupled through a **360° solid-obstacle wind-shelter rose** for any non-calm wind direction, Molo Sartorio IGM sea level beside the Comune's >100/>115/>130 cm bands, hydrological bulletin; supports whole-city **`area:trieste`** and resilient per-key KV reads) with a **72-direction 0.5 m LiDAR + Copernicus WorldDEM-30 far-horizon 3D skyline** supporting optional `at_time` (real-time sun/shade for any minute of the year, Sky View Factor, and true building/terrain/far-horizon sunrise & sunset vs flat horizon), preserving deciduous-tree `"not known"` bounds and strict staleness withholding.
- **Connect in Claude.ai:** Enable **Trieste Datum** directly from Anthropic's official [Claude Connectors Directory](https://claude.ai/directory/trieste-datum), or add `https://triestedatum.org/mcp` as a custom connector (no sign-in).
- **Connect in ChatGPT:** *Settings → Apps & Connectors (Developer mode) → Add custom MCP server* → URL `https://triestedatum.org/mcp` → Authentication: *No authentication*.

## Multi-Model Grounding Benchmarks (`BENCHMARK.md`)

Does connecting an AI assistant to a structured, provenance-labelled 4D city twin over MCP actually beat open web search? We tested **Anthropic (`claude-sonnet-5-5`, `claude-haiku-5-5`)**, **OpenAI (`gpt-6.2-sol`)**, and **Google (`gemini-4-neon`)** across **1,800 blinded API responses** (`TriesteBench v2.0`, `v2.1`, and `v2.2`; dual blind cross-vendor judging up to Cohen's `κ = 0.8809`):

- **3-Lab 4D Accuracy (`TriesteBench v2.2`, `N = 180`):** Externally verifiable accuracy jumped from **7.1%** (No Web) and **35.7%** (Open Web Search) to **95.2%** (`+90.5%` penalized, `141/141` required claims) on `/mcp` — with both GPT and Gemini scoring **20/20 (0 errors)** across 5 languages.
- **Small Model + MCP > 20× Pricier Model + Web Search (`v2.0`, `N = 1,440`):** Haiku (`$0.0032/query`, `7.97 s`) on `/mcp` beat Sonnet + Open Web Search (`30.3 s`) by **+91.7 penalized points**, cutting hallucinations by 88%.
- **Read the full report, charts & receipts:** [**BENCHMARK.md**](BENCHMARK.md) · [`benchmark/sample_schema_3items.json`](benchmark/sample_schema_3items.json) · [`benchmark/results_summary.json`](benchmark/results_summary.json) (includes SHA-256 commitments to sealed private evaluation vaults).

## Four Evidence Labels

Every published fact carries an explicit label in the data (and where helpful on the page):

- **`measured`** — computed by Trieste Datum from Regione FVG's 0.5 m terrain and surface models, OpenStreetMap, and merged open venue/shop counts (distances, heights, climb, slopes, horizon angles, solar shade, shop and food & drink density, station counts).
- **`sourced`** — taken from a named source with the date it was read (streets, stairs, counted steps, names, transport, parking, malls, markets, osmize and table rules, sales/tax-free rules, opening facts, public channels, station records).
- **`reasoned`** — worked out from measured and sourced facts, and never passed off as either (walking times, steps estimated from stair height, public lift allowances, upwind building/wall verdicts in a Bora, density thresholds).
- **`verified`** — confirmed by an independent second check, such as a dated open photograph matching an independent OpenStreetMap ground survey, **`98` of `255` stairways on our walks matching both OpenStreetMap and DBTfvg** (`124` walks; `2` stairways on `18` walks explicitly flagged `"sources disagree"`), `112` independent Regione FVG ground control points checking our LiDAR heights (`0.04 m` median vertical error on flat ground), two independent official sources agreeing on the same fact, or ISPRA's harbour instrument tracking the regional waterfront station's wind speed (speed only, not gusts).

We copy no volatile timetables, opening hours, or prices, name no restaurant or shop, and link to the operator's page with the day we read it.

## Primary Machine-Readable Doors

All endpoints are open, require no API key, and serve `Access-Control-Allow-Origin: *`.

- **Public MCP server (`/mcp`, v1.13.0):** `https://triestedatum.org/mcp`  
  Stateless read-only 6-tool MCP endpoint (`search`, `fetch`, `walk_between`, `reachable_from`, `meet_between`, `live_conditions_at`) reading `10,033` pre-sliced per-place, per-connection, per-ride, per-way, per-guide, 5-language subjects (`/world/topics.json`), street-facilities, transit-data, 360° skyline/wind-rose, live-conditions, and lift-aware effort-reach files (`/world/places/`, `/world/connections/`, `/world/connections-skyline/`, `/world/rides.json`, `/world/rides/`, `/world/ways/`, `/world/topics.json`, `/world/guides/`, `/world/actions/`, `/world/points.json`, `/world/reach.json`, `/world/reach/`, `/world/reach-lift/`, `/world/skyline.json`), `/live.json`, `/places/index.json` (format 2.0, ~65 KB), and `/world/build.json` (SHA-256 build manifest attached to every response).
- **5-language subject index (`/world/topics.json`, format 1.0, CC BY 4.0):** `https://triestedatum.org/world/topics.json`  
  **81 subjects** across English, Italian, Slovene, German, and Croatian routing everyday and emergency questions to the right guide, action, or place — putting `112` first for danger phrases and vet first for hurt pets, and declaring explicitly what Trieste Datum does not hold.
- **Rides without a clock (`/world/rides.json`, format 1.0, ODbL 1.0):** `https://triestedatum.org/world/rides.json`  
  **504 directional rides** across **143 verified stops on 12 lines** and **4,788 place pairs (6,969 joined walk–ride–walk ways across 222 places)** — measuring the exact LiDAR foot distance and climb to/from the stops (e.g., Trieste Centrale → San Giusto via Bus 24 cuts footwork from 1,604 m & 71 m climb to 239 m & 8 m climb) while keeping ride duration, wait time, total time, fare, frequency, and `"runs today"` explicitly **`"not known"`** with 33 dated operator service notes and official timetable links. Compact ride tables also appear on place and walk pages in all 5 languages.
- **Fast 5-language places index (`/places/index.json`, format 2.0, ODbL 1.0):** `https://triestedatum.org/places/index.json`  
  Compact (~65 KB raw) lookup covering all **313 mapped places**, **10 location-only places**, and **3 vicinity hubs** by name in English, Italian, Slovene, German, and Croatian, with elevations, Wikidata IDs, matching & partial-match rules, and guardrails. Start here before fetching the larger `/world.json`.
- **Whole-city graph (`/world.json`, format 1.8, ODbL 1.0):** `https://triestedatum.org/world.json`  
  **313 mapped places**, **10 location-only places**, **3 vicinity hubs** (Opicina, Duino, Muggia), and **1,960 connections** (61 full walks with pages plus 1,958 measured walking connections across Trieste, the Karst, and the coast from Duino to Muggia — including `busy_road` metres on every walk, error bars & cross-source stair checks, CAI trail distinctions, and Miramare station/Bivio joins — plus the Park San Giusto public lift and the Opicina tram), with field-by-field `basis_by_field`, linked `action_ids`, Bora/shade & solstice sun summaries, and a self-contained `reading_guide`.
- **Public channels directory (`/actions/index.json`, ODbL 1.0 · page at `/actions/` in 5 languages):** `https://triestedatum.org/actions/index.json`  
  **208 things** a visitor may need to arrange (**446 public channels** across 7 domains: transit, ferries/cruise terminal, taxis, parking/ZTL/disability permits, cultural sites, tourism InfoPoints, civic/health — including earthquake check/report links via INGV/OGS/EMSC, bathing-water quality for Bagno Lanterna, Sistiana, Muggia & Ministry Portale Acque, municipal osmize business desks, water-network emergency line, and the regional historic register), with explicit `automation_barriers`, `inputs_required`, `dated_fields`, and per-URL source read dates.
- **Food & drink guide (`/food-and-drink/index.json`, ODbL 1.0 · page at `/food-and-drink/` in 5 languages):** `https://triestedatum.org/food-and-drink/index.json`  
  Four measured central areas where places to eat and drink stand closest together — Viale XX Settembre (9.1 ha, 84 places), Piazza della Borsa (7.8 ha, 85), Cavana (5.7 ha, 63), and Piazza Venezia (2.6 ha, 35) — holding 267 of 1,279 counted places on ~25 hectares, 48 measured walks to edges and pins, 6 nearest-supermarket walks, osmize rules across the six comuni, Trieste coffee words, drinking water, table rules (prices, *coperto*, allergens, night glass rules), official historic register link, plus an anonymous ODbL 1.0 map-data download (positions, categories, and source IDs only; no venue names or addresses).
- **Shopping guide (`/shopping/index.json`, ODbL 1.0 · page at `/shopping/` in 5 languages):** `https://triestedatum.org/shopping/index.json`  
  Measured central shopping area (19.4 hectares, 381 of 1,460 counted shops across Trieste, two densest spots at 84 and 86 shops within 100 m), measured walks to the edge and pin, three malls (Il Giulia, Torri d'Europa, Montedoro), daily & recurring markets, FVG sales periods, and non-EU tax-free VAT refund rules — plus an anonymous ODbL 1.0 map-data download (positions, categories, and source IDs only; no shop names or addresses).
- **Bora wind & shade (`/bora/index.json`, ODbL 1.0 · page at `/bora/` in 5 languages):** `https://triestedatum.org/bora/index.json`  
  One observed 12-month cycle (May 2025 – April 2026) of ENE (`40°–90°`) Bora gusts at the waterfront and on the Karst from Regione FVG Civil Protection, plus 0.5 m 3D surface shares of what stands upwind close by (buildings and free-standing walls only; never trees or slopes) and solar shade (21 June 13:00 & 17:00, 21 December 12:00) across 43 of our walks with a page and their places. Never use it to say a place is calm, to rank windiness, or whether a Bora warning is in force.
- **Live readings (`/live.json`, CC BY 4.0):** `https://triestedatum.org/live.json`  
  Read every 15 minutes from Regione FVG Civil Protection (Molo Fratelli Bandiera waterfront + Borgo Grotta Gigante & Sgonico Karst weather; Molo Sartorio sea level; **Boa Paloma offshore platform, station `574`, in the Gulf of Trieste between Grado and Piran** — wind, air temperature, and solar radiation; `height_m: "not known"`, no rain, waves, or sea temperature), ISPRA Rete Mareografica Nazionale (Molo della Lega Navale harbour weather & sea temperature), and the National Civil Protection hydrological/storm bulletin for *Bacino di Levante / Carso*. Stale readings are withheld as `"stale"` or `"not known"` after 30–45 minutes; `bora_warning` explicitly stays `"not known"` and links to the Region's alerts page (`https://www.protezionecivile.fvg.it/it/allerte`). *(Home `Readings` row links `"how to read it"` → `/world/#live` in 5 languages.)*
- **Model & developer docs:** `https://triestedatum.org/world/` (HTML + `DataCatalog` JSON-LD) and `https://triestedatum.org/llms.txt` (`text/plain`).

## Guide, Walk, Vicinity & Place JSON Twins (ODbL 1.0)

- **All guides overview (5 languages):** `https://triestedatum.org/guides/`
- **All places by name (5 languages):** `https://triestedatum.org/places/index.json`
- **All walks index:** `https://triestedatum.org/walks/index.json`
- **Food & drink (four centre areas, walks, osmize, coffee words, supermarkets, water, table rules):** `https://triestedatum.org/food-and-drink/index.json`
- **Shopping (measured centre area, malls, markets, sales, VAT refund):** `https://triestedatum.org/shopping/index.json`
- **Getting around (city buses, Opicina tram, ferries, airport, cruise berths):** `https://triestedatum.org/getting-around/index.json`
- **Parking (car parks with measured walks to Piazza Unità, blue bays, ZTL, EU disability card, campers):** `https://triestedatum.org/parking/index.json`
- **Where to stay (flat vs. steep Trieste areas, measured climbs & 300 m street-height spreads):** `https://triestedatum.org/where-to-stay/index.json`
- **Bora and shade (station counts, upwind building shares, summer/winter shade):** `https://triestedatum.org/bora/index.json`
- **Vicinity hubs (3 hubs in 5 languages):** `https://triestedatum.org/vicinity/opicina.json`, `https://triestedatum.org/vicinity/duino.json`, `https://triestedatum.org/vicinity/muggia.json`
- **Individual walks (61 full walks):** Every HTML page at `/walks/<slug>` has a twin at `/walks/<slug>.json` (linked via `<link rel="alternate" type="application/json">`), with slope-segmented pieces, walker times, flight-by-flight stairs, verified photo counts and handrails where seen, pedestrian crossings, bidirectional public-lift notes where offered, 3D skyline/wind-rose coverage (plus Bora/shade tables on the first 43 walks), coordinates, and provenance.
- **Places (192 place pages in 5 languages):** `https://triestedatum.org/places/` — every place page has a twin at `/places/<slug>.json`, including flagship comparison hubs for [Miramare Castle](https://triestedatum.org/places/miramare-castle), [San Giusto hill](https://triestedatum.org/places/san-giusto), and [Stazione Marittima cruise terminal](https://triestedatum.org/places/stazione-marittima).

### Quick Examples (`curl`)

```bash
# Discover tools from the public MCP server (MCP 2026-07-28)
curl -s -X POST https://triestedatum.org/mcp \
  -H 'Content-Type: application/json' \
  -H 'MCP-Protocol-Version: 2026-07-28' \
  -H 'Mcp-Method: tools/list' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}' | jq '.result.tools[].name'

# Look up places by 5-language name in the compact index
curl -s https://triestedatum.org/places/index.json | jq '{counts, hubs: [.hubs[].id]}'

# Inspect the whole-city graph metadata and counts
curl -s https://triestedatum.org/world.json | jq '{format_version, counts, last_updated}'

# Inspect directional rides without a clock (504 rides across 143 stops on 12 lines)
curl -s https://triestedatum.org/world/rides.json | jq '{format_version, rides_count, stops: (.stops|length), lines: (.lines|length), pairs: .ways_with_a_ride.pairs_and_directions, ways: .ways_with_a_ride.ways}'

# Check measured food & drink areas, walks, and osmize rules
curl -s https://triestedatum.org/food-and-drink/index.json | jq '{last_updated, rule, layers}'

# Check measured shopping area and walks
curl -s https://triestedatum.org/shopping/index.json | jq '{last_updated, summary, rule}'

# Check Bora climatology summary and 43-walk upwind shares
curl -s https://triestedatum.org/bora/index.json | jq '{last_updated, waterfront_days: .stations.waterfront.days, all_walks}'

# Check live waterfront wind, Molo Sartorio sea level, and Boa Paloma offshore weather
curl -s https://triestedatum.org/live.json | jq '{generated_at, sea_level: .sea_level.reading, waterfront: .weather.stations[0], offshore: .offshore.readings}'

# Inspect 81 searchable subjects in 5 languages
curl -s https://triestedatum.org/world/topics.json | jq '{format_version, topics: (.topics|length)}'

# List things to arrange by domain
curl -s https://triestedatum.org/actions/index.json | jq '{count, by_domain}'
```

## Licences & Attribution

- **Static data files (`/places/index.json`, `/world.json`, `/actions/index.json`, `/food-and-drink/index.json`, `/shopping/index.json`, `/bora/index.json`, guides, vicinity hubs, walks, places):** [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
- **Live readings (`/live.json`):** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Page text & graphics:** [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Credit:** `Trieste Datum, triestedatum.org`

### Upstream Sources (keep these credits when reusing)
- **Heights & 3D surface model:** Regione Autonoma Friuli Venezia Giulia, [Modelli altimetrici rilievo LIDAR RAFVG 2017–2020 (IRDAT 11826)](https://irdat.regione.fvg.it/consultatore-dati-ambientali-territoriali/detail/irdat/dataset/11826), 0.5 m DTM & DSM (flown March 2017; [IODL 2.0](https://www.dati.gov.it/content/italian-open-data-license-v20) — confirmed in writing by IRDAT on 25 Nov 2026 — and [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- **Far-horizon surface model beyond the regional LiDAR:** Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved. The organisations in charge of the Copernicus programme by law or by delegation do not incur any liability for any use of the Copernicus WorldDEM-30. ([Copernicus DEM GLO-30 licence, Article 6](https://spacedata.copernicus.eu/sites/default/files/media/files/2025-06/copernicus_contributing_mission_data_access_v2_cop_dem_licenses.pdf#page=23))
- **Open paved ground, building & free-standing wall outlines:** Regione Autonoma Friuli Venezia Giulia, DBTfvg ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- **Streets, stairs, crossings, shops, places to eat & drink, and names:** [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) ([ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)).
- **Additional shop and food & drink locations (`/shopping/` & `/food-and-drink/`):** Overture Maps Foundation, [overturemaps.org](https://overturemaps.org/) (`Places 2026-11-18.0`): Meta, Microsoft, BrightQuery, Uberall, PinMeTo and Overture (CDLA-Permissive-2.0); Foursquare Labs, Inc. (Apache-2.0, full NOTICE supplied with both downloads); AllThePlaces (CC0-1.0).
- **Weather stations, sea level & hydrological alerts (`/live.json` & `/bora/index.json`):** Protezione Civile della Regione Autonoma Friuli Venezia Giulia ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), ISPRA Rete Mareografica Nazionale ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), and Dipartimento della Protezione Civile ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).

*Trieste Datum is an independent project. It is not affiliated with, approved by, or endorsed by Regione Autonoma Friuli Venezia Giulia, the Municipality of Trieste, ISPRA, Dipartimento della Protezione Civile, the Copernicus programme, Overture Maps Foundation, or OpenStreetMap.*
