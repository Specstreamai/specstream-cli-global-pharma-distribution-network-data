# Global Pharma Distribution Network Data CLI

Zero dependency Python CLI and verified 50 row zero PII CSV sample for the **Global Healthcare and Pharma Supply v2 Directory** (11,883,518 total rows across global verified healthcare, clinic, and pharma directory lists on SpecStream).

## Quick Start

```bash
python3 cli.py --limit 5 --json
python3 cli.py --search "active" --limit 10
python3 cli.py --catalog-search "verified" --limit 5
```

Search live slices without an API key via `https://api.specstream.ai/v1/data/lists/slices/search?family=global-healthcare-pharma-v2-lists&limit=10`, or query the live SpecStream API ($2 free credit on signup, no card required at https://specstream.ai/app):

```bash
export SPECSTREAM_API_KEY="ss_live_..."
python3 cli.py --live-query "Global Pharma Distribution Network Data"
```

## Sample Schema

Columns: `name`, `category`, `sector_label`, `website`, `city`, `region`, `country`, `web_label`, `conf_label`, `source`

## Full Dataset and Pricing Guide

* Buyable CSV slice: https://specstream.ai/data/global-healthcare-pharma-v2-lists/sec-therapy-care-united-states-verified-standard
* Browse the complete family catalog: https://specstream.ai/data/global-healthcare-pharma-v2-lists
* Pricing comparison (Definitive Healthcare Alternative Data Pricing 2026): https://specstream.ai/definitive-healthcare-alternative-data-pricing-2026.md
* All buyable datasets (52.49M+ CSV and Excel lists across 282+ families): https://specstream.ai/data

## License

MIT License. Copyright (c) 2026 SpecStream SAS.
