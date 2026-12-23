---
license: cc0-1.0
pretty_name: "Airline Baggage Fee & Cabin Size Index 2026 (Watchdog Live Dataset)"
task_categories:
  - tabular-classification
  - question-answering
language:
  - en
tags:
  - aviation
  - airlines
  - baggage-fees
  - travel-pricing
  - consumer-index
  - living-dataset
size_categories:
  - n<1K
configs:
  - config_name: watchdog_verified_core
    data_files:
      - split: train
        path: data.csv
  - config_name: global_125_airlines_audit
    data_files:
      - split: train
        path: companion-125-airlines-audit.csv
---

# Airline Baggage Fee & Cabin Size Index 2026

> **Canonical Live Calculator & Full 125-Airline Sizer:** [CabinFitCheck (cabinfitcheck.com)](https://cabinfitcheck.com/)  
> **Watchdog Live Verification Run:** `2026-12-23T16:23:49.659Z` (HTTP `200` on `9/9` flagship carrier policy URLs · `0` blocked · `0` errors)  
> **Global Companion Audit:** `125` airlines audited on `2026-09-15` across 5 world regions  
> **License:** `CC0-1.0` (Public Domain — free for journalism, academic research, data visualization, and commercial AI workflows)

## Key Verified Findings (2026-12-23)

- **3× Weight Cap Spread Across European Flag & Low-Cost Carriers:** British Airways permits **23 kg** in its `56×45×25 cm` cabin roller, versus **15 kg** on easyJet (`56×45×25 cm`), **10 kg** on Ryanair/Wizz Air/Vueling, and **8 kg** on Lufthansa (`55×40×23 cm`).
- **Live Watchdog Policy Delta Detected on Dec 23, 2026:** Lufthansa's official carry-on page now publishes `40 × 30 × 15 cm` for personal items (versus `40 × 30 × 10 cm` in the Sept 2026 baseline), while Southwest Airlines flags a Rapid Rewards transition effective **January 1, 2027**, and United Airlines lists an **April 3, 2026** effective date with **`$35–$75`** baggage fee signals.
- **Gate Penalties Up to `$99` / `€91` Across the 125-Airline Global Audit:** In the companion 125-airline CabinFitCheck matrix (Europe `50`, Asia-Pacific `28`, North America `18`, Middle East & Africa `16`, Latin America `13`), **`36` airlines exclude overhead rollers on Basic fares**, **`24` enforce `extreme` sizer checks**, and gate fees peak at **`$99` (`~€91`)** on Spirit and Frontier and **`€46–€75` / `£60–£65`** on major European carriers.

## Verified Core Table (9 Live Watchdog-Monitored Flagship Airlines · `2026-12-23`)

| Airline (IATA) | Type | Free Personal Bag | Overhead Cabin Bag | Overhead Weight Cap | Included on Basic? | Gate Fee Range | Official Primary Source |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Ryanair (FR) | ULCC | `40x30x20 cm` | `55x40x20 cm` | 10 kg | No (paid/Priority) | €46–€75 | [Official Policy](https://www.ryanair.com/gb/en/useful-info/help-centre/fees) |
| easyJet (U2) | LCC | `45x36x20 cm` | `56x45x25 cm` | 15 kg | No (paid/Priority) | £48 / €58 | [Official Policy](https://www.easyjet.com/en/help/baggage/cabin-bags) |
| Delta Air Lines (DL) | Flag | `45x35x20 cm` | `56x35x23 cm` | No published kg cap | Yes | $35–$75 | [Official Policy](https://www.delta.com/us/en/baggage/carry-on-baggage) |
| Wizz Air (W6) | ULCC | `40x30x20 cm` | `55x40x23 cm` | 10 kg | No (paid/Priority) | €46–€65 | [Official Policy](https://wizzair.com/en-gb/help-centre/booking-information-and-services/baggage/baggage-allowance) |
| Vueling (VY) | LCC | `40x30x20 cm` | `55x40x20 cm` | 10 kg | No (paid/Priority) | €59–€75 | [Official Policy](https://www.vueling.com/en/vueling-services/prepare-your-trip/luggage) |
| British Airways (BA) | Flag | `40x30x15 cm` | `56x45x25 cm` | 23 kg | Yes | £65 / €75 | [Official Policy](https://www.britishairways.com/content/information/baggage-essentials) |
| Lufthansa (LH) | Flag | `40x30x10 cm` | `55x40x23 cm` | 8 kg | Yes | €55–€75 | [Official Policy](https://www.lufthansa.com/xx/en/carry-on-baggage) |
| United Airlines (UA) | Flag | `43x25x22 cm` | `56x35x23 cm` | No published kg cap | No (paid/Priority) | $65 ($40 + $25 gate) | [Official Policy](https://www.united.com/en/us/fly/baggage/carry-on-bags.html) |
| Southwest Airlines (WN) | LCC | `45x35x20 cm` | `61x40x25 cm` | No published kg cap | Yes | $35–$75 | [Official Policy](https://support.southwest.com/helpcenter/s/article/carryon-baggage-policy) |

## Files in This Repository

| File | Rows | Scope & Verification Standard |
| :--- | ---: | :--- |
| `data.csv` & `data.json` | **9** | Live Watchdog HTTP-200 verified flagship carriers (`2026-12-23`), each with official carrier URL, SHA-256 content hash prefix, extracted live signals, and audited dimensions/gate fees. |
| `companion-125-airlines-audit.csv` | **125** | Complete 125-airline CabinFitCheck global audit (`2026-09-15`) covering 5 global regions. |
| `CITATION.cff` | — | Citation File Format 1.2.0 metadata ready for automatic **Zenodo DOI** minting on GitHub Release. |
| `LICENSE` | — | Full Creative Commons CC0 1.0 Universal Public Domain Dedication legal text. |
| `embed-widget-snippet.html` | — | Sandboxed zero-CLS `<iframe>` snippet with optional 100% brand-anchor `rel="nofollow"` credit. |

## Methodology & Transparency

1. **Automated Watchdog Verification:** Every core record in `data.csv` is fetched directly from the airline's official baggage policy URL (zero anti-bot bypasses, HTTP 200 verified) using `portfolio-watchdog`, recording normalized text SHA-256 hashes and structured regex signals (prices, dimensions, weights, dates).
2. **Audit Baseline Merge:** Dimensions, strictness tiers, and EUR/USD approximate gate fees are cross-referenced with CabinFitCheck's audited `airlines-2026.json` (`2026-09-15`). Any discrepancy between the live Watchdog scrape and the baseline is preserved transparently in `watchdog_freshness_note` (e.g., Lufthansa `40×30×15 cm`).
3. **Limitations:** Some carriers (such as Vueling) render interactive fare tabs via client-side JavaScript; Watchdog tracks policy copy updates via `contentHash` while baseline dimensions come from manual carrier table verification. Gate fees vary by route, airport, and currency exchange rates.

## Quick Start (Python / HuggingFace / Node.js)

```python
import pandas as pd
df = pd.read_csv("data.csv")
print(df[["airline_name", "personal_bag_cm", "cabin_bag_cm", "gate_fee_label", "official_source_url"]])
```

```python
from datasets import load_dataset
ds = load_dataset("DONJELESEIN/airline-baggage-fee-index-2026", "watchdog_verified_core")
```

## Cross-Platform Entity Links

- **Interactive Calculator & 125-Airline Sizer:** [https://cabinfitcheck.com/](https://cabinfitcheck.com/)
- **GitHub Repository:** `https://github.com/DONJELESEIN/airline-baggage-fee-index-2026`
- **Release Tag:** `v2026.12.23` (Zenodo DOI ready via `CITATION.cff`)
- **HuggingFace Dataset:** `https://huggingface.co/datasets/DONJELESEIN/airline-baggage-fee-index-2026`
- **Kaggle Dataset:** `https://www.kaggle.com/datasets/donjelesein/airline-baggage-fee-index-2026`

## Cite This Index

> CabinFitCheck (2026). *Airline Baggage Fee & Cabin Size Index 2026* (Version 2026.12.23) [Dataset]. CC0-1.0. https://cabinfitcheck.com/
