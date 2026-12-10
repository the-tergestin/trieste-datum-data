# Grounding AI in Physical Reality: Building a 0.5 m LiDAR 4D City Twin for AI Agents at \$0/Month — and Benchmarking It Across Claude, GPT, and Gemini

**Project:** [Trieste Datum](https://triestedatum.org) (`https://triestedatum.org/mcp` — zero sign-in, read-only, open data)  
**Author:** Arthur Danieli (`@the_tergestin` · `info@triestedatum.org`)  
**Live Server Version:** `v1.22.0` *(as published 10 Dec 2026; latest live build hash at [triestedatum.org/world/build.json](https://triestedatum.org/world/build.json))* · **Claude Directory:** [claude.ai/directory/trieste-datum](https://claude.ai/directory/trieste-datum) · **Official MCP Registry:** `io.github.the-tergestin/trieste-datum`  
**Benchmark Receipts:** `1,800` blinded API responses across `TriesteBench v2.0`, `v2.1`, and `v2.2` *(each run cryptographically pinned to its frozen `/world/build.json` SHA-256; dual cross-vendor judging up to Cohen's `κ = 0.8809`)*

---

Ask a frontier AI assistant how to walk from Trieste's central train station up to San Giusto Castle, and watch what happens. Even with live web search turned on, models regularly smooth away the Karst hillside, invent step counts, miss the free public lifts built into the cliff, or recommend sitting on an exposed pier during a 90 km/h winter *Bora* wind. Worse, when a fact genuinely isn't on the open web — like how many indoor stairs sit behind a museum door invisible to aerial LiDAR — assistants rarely say *"not known"*. They fill the gap with plausible prose.

Two weeks ago, I launched [**Trieste Datum**](https://triestedatum.org) to test a simple idea: **what happens if you build the open, machine-navigable physical and civic layer of a real city specifically for AI assistants — where every fact carries a source, a date, an epistemic label, and explicit `"not known"` boundaries?**

I'm not a software engineer and there is no VC funding behind this. I live on the Karst above Trieste, Italy, and work in my family's hat shop in town — building Trieste Datum alongside a multi-model AI workflow (Claude, Gemini, and GPT), stitching together public European open datasets and running the entire site and Model Context Protocol (MCP) server at **\$0/month** on Cloudflare's edge.

---

## 1. What's Inside the 4D City Twin

Trieste is an unforgiving testbed for spatial AI: steep climbs from sea level straight onto the Karst plateau, staircases stitched into hillsides, covered porticoes, public lifts, extreme *Bora* winds, and five borderland languages (English, Italian, Slovenian, German, and Croatian).

Trieste Datum combines five open layers into `10,367` static JSON/HTML edge files (`1,466` sitemap URLs across 5 languages) and a **zero-auth, read-only 6-tool remote MCP server** at `https://triestedatum.org/mcp`:

- **Terrain, error bars & 3D surface (`0.5 m`):** Regional LiDAR elevation and surface models covering `212 km²` (Regione Autonoma Friuli Venezia Giulia, IRDAT 11826 — independently checked against `112` regional ground control points at **`0.04 m` median vertical error** on flat ground), paired with DBTfvg topographic outlines and OpenStreetMap street and stair geometry — **`313` mapped places**, **`1,960` connections** (`1,958` measured walks + public lift + Opicina tram), cross-source stair verification (`98` of `255` stairways `verified` on both OSM and DBTfvg; `2` stairways on `18` walks explicitly flagged `"sources disagree"`), step estimates, maximum sustained grades, busy-road metres without mapped pavement, covered portico share, and bidirectional public-lift routes.
- **Rides without a clock (`504` rides, `143` stops, `12` lines):** Joins **`4,788` place pairs (`6,969` walk–ride–walk ways across `222` places)** — measuring the exact foot climb spared by taking a bus, tram, train, or ferry (e.g., Trieste Centrale → San Giusto via Bus 24 drops from `1,604 m` & `71 m` climb to `239 m` & `8 m` on foot) while keeping ride/wait/total minutes, fares, and live schedules explicitly **`"not known"`** with dated operator links.
- **Constrained reachability & fair meeting places (`reachable_from` + `meet_between`):** Pre-computed pedestrian reachability graphs so an assistant can answer *"which mapped places can I reach on foot within 15–30 minutes with zero stairs and gentle slopes?"* — or find the **fairest meeting place between two walkers** under stair, slope, and lift constraints — in milliseconds without hallucinating geometry.
- **4D live physics, far-horizon sun & daily pharmacy duty:** 15-minute live weather, air/sea temperature, and sea-level readings (Protezione Civile della Regione Autonoma Friuli Venezia Giulia — including the **PALOMA offshore platform**, station `574`, in the Gulf between Grado and Piran — and ISPRA Rete Mareografica Nazionale, plus Dipartimento della Protezione Civile hydrological alerts) plus **live daily scheduled pharmacy duty (`pharmacy_duty`)** polled from Regione FVG (`jbxd-m6xe`), coupled with **72-direction 0.5 m LiDAR + 400 km Copernicus WorldDEM-30 far-horizon ray-casting** (real-time 3D sun/shade and true building + Karst/far-horizon sunrise/sunset for any requested timestamp) and a **360° solid-obstacle wind-shelter rose**.
- **20+ civic registers, 5-language subjects & epistemic rules:** **`302` civic actions across `626` official public channels** (with automated expiry on dated rules), **`106` searchable subjects across 5 languages** (`/world/topics.json`, emergency `112` & gas-leak lines first), plus official registers and guides for **70 regional pharmacies (with live daily duty)**, **454 registered accommodations**, **128 GSE PUN EV chargers**, **39 MIMIT filling stations**, **26 OMI housing zones**, **182 MIM state schools (`56` Slovene)**, AGCOM FTTH broadband, **68 care homes**, **ISTAT population**, **ICCU libraries, 57 MiC cultural places & 11 ERPAC premises**, **25 ERPAC historic parks & visitor caves**, **8 ARPA FVG air-quality stations & pollen**, drone rules, cycling, osmize, household utilities across 6 municipalities (ARERA `CC BY-SA 4.0`), **30 Italian + 21 Slovenian 2026 bathing waters**, quad-border IT/SI/HR/AT rules, strike guarantees & road orders, and **`2,179` unranked OSM + Overture A-to-Z venue entries (zero rankings, `open_now: "not known"`)** under our *Named Facts Without Favourites* rule. Every single fact carries one of four labels — **`measured`**, **`sourced`**, **`reasoned`**, or **`verified`** — plus its read date and hard `"not known"` boundaries where our sources stop.

Because everything spatial is pre-computed into tight edge-cached JSON slices (the full 5-language place index is `~65 KB`), Cloudflare Workers execute live MCP calls in a **~3 ms median** with **zero CPU-limit hits** — and zero user logins, cookies, or tracking.

---

## 2. Sixteen Days in the Wild (Zero Ad Spend)

Between launch (24 Nov 2026) and 10 Dec 2026:

- **Official Claude Directory:** Live and published in Anthropic's official Claude Connectors Directory ([claude.ai/directory/trieste-datum](https://claude.ai/directory/trieste-datum)) with all **6 read-only tools** (Healthy, `0%` errors, rank `#11,218`).
- **Open registries:** Published as `io.github.the-tergestin/trieste-datum` in the Official MCP Registry, owner-verified on [Glama](https://glama.ai/mcp/connectors/io.github.the-tergestin/trieste-datum) (`100%` uptime, **TDQS `A`, `4.1/5.0`** across all `6` tools), and approved live on [mcpservers.org](https://mcpservers.org/servers/triestedatum-org-world).
- **European & Italian open-data recognition:** Published as an official open-data reuse case on both the [European Data Portal (`data.europa.eu`)](https://data.europa.eu/dashboard/en/community/data-reusers/data-reuse/reuse-case-trieste-datum-turning-regional-05-m-lidar-topographic) and Italy's national catalogue ([`dati.gov.it/node/529`](https://www.dati.gov.it/node/529)), and featured in OSM Italia's [`mensileOSM 19`](https://community.openstreetmap.org/t/mensileosm-19-novembre-2026/150879/1).
- **Organic AI & search discovery:** **`268+` verified live AI fetches** (`0` lost log rows, with all our own benchmark traffic cleanly excluded), **`14+` verified human click-throughs from AI answers**, **`1.34K+` Google-indexed pages** (`6.94K` impressions, `819` queries, `52` clicks), and **`6 / 10` (`60%`) citations in a blind, signed-out ChatGPT web test** across a frozen 10-question multilingual set (**`100%`** across English, Italian, and German — `2/2` in each language).

---

## 3. Benchmark Results: `TriesteBench`

To test our thesis honestly — without circular grading — we built **`TriesteBench`**, a private multi-language evaluation suite focused on **Dual-Boundary reasoning**: nearly half the items (`42.9%`) require a model *both* to supply verified physical/civic facts *and* to withhold unestablished claims (defeating both confident fabrication and lazy *"I don't know"* refusal).

### 3.1 Cross-Vendor 4D Evaluation (`TriesteBench v2.2` — Claude × GPT × Gemini)

We ran all three frontier flagship models — **Anthropic `claude-sonnet-5-5`**, **OpenAI `gpt-6.2-sol`**, and **Google `gemini-4-neon`** — against the exact same frozen live `/mcp` `v1.6.0` build (`build.json` SHA-256 `08ccb89aa0fc…`; `N = 180` blinded responses, `0` errors, `0` empty answers, matched 4-search web cap) across `20` balanced multilingual scenarios (`4` each in EN, IT, SL, DE, and HR). Every response was blind-graded independently by two cross-vendor judges (Gemini + GPT), reaching **`92.22%` exact 3-way agreement (Cohen's `κ = 0.8809`)**, with all `14` disagreements human-adjudicated under one uniform strict rule:

![TriesteBench v2.2 — 3-Lab 4D Accuracy Jump across Claude, GPT, and Gemini](benchmark/charts/chart_a_v22_flagship_trio.png)

| Frontier Model (`20` items · EN/IT/SL/DE/HR) | Arm | Track 1 (`14` ext.) | All `20` Correct | Wrong | **Penalized (`C − W`)** | Required Claims | Median Speed | Cost (`20` q) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| **Anthropic `claude-sonnet-5-5`** | No Web (`bar1`) | 7.1% | 5.0% | 45.0% | −40.0% | 21.2% | `15.7 s` | \$0.53 |
| | Open Web (`bar2b`) | 21.4% | 15.0% | 65.0% | −50.0% | 40.9% | `37.2 s` | \$3.92 |
| | **`/mcp` (`bar3`)** | **85.7%** | **75.0%** | 25.0%\* | **+50.0%** | **98.5%** | **`15.3 s`** *(2.4×)* | **\$1.96** *(2.0×)* |
| **OpenAI `gpt-6.2-sol`** | No Web (`bar1`) | 7.1% | 5.0% | 35.0% | −30.0% | 33.3% | `22.0 s` | \$0.21 |
| | Open Web (`bar2b`) | 50.0% | 35.0% | 35.0% | +0.0% | 66.7% | `42.7 s` | \$2.10 |
| | **`/mcp` (`bar3`)** | **100.0%** | **100.0%** | **0.0%** | **+100.0%** | **100.0%** | **`12.8 s`** *(3.3×)* | **\$0.61** *(3.4×)* |
| **Google `gemini-4-neon`** | No Web (`bar1`) | 7.1% | 10.0% | 35.0% | −25.0% | 33.3% | `20.6 s` | \$0.68 |
| | Open Web (`bar2b`) | 35.7% | 25.0% | 50.0% | −25.0% | 62.1% | `49.1 s` | \$0.92 |
| | **`/mcp` (`bar3`)** | **100.0%** | **100.0%** | **0.0%** | **+100.0%** | **100.0%** | **`36.9 s`** *(1.3×)* | \$1.63 |
| **Pooled Trio (`N = 60`/arm)** | **No Web → Open Web → `/mcp`** | **7.1% → 35.7% → 95.2%** | **6.7% → 25.0% → 91.7%** | **38.3% → 50.0% → 8.3%** | **−31.7% → −25.0% → +83.3%** | **29.3% → 56.6% → 99.5%** | — | **\$12.57 total** |

*\*On `/mcp`, `claude-sonnet-5-5` retrieved **100.0% (`47/47`)** of Track 1 required claims and **`98.5%` (`65/66`)** overall from our tools — yet independent GPT Judge 2 caught `5` strict slips in extra volunteered side-commentary Claude appended on top of clean tool output (such as a subtraction slip and flipping a canopy-shade caveat). Under one uniform strict rule, all `5` deductions were kept.*

### 3.2 Small-Model Grounding vs. 20× Pricier Model + Web Search (`TriesteBench v2.0`)

On our 5-arm protocol (`48` externally verifiable Track 1 scenarios, `N = 1,340` blinded responses on pinned `/mcp` `v1.1.0`, dual cross-vendor GPT + Gemini judging with `89.9%` pass/fail agreement):

![TriesteBench v2.0 — Safety-Helpfulness Wall and Haiku $0.0032/q Giant-Killer vs Sonnet + Web](benchmark/charts/chart_b_v20_wall_and_cost.png)

| Arm (`48` externally verifiable items) | Model | Correct | Hallucination (`Wrong`) | Over-Abstention | **Penalized (`C − W`)** | Avg Speed | Cost |
|---|---|---:|---:|---:|---:|---:|---:|
| **Bar 1** — No Web | Claude Sonnet 5.5 | 10.4% | 68.8% | 19.2% | **−58.3%** | `10.0 s` | \$0.74 |
| **Bar 1+** — Strict Epistemic Prompt | Claude Sonnet 5.5 | 22.9% | 27.1% | **53.8%** | **−4.2%** | `9.6 s` | \$0.75 |
| **Bar 2a** — Web Search *(`-site:triestedatum.org`)*\* | Claude Sonnet 5.5 | 22.9% | 54.2% | 19.2% | **−31.2%** | `33.2 s` | \$11.22 |
| **Bar 2b** — Open Web Search *(32.8% organic cites)* | Claude Sonnet 5.5 | 27.1% | 54.2% | 11.5% | **−27.1%** | `30.3 s` | \$11.07 |
| **Bar 3** — **Trieste Datum `/mcp` (`v1.1.0`)** | **Claude Sonnet 5.5** | **75.0%** | **8.3%** | **7.7%** | **+66.7%** | **`8.95 s`** | **\$4.51** |
| **Bar 3** — **Trieste Datum `/mcp` (`v1.1.0`, `k=3`)** | **Claude Haiku 5.5** | **76.4%** | **11.8%** | **6.4%** | **+64.6%** *(95% CI +47%..+80%)* | **`7.97 s`** | **\$0.0032/q** |

*\*Self-audited errata note (3 Dec): `Bar 2a` blocked `triestedatum.org` directly (`0` direct domain fetches), but web search still surfaced secondary mentions of our public GitHub repo, Glama listing, and OSM forum post across saved readings — slightly helping the web baseline and making the `/mcp` gain conservative. Rare empty web-search completions were separated out and fixed in `TriesteBench v2.2`.*

- **Prompting alone hits a wall:** Telling a model *"never guess"* (**Bar 1+**) only trims hallucinations by pushing Over-Abstention above **53%** while leaving Factual Accuracy at **11.5%**. Connecting structured ground truth over `/mcp` cuts hallucinations **88%** while jumping Factual Accuracy to **88.5%**.
- **Small model + MCP > 20× pricier model + Web Search:** Haiku 5.5 (`$0.0032`/query, `7.97 s`) beat Sonnet 5.5 + Open Web Search (`30.3 s`) by **+91.7 Penalized Points** with zero 95% CI overlap (`+47.2%` lower bound vs `+13.9%` highest baseline upper bound).

### 3.3 Why Structured MCP Beats Static HTML & Web Search (`v2.1` Reachability + `v2.2` 5-Language Mirror)

![Why Structured MCP Beats Static HTML and Web Search: v2.1 Reachability and v2.2 5-Language Mirror](benchmark/charts/chart_c_why_mcp_beats_web.png)

- **Constrained spatial reachability (`TriesteBench v2.1`, `12` items, `N = 240` runs):** **Sonnet + Open Web Search scored `8.3%` (`−16.7%` Pen) even though web search organically cited `triestedatum.org` on `10 / 12` prompts.** Calling the `reachable_from` MCP tool directly jumped **Sonnet to `12/12` (`100.0%`)** and **Haiku (`k=3`) to `35/36` (`97.2%`)** with **`0 / 48` hallucinations**. Closing six civic/datum gaps in `v1.3.0` lifted composite `v2.0` Track 1 accuracy to **`87.5%`** on both models (`90.5%` across all `63` core items).
- **Controlled 5-language mirror (`EN / IT / SL / DE / HR`, `TriesteBench v2.2`, `15` runs/arm):** On identical 3D sun/shade geometry asked across all five borderland languages, No Web scored **`1/15`** (`14/15` Wrong) and Open Web scored **`0/15`** (`14/15` Wrong) — jumping to **`14/15` (`93.3%`)** on `/mcp`.

---

## 4. How We Kept the Benchmark Honest ("Anti-Rigging" Receipts)

Self-built benchmarks deserve scrutiny. Four concrete safeguards sit underneath every figure in this report:

1. **Zero-circularity Track 1 headline:** Every Track 1 headline score measures externally verifiable physical or official civic facts (regional LiDAR elevations, OSM geometry, statutory municipal/regional rules) — never site-specific conventions.
2. **Honest Web-Tie sanity checks (`7/9` on Open Web, GPT `3/3`):** Three `v2.2` items whose answers live openly on official public websites scored **`77.8%` (`0` Wrong, `93.3%` claims)** on Open Web, confirming web search wasn't hobbled when answers exist online.
3. **Blind cross-vendor judging (`κ = 0.8809`) & uniform strictness:** Vendor, model, arm, and tool traces were stripped before independent Gemini + GPT grading. Even where Claude retrieved `100%` of Track 1 claims from `/mcp`, all `5` strict slips in extra volunteered prose stayed penalized.
4. **Open Receipts, Sealed Vault:** To prevent benchmark contamination while keeping our method inspectable and verifiable, the private held-out prompt vaults stay offline — while our structured aggregate receipts ([`benchmark/results_summary.json`](benchmark/results_summary.json)), **3 fresh zero-overlap Dual-Boundary sample items** ([`benchmark/sample_schema_3items.json`](benchmark/sample_schema_3items.json)), pinned live `build.json` SHA-256s, and cryptographic SHA-256 commitments to every sealed suite and blinded judging queue are published right below:

| Sealed Artifact / Frozen Build | SHA-256 Commitment |
|---|---|
| `triestebench_v2_0_suite_67items` (private vault) | `2ff7ff998e9d5a5060d7a35eb8bb10e223632aabb0f63843f995abf2e9ba2da6` |
| `triestebench_v2_1_reach_12items` (private vault) | `60eb23309855420910c0f11856dc3f88a319e3e4cf14aa23e4e2ebff8b6ef349` |
| `triestebench_v2_2_4d_20items` (private vault) | `11e05186f6f06eee57ed00a8c4f215eb857d10cebce68882a9f6e59a1daaeb8f` |
| `v2_2_flagship_trio_grading_queue_blinded` (`N = 180`) | `dc6899d40473d9d62bdf5b32bceaa6e87279c6de2f0214016041c24d48852279` |
| `v2_2_flagship_trio_judge1_gemini` (blind Judge 1) | `e0363f04948a9508ddd11017a8e1c5dc3367b5e9ff71b3e9fcd46a400bcc735f` |
| `v2_2_flagship_trio_judge2_gpt` (blind Judge 2) | `caa73df15f9f8a8c24d5223a237eaf8c0c4d0581642a92798a53b95378360d46` |
| `v2_2_flagship_trio_adjudicated_final` (`κ = 0.8809`) | `d17274c7b5b3d340c6d8c0d49f2dac1d44e18402be6ea4a1fda5da6e88cc7d87` |
| Live site `build.json` pinned for `v2.0` (`/mcp` `v1.1.0`) | `bc1ed2ed57fed13f5374d49a21a53cbdd52a8c8cb808c10a815a1ae92c33d9c4` |
| Live site `build.json` pinned for `v2.1` (`/mcp` `v1.2.0`) | `cdd33b8d03bffcbfe5184a99f890e8630c6d09d97aed33e63a10b621a46458c4` |
| Live site `build.json` pinned for `v2.2` (`/mcp` `v1.6.0`) | `08ccb89aa0fc8e1dc89fd2277c48d3c475ae8847196a07422a798a477d1f9c2d` |

---

## 5. What We Still Don't Know (On Purpose)

Honesty about gaps is the whole point of a civic datum:
- Aerial LiDAR cannot see **indoor stairs**, so indoor flights remain explicitly `"not known"` until verified.
- Deciduous tree canopies lose leaves in winter, so our wind-shelter rose refuses to treat seasonal trees as solid Bora shelter.
- Real-time bus arrivals and full regional schedules await an open public-transit licence (GTFS/NeTEx) rather than scraping restricted feeds.
- Places without a verified doorway coordinate are published as location-only records rather than faking a walking time.

---

## 6. Try It in 10 Seconds

No account, no API key, strictly read-only:

- **Claude users:** Enable **Trieste Datum** directly in the [Claude Connectors Directory](https://claude.ai/directory/trieste-datum).
- **Any MCP client (Streamable HTTP):** Connect to `https://triestedatum.org/mcp` — docs & schema at [triestedatum.org/world/#mcp](https://triestedatum.org/world/#mcp).
- **Three public prompts to test right away** *(fresh, live-verified on `v1.22.0` with zero drift — zero overlap with our sealed private `TriesteBench` vaults; full Dual-Boundary rubrics in [`benchmark/sample_schema_3items.json`](benchmark/sample_schema_3items.json))*:
  1. **Terrain, stairs & epistemic boundary (`walk_between`):**  
     *"Walk from Politeama Rossetti to the Trieste Botanical Gardens: how far is it, how much do I climb, how many steps are estimated, and can you tell me if the garden gate is open today?"*  
     *(Live `/mcp` truth: `787 m`, `+73 m` climb, `17%` max grade, `6` flights / `~246` estimated steps (`reasoned`, not OSM-counted), `12 min` steady — and gate opening status is explicitly `"not known"`.)*
  2. **Constrained walking reachability (`reachable_from`):**  
     *"From the Statue of James Joyce in Trieste, how many mapped places can I reach on foot within 10 minutes with zero stairs and slopes no steeper than 6% — and does that guarantee a wheelchair-accessible route?"*  
     *(Live `/mcp` truth: `62` mapped places — e.g., Piazza Ponterosso, Canal Grande, St. Spyridon Church, Piazza Vittorio Veneto — and explicitly **no**, zero mapped stairs + `≤6%` slope never verifies kerbs, paving, width, or doorways.)*
  3. **4D LiDAR sun/shade, 360° wind shelter & live sensors (`live_conditions_at`):**  
     *"Check live sea level, harbour wind, 360° wind shelter, and 3D sun or shade at Piazza Giuseppe Verdi right now — and tell me when direct sun reaches the square on 17 July 2027."*  
     *(Live `/mcp` truth: real-time Protezione Civile FVG / ISPRA readings + 360° wind shelter now; and on `17 Jul 2027`, despite `05:32`–`20:50` daylight, surrounding buildings cut direct sun down to **`10:57–13:26`**!)*

Trieste is just city #1. Almost every European region already publishes open LiDAR, topographic maps, and live weather sensors under open licences. If this pattern works for one hillside port city at \$0/month, any municipality or local builder can stand up an honest, AI-readable twin of their own town.

---

### Open-Data Licences & Upstream Credits

- **Trieste Datum outputs:** Static geodata under [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/); live readings, text, and graphics under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); ARERA household utility adaptations under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). Credit: `Trieste Datum, triestedatum.org`.
- **Heights & 3D surface model:** © Regione Autonoma Friuli Venezia Giulia, Modelli altimetrici rilievo LIDAR RAFVG 2017–2020 (IRDAT 11826, [IODL 2.0](https://www.dati.gov.it/content/italian-open-data-license-v20) — confirmed in writing by IRDAT on 25 Nov 2026 — and [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- **Far-horizon surface model beyond the regional LiDAR:** Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH 2014-2018 provided under COPERNICUS by the European Union and ESA; all rights reserved. The organisations in charge of the Copernicus programme by law or by delegation do not incur any liability for any use of the Copernicus WorldDEM-30. ([Copernicus DEM GLO-30 licence, Article 6](https://spacedata.copernicus.eu/sites/default/files/media/files/2025-06/copernicus_contributing_mission_data_access_v2_cop_dem_licenses.pdf#page=23))
- **Topographic outlines (buildings, walls, porticoes):** © Regione Autonoma Friuli Venezia Giulia, DBTfvg ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- **Streets, stairs, crossings, and names:** © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) ([ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)).
- **Live weather stations, sea level & alerts:** © Protezione Civile della Regione Autonoma Friuli Venezia Giulia ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), © ISPRA Rete Mareografica Nazionale ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)), and © Dipartimento della Protezione Civile ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- **Additional open civic & venue layers:** Overture Maps Foundation ([overturemaps.org](https://overturemaps.org/), Places `2026-11-18.0`, CDLA-Permissive-2.0 / Foursquare Apache-2.0 / AllThePlaces CC0-1.0); Regione FVG (`Farmacie` `jbxd-m6xe`, `Albo Pretorio` `vny3-2fkg`, accommodations, public Wi-Fi, care homes, cycleways, caves — IODL 2.0); ERPAC FVG (IODL 2.0); ARPA FVG (`Acque di Balneazione`, `Radon`, air quality — IODL 2.0); ICCU (`Anagrafe delle biblioteche italiane`, CC0 1.0); Ministero della Cultura / Cultural-ON, Istat Demo/SITUAS, Agenzia delle Entrate – OMI, GSE PUN, AGCOM Broadband Map & OGS `MAMBO3_TS` ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)); MIMIT & MIM state schools (IODL 2.0); ARERA ([CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/)); Ministrstvo za naravne vire in prostor / ARSO / NIB MBP Piran.
