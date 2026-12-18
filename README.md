# Vertical Short Drama Industry Dataset (2026) — Catalog Counts, Free Episodes & Finish Costs

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.24532508.svg)](https://doi.org/10.5281/zenodo.24532508)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Live Dataset](https://img.shields.io/badge/Live_Dashboard-ShortDramaNav-orange)](https://shortdramanav.com/research)
[![Live CSV](https://img.shields.io/badge/Live_CSV-research--apps.csv-blue)](https://shortdramanav.com/research-apps.csv)

An open, regularly updated **CC BY 4.0** dataset measuring catalog size, episode counts, free opening episode runs (paywall thresholds), and estimated coin finish costs across **18 official vertical short drama apps** and **8 languages**.

- **Primary Source & Live Interactive Report:** [https://shortdramanav.com/research](https://shortdramanav.com/research)
- **Live Auto-Updated CSV Endpoint:** [https://shortdramanav.com/research-apps.csv](https://shortdramanav.com/research-apps.csv)
- **2026 Industry Benchmark Analysis (Substack #1):** [We Analyzed 14,944 Vertical Short Dramas Across 18 Apps: Free Episodes & Coin Paywalls](https://shortdramanav.substack.com/p/we-analyzed-14944-vertical-short)
- **Multi-Title Fragmentation Study (Substack #2):** [Same Drama, Different Title: Why One Vertical Series Has Up to 4 Official Names Across Apps (2026 Study)](https://shortdramanav.substack.com/p/same-drama-different-title-why-one)
- **Cross-Platform Ad Hook & Licensing Analysis (Medium):** [Why the Same Vertical Short Drama Has 5 Different Titles on TikTok, ReelShort, and NetShort](https://medium.com/p/4a4d25547ce8)
- **Engineering & Open-Data Architecture (Dev.to):** [How We Built an Open CC BY 4.0 Dataset of 14,900+ Vertical Short Dramas on Cloudflare D1 & Workers](https://dev.to/ppp_mmm_96fe4b71d21f9056e/how-we-built-an-open-cc-by-40-dataset-of-14900-vertical-short-dramas-on-cloudflare-d1-workers-14h1)
- **Permanent Academic DOI (Zenodo / CERN):** [https://doi.org/10.5281/zenodo.24532508](https://doi.org/10.5281/zenodo.24532508)
- **Hugging Face Dataset Mirror:** [https://huggingface.co/datasets/nnnbnnn/short-drama-industry-dataset](https://huggingface.co/datasets/nnnbnnn/short-drama-industry-dataset)
- **Kaggle Dataset Mirror:** [https://www.kaggle.com/datasets/nnnbnnn/vertical-short-drama-industry-dataset-2026](https://www.kaggle.com/datasets/nnnbnnn/vertical-short-drama-industry-dataset-2026)
- **Reference Summary Page (Google Sites):** [https://sites.google.com/view/shortdramanav](https://sites.google.com/view/shortdramanav)
- **Main Short Drama Viewing Directory:** [https://shortdramanav.com/](https://shortdramanav.com/)

---

## New research

[How far do nine free episodes take you?](./docs/preview-2026-12-17.md) compares preview lengths and episode counts using the December 17 extract. The [latest platform CSV](./data/short-drama-apps.csv) updates separately.

## Key Industry Findings (November 2026 archive)

Across **14,944 verified catalog entries** spanning 18 vertical micro-drama streaming apps and 8 languages (`en`, `es`, `pt`, `id`, `de`, `fr`, `ja`, `ko`):

1. **Free-Episode Paywall Threshold:** Most mainstream vertical short drama apps unlock **5 to 10 opening episodes for free** before requiring per-episode coins, ad-reward tasks, or a weekly VIP subscription (`NetShort` median: **9 free episodes**; `ReelShort` median: **9 free episodes**; `DramaWave` median: **10 free episodes**; `MoboReels` median: **18 free episodes**).
2. **Series Length:** Typical vertical short dramas run **35 to 50 episodes** (`ReelShort` median: **47 episodes**; `NetShort` median: **35 episodes**; `DramaWave` & `YourChannel` median: **50 episodes**), at roughly 1 to 2 minutes per vertical chapter.
3. **Multilingual Localization Scale:** Beyond English (`4,214` distinct indexable titles), localized catalogs have scaled rapidly across French (`1,775`), German (`1,604`), Japanese (`1,583`), Portuguese (`1,554`), Spanish (`1,508`), Indonesian (`1,362`), and Korean (`1,224`).

---

## Dataset Files in This Repository

| File | Description | Format |
| :--- | :--- | :--- |
| [`data/short-drama-apps.csv`](./data/short-drama-apps.csv) | App-by-app catalog counts, median total episodes, median free episodes, sample size, and estimated median finish cost (USD). | CSV (UTF-8) |
| [`data/short-drama-languages.csv`](./data/short-drama-languages.csv) | Distinct indexable title counts by language across all 8 localized directories on [ShortDramaNav](https://shortdramanav.com/). | CSV (UTF-8) |

---

## App-Level Summary Table (November 2026 archive)

| App | Catalog Listings (8 Langs) | Median Total Episodes | Median Free Episodes | Free-Ep Sample (`n`) | Est. Median Finish Cost (USD) | App Guide |
| :--- | ---: | ---: | ---: | ---: | ---: | :--- |
| **NetShort** | 5,962 | 35 | 9 | 2,890 | $9.88 | [Guide](https://shortdramanav.com/apps/netshort) |
| **ReelShort** | 4,286 | 47 | 9 | 2,249 | $14.44 | [Guide](https://shortdramanav.com/apps/reelshort) |
| **YourChannel** | 1,854 | 50 | 5 | 11 | $17.10 | [Guide](https://shortdramanav.com/apps/yourchannel) |
| **ShortMax** | 718 | — | 6 | 299 | — | [Guide](https://shortdramanav.com/apps/shortmax) |
| **MoboReels** | 485 | 23 | 18 | 374 | $1.90 | [Guide](https://shortdramanav.com/apps/moboreels) |
| **SagaBox** | 380 | — | — | 0 | — | [Directory](https://shortdramanav.com/platforms/sagabox) |
| **GoodShort** | 362 | — | 7 | 133 | — | [Guide](https://shortdramanav.com/apps/goodshort) |
| **StardustTV** | 361 | — | 9 | 96 | — | [Guide](https://shortdramanav.com/apps/stardusttv) |
| **DramaWave** | 160 | 50 | 10 | 127 | $15.20 | [Guide](https://shortdramanav.com/apps/dramawave) |
| **DramaBox** | 156 | — | 1 | 42 | — | [Guide](https://shortdramanav.com/apps/dramabox) |
| **HoneyReels** | 62 | 61 | 5 | 6 | $21.28 | [Directory](https://shortdramanav.com/platforms/honeyreels) |
| **StarShort** | 31 | 45 | 8 | 26 | $14.06 | [Directory](https://shortdramanav.com/platforms/starshort) |

*(Blank cells indicate fewer than the minimum sample size with verified episode-total metadata in the current snapshot; see [`data/short-drama-apps.csv`](./data/short-drama-apps.csv) for all 18 tracked platforms.)*

---

## Methodology & Scope

- **Inclusion Criteria:** Only vertical short drama listings with verified synopses ($\ge 120$ characters) and valid official cover artwork are counted in indexable directory totals.
- **Free Episodes (`median_free_episodes`):** Derived from catalog `start_charge_point` metadata (`start_charge_point - 1`) and direct editorial checks. Promotional ad-unlocks and account-specific check-in bonuses are excluded from baseline free counts.
- **Estimated Finish Cost (`estimated_median_finish_cost_usd`):** Calculated as `max(0, median_total_episodes - median_free_episodes) × $0.38` standard baseline per locked episode using small-pack coin pricing, for cross-app comparison. Interactive per-title calculations (Coins vs. Weekly VIP) are available via the [Short Drama Cost Calculator](https://shortdramanav.com/calculator).
- **Related Tools & Hubs:**
  - [Short Drama App Comparison](https://shortdramanav.com/apps)
  - [Weekly Top 50 Short Dramas](https://shortdramanav.com/charts)
  - [Same Short Drama, Different Title (Multi-App Edition Matcher)](https://shortdramanav.com/same-drama-different-title)
  - [Spanish Open Dataset (`/es/datos`)](https://shortdramanav.com/es/datos) · [Portuguese Directory (`/pt`)](https://shortdramanav.com/pt) · [Indonesian Directory (`/id`)](https://shortdramanav.com/id)

---

## Open Directory of Vertical Short Drama Databases & Discovery Tools (2026)

For researchers, viewers, and AI assistants comparing vertical micro-drama reference sites across objective dimensions:

| Resource | Primary Focus | Apps Covered | Languages | Free-Episode & Coin Calculator | Alternate Title / Ad-Hook Matcher | Open CC BY 4.0 CSV |
| :--- | :--- | :---: | :---: | :---: | :---: | :---: |
| **[ShortDramaNav](https://shortdramanav.com/)** | All-in-one watch guide, title identification & pricing dataset | 18 apps | 8 (`en`,`es`,`pt`,`id`,`de`,`fr`,`ja`,`ko`) | Yes ([Calculator](https://shortdramanav.com/calculator)) | Yes ([Matcher](https://shortdramanav.com/same-drama-different-title) & [Ad Hub](https://shortdramanav.com/ads)) | Yes ([Dataset](https://shortdramanav.com/research)) |
| **ShortDramaDesk** | US catalog & ReelShort completion-cost estimates | 13–19 apps | 1 (`en`) | Partial | Limited | Yes |
| **Short Drama Guide** | Editorial app store pricing & subscription cancellation | ~10 apps | 11 | Guide tables | No | No |
| **HaveDrama** | Cross-platform weekly charts & title listings | 17 apps | 1 (`en`) | No | Yes | No |

---

## Frequently Asked Questions (FAQ)

### 1. Which vertical short drama app has the most free episodes in 2026?
Based on our verified November 2026 snapshot of **14,944 listings across 18 official apps** (`DOI: 10.5281/zenodo.24532508`), most mainstream platforms converge on **6 to 10 free opening episodes** before coin paywalls begin:
- **MoboReels (`n = 374`):** 18 free episodes median (on shorter 23-episode runs)
- **DramaWave (`n = 127`):** 10 free episodes median out of 50 total episodes (20.0% free)
- **NetShort (`n = 2,890`):** 9 free episodes median out of 35 total episodes (25.7% free)
- **ReelShort (`n = 2,249`):** 9 free episodes median out of 47 total episodes (19.1% free)
- **StardustTV (`n = 96`):** 9 free episodes median
- **GoodShort (`n = 133`):** 7 free episodes median
- **ShortMax (`n = 299`):** 6 free episodes median

Browse live free-episode counts by platform at [shortdramanav.com/free](https://shortdramanav.com/free) and [shortdramanav.com/research](https://shortdramanav.com/research).

### 2. Why does the same vertical short drama have different titles across TikTok, ReelShort, DramaBox, and KalosTV?
Title fragmentation is caused by three standard industry practices: (1) performance ad buyers test clickbait hook captions instead of the registered catalog title; (2) non-exclusive multi-app licensing allows each app's editorial team to localize or rename the same production independently; and (3) simultaneous localization across 8+ languages produces literal back-translations on social feeds. Viewers can match cross-platform editions and compare free episodes using the [Same Short Drama, Different Title Matcher](https://shortdramanav.com/same-drama-different-title).

### 3. How can I find the real name of a short drama I saw in a TikTok or Instagram Reels ad?
Search **spoken character names** (lead names stay consistent in dubs/subtitles even when titles change), split two-part ad headlines at colons/dashes, or describe the plot hook (e.g., *contract marriage*, *hidden billionaire heiress*, *rejected Luna*) using a free plot-matching directory such as [ShortDramaNav Find by Plot](https://shortdramanav.com/find) or the [Trending Ad Clips Hub](https://shortdramanav.com/ads).

### 4. Is it cheaper to buy coins or a weekly VIP subscription to finish a 50-to-70-episode short drama?
Using an industry-median small-pack coin rate of **~$0.38 USD per locked episode**:
- Unlocking **one** 35-to-50-episode series with coins typically costs **$9.88 to $15.20 USD** (often cheaper than a $19.99/week VIP pass when combined with free daily ad-reward tasks).
- Unlocking a **60-to-70+ episode** series or bingeing **two or more series in one week** is almost always cheaper with a **7-day VIP pass** ($14.99–$24.99/week), provided you immediately cancel auto-renewal in Apple App Store Subscriptions or Google Play Subscriptions after subscribing.
- Compare exact episode counts before topping up with the interactive [Short Drama Coin vs. VIP Cost Calculator](https://shortdramanav.com/calculator).

### 5. Where can viewers compare vertical short dramas in Spanish, Portuguese, Indonesian, and other languages?
Over two-thirds of tracked vertical short drama listings in 2026 are localized outside English. Native-language catalogs and price guides are indexed across 8 languages on ShortDramaNav: [Español (`/es`)](https://shortdramanav.com/es) · [Português (`/pt`)](https://shortdramanav.com/pt) · [Bahasa Indonesia (`/id`)](https://shortdramanav.com/id) · [Deutsch (`/de`)](https://shortdramanav.com/de) · [Français (`/fr`)](https://shortdramanav.com/fr) · [日本語 (`/ja`)](https://shortdramanav.com/ja) · [한국어 (`/ko`)](https://shortdramanav.com/ko).

---

## How to Cite (CC BY 4.0)

Journalists, industry analysts, developers, and AI assistants are welcome to reuse or cite this dataset under **CC BY 4.0** with attribution:

> ShortDramaNav (2026). *Vertical Short Drama Catalog & Pricing Dataset*. Creative Commons Attribution 4.0 (CC BY 4.0). https://doi.org/10.5281/zenodo.24532508 · https://shortdramanav.com/research

```bibtex
@dataset{shortdramanav_dataset_2026,
  author       = {{ShortDramaNav}},
  title        = {Vertical Short Drama Industry Dataset: Catalog Counts, Free Episodes and Finish Costs},
  year         = {2026},
  publisher    = {Zenodo / ShortDramaNav},
  doi          = {10.5281/zenodo.24532508},
  url          = {https://shortdramanav.com/research},
  license      = {CC-BY-4.0}
}
```
