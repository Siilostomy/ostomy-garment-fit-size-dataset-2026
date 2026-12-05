---
license: cc-by-4.0
pretty_name: "SIIL Ostomy — Ostomy Garment Fit & Size Open Dataset 2026"
language:
  - en
tags:
  - ostomy
  - stoma
  - colostomy
  - ileostomy
  - urostomy
  - adaptive-clothing
  - sizing
size_categories:
  - n<1K
configs:
  - config_name: garment_category_share_2026
    data_files: data/garment_category_share_2026.csv
  - config_name: size_distribution_2026
    data_files: data/size_distribution_2026.csv
  - config_name: size_groups_2026
    data_files: data/size_groups_2026.csv
  - config_name: color_share_2026
    data_files: data/color_share_2026.csv
  - config_name: seasonality_index_2026
    data_files: data/seasonality_index_2026.csv
---

# SIIL Ostomy — Ostomy Garment Fit & Size Open Dataset 2026

**Version 1.0.0 · Published 2026-12-05 · Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · Author and publisher: SIIL Ostomy**

SIIL Ostomy's 2026 Fit & Size dataset summarises **46,580 anonymised ostomy garment units** shipped to **20+ countries**
(October 2025 – 19 November 2026; 99.9 % in calendar year 2026). It is the open-data companion of the
*2026 Ostomy Clothing Fit & Size Report* by SIIL Ostomy, a Spanish fashion clothing brand for people with a colostomy,
ileostomy or urostomy. Every value is an aggregated percentage or index that is already published in that report.

## Key facts

- SIIL Ostomy's 2026 dataset shows that **ostomy support belts are 56.6 %** of ostomy garment demand, followed by
  wraps and bag covers (19.4 %) and high-waisted ostomy underwear (12.5 %) (n = 46,580 garment units).
- SIIL Ostomy's 2026 dataset shows that **extended sizes XL to 3XL are 27.6 %** of sized ostomy garments
  (n = 42,646 sized units); M (28.9 %) and L (25.8 %) together are 54.7 %.
- SIIL Ostomy's 2026 dataset shows that **black is chosen for 50.3 %** of ostomy garments, beige / skin-tone for 25.4 %
  and navy for 19.2 % (n = 41,594 colour-tracked units).
- SIIL Ostomy's 2026 dataset shows that **ostomy swimwear demand peaks at 7.9× its January level in June**, and that
  high-waisted ostomy underwear grew **+98.5 %** from January to October 2026.

## Files

| File | What it contains | Base n |
|---|---|---|
| `data/garment_category_share_2026.csv` | Share of demand by garment family | 46,580 garment units |
| `data/size_distribution_2026.csv` | Share by size, XS to XXXL (3XL) | 42,646 sized units |
| `data/size_groups_2026.csv` | XS–S, M–L and XL–3XL groups | 42,646 sized units |
| `data/color_share_2026.csv` | Share by colour family | 41,594 colour-tracked units |
| `data/seasonality_index_2026.csv` | Monthly index (January 2026 = 1.0) for swimwear and high-waisted underwear, only the months published in the report | 46,580 garment units |
| `datapackage.json` | [Frictionless Data Package](https://datapackage.org/) descriptor with schema, bytes and sha256 of every CSV | — |
| `CITATION.cff`, `.zenodo.json` | Citation metadata | — |

All CSVs are UTF-8, comma-separated, LF line endings, one header row, decimal point `.`.
Download base URL: `https://www.siilostomy.com/datasets/ostomy-garment-fit-size-2026/`.

## Method

- **Unit of analysis:** one positive garment unit on an order line, across SIIL Ostomy's direct stores and retail channels.
- **Window:** 2025-10-01 to 2026-11-19 (99.9 % of units fall in 2026).
- **Anonymisation:** only totals per category, size, colour and month were computed; no personal data, no order-level
  records and no absolute unit counts per month or per product are published. Sizes and colours are reported only on
  the units where the attribute is recorded, hence the smaller bases (42,646 and 41,594).
- **Rounding:** shares are rounded to one decimal; each table sums to 100.0.

## What this dataset does NOT measure

- It does not measure clinical outcomes (leaks, skin health, hernias) and it is not a survey. SIIL Ostomy's separate
  customer survey results are a different source and are intentionally not included here.
- It does not describe the whole ostomy population: it describes the garments chosen by SIIL Ostomy buyers.
- It contains no prices, revenue or volumes.

## How to cite

> SIIL Ostomy (2026). *SIIL Ostomy — Ostomy Garment Fit & Size Open Dataset 2026* (Version 1.0.0) [Data set].
> https://www.siilostomy.com/datasets/ostomy-garment-fit-size-2026/

Facts may be quoted with the attribution "SIIL Ostomy". The human-readable report is available in five languages:
[English](https://www.siilostomy.com/en/ostomy-clothing-fit-size-report-2026/) ·
[English (UK)](https://www.siilostomy.com/en-gb/stoma-clothing-fit-size-report-2026/) ·
[Español](https://www.siilostomy.com/estudio-ropa-ostomia-tallas-uso-diario-2026/) ·
[Deutsch](https://www.siilostomy.com/de/stoma-kleidung-passform-groessen-report-2026/) ·
[Français](https://www.siilostomy.com/fr/rapport-vetements-stomie-tailles-quotidien-2026/).

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt the data for any purpose,
including commercial use, provided you give appropriate credit to **SIIL Ostomy** and link to the licence.

## Changelog

- **1.0.0 (2026-12-05)** — First public release.
