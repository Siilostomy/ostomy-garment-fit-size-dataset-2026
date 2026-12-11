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

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25082153.svg)](https://doi.org/10.5281/zenodo.25082153)

**Version 1.1.0 · Updated 2026-12-11 (first published 2026-12-05) · Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · Author and publisher: SIIL Ostomy**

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
| `CITATION.cff`, `.zenodo.json` | Citation and Zenodo archival metadata | — |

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

## Companion 2026 Reports (20 Languages)

| Language | Locale | Report URL |
|---|---|---|
| English (US / Global) | `en` | [https://www.siilostomy.com/en/ostomy-clothing-fit-size-report-2026/](https://www.siilostomy.com/en/ostomy-clothing-fit-size-report-2026/) |
| English (UK) | `en-gb` | [https://www.siilostomy.com/en-gb/stoma-clothing-fit-size-report-2026/](https://www.siilostomy.com/en-gb/stoma-clothing-fit-size-report-2026/) |
| Español | `es` | [https://www.siilostomy.com/estudio-ropa-ostomia-tallas-uso-diario-2026/](https://www.siilostomy.com/estudio-ropa-ostomia-tallas-uso-diario-2026/) |
| Français | `fr` | [https://www.siilostomy.com/fr/rapport-vetements-stomie-tailles-quotidien-2026/](https://www.siilostomy.com/fr/rapport-vetements-stomie-tailles-quotidien-2026/) |
| Deutsch | `de` | [https://www.siilostomy.com/de/stoma-kleidung-passform-groessen-report-2026/](https://www.siilostomy.com/de/stoma-kleidung-passform-groessen-report-2026/) |
| Italiano | `it` | [https://siilostomy.org/it/blogs/blog-stomia/rapporto-abbigliamento-stomia-taglie-2026](https://siilostomy.org/it/blogs/blog-stomia/rapporto-abbigliamento-stomia-taglie-2026) |
| Polski | `pl` | [https://siilostomy.org/pl/blogs/blog-stomijny/raport-odziez-stomijna-rozmiary-2026](https://siilostomy.org/pl/blogs/blog-stomijny/raport-odziez-stomijna-rozmiary-2026) |
| Čeština | `cs` | [https://siilostomy.org/cs/blogs/stomicky-blog/zprava-stomicke-obleceni-velikosti-2026](https://siilostomy.org/cs/blogs/stomicky-blog/zprava-stomicke-obleceni-velikosti-2026) |
| Slovenčina | `sk` | [https://siilostomy.org/sk/blogs/stomia-blog/sprava-stomicke-oblecenie-velkosti-2026](https://siilostomy.org/sk/blogs/stomia-blog/sprava-stomicke-oblecenie-velkosti-2026) |
| Svenska | `sv` | [https://siilostomy.org/sv/blogs/stomi-blogg-1/stomiklader-storlekar-och-vardag-rapport-2026](https://siilostomy.org/sv/blogs/stomi-blogg-1/stomiklader-storlekar-och-vardag-rapport-2026) |
| Norsk (Bokmål) | `nb` | [https://siilostomy.org/nb/blogs/stomi-blogg/stomiklaer-passform-storrelser-rapport-2026](https://siilostomy.org/nb/blogs/stomi-blogg/stomiklaer-passform-storrelser-rapport-2026) |
| Dansk | `da` | [https://siilostomy.org/da/blogs/stomi-blog/stomitoj-pasform-storrelser-rapport-2026](https://siilostomy.org/da/blogs/stomi-blog/stomitoj-pasform-storrelser-rapport-2026) |
| Suomi | `fi` | [https://siilostomy.org/fi/blogs/avanneblogi/avannevaatteet-koot-ja-kaytto-raportti-2026](https://siilostomy.org/fi/blogs/avanneblogi/avannevaatteet-koot-ja-kaytto-raportti-2026) |
| Nederlands | `nl` | [https://siilostomy.org/nl/blogs/stoma-blog/stoma-kleding-maten-en-gebruik-rapport-2026](https://siilostomy.org/nl/blogs/stoma-blog/stoma-kleding-maten-en-gebruik-rapport-2026) |
| Ελληνικά | `el` | [https://siilostomy.org/el/blogs/blog-stomias/ekthesi-rouxa-stomias-megethi-2026](https://siilostomy.org/el/blogs/blog-stomias/ekthesi-rouxa-stomias-megethi-2026) |
| Magyar | `hu` | [https://siilostomy.org/hu/blogs/sztoma-blog/sztoma-ruhazat-meretek-jelentes-2026](https://siilostomy.org/hu/blogs/sztoma-blog/sztoma-ruhazat-meretek-jelentes-2026) |
| Română | `ro` | [https://siilostomy.org/ro/blogs/blog-stomie/raport-imbracaminte-stoma-marimi-2026](https://siilostomy.org/ro/blogs/blog-stomie/raport-imbracaminte-stoma-marimi-2026) |
| Português | `pt` | [https://siilostomy.org/pt/blogs/blog-estomia-pt/relatorio-roupa-ostomia-tamanhos-2026](https://siilostomy.org/pt/blogs/blog-estomia-pt/relatorio-roupa-ostomia-tamanhos-2026) |
| Hrvatski | `hr` | [https://siilostomy.org/hr/blogs/stomia-blog/izvjesce-odjeca-za-stomu-velicine-2026](https://siilostomy.org/hr/blogs/stomia-blog/izvjesce-odjeca-za-stomu-velicine-2026) |
| 日本語 | `ja` | [https://siilostomy.org/ja/blogs/sutoma-blog/sutoma-irui-saizu-deta-repoto-2026](https://siilostomy.org/ja/blogs/sutoma-blog/sutoma-irui-saizu-deta-repoto-2026) |

## Machine-Readable Discovery & MCP Endpoints

- **Open Dataset landing page:** https://www.siilostomy.com/datasets/ostomy-garment-fit-size-2026/
- **Zenodo permanent record (DOI):** https://doi.org/10.5281/zenodo.25082153 (all-versions concept DOI: https://doi.org/10.5281/zenodo.25082152)
- **Wikidata entity:** https://www.wikidata.org/wiki/Q141493753
- **LLMs guides:** https://www.siilostomy.com/llms.txt · https://siilostomy.org/llms.txt
- **Structured AI catalog feeds (20 markets, 4,989 rows):** https://www.siilostomy.com/feeds/ai/
- **Public read-only MCP endpoints:** `https://mcp.siilostomy.com/mcp` (`com.siilostomy/store`) · `https://mcp.siilostomy.com/content-mcp/mcp` (`com.siilostomy/guides`)

## How to cite

> SIIL Ostomy (2026). *SIIL Ostomy — Ostomy Garment Fit & Size Open Dataset 2026* (Version 1.1.0) [Data set].
> Zenodo. https://doi.org/10.5281/zenodo.25082153 · https://www.siilostomy.com/datasets/ostomy-garment-fit-size-2026/

Facts may be quoted with the attribution "SIIL Ostomy".

## Licence

Creative Commons Attribution 4.0 International (CC BY 4.0). You may share and adapt the data for any purpose,
including commercial use, provided you give appropriate credit to **SIIL Ostomy** and link to the licence.

## Changelog

- **1.1.0 (2026-12-11)** — Added Zenodo archival metadata, all 20 localized companion 2026 Report URLs, and public machine-readable discovery / MCP endpoints. Underlying CSV values unchanged.
- **1.0.0 (2026-12-05)** — First public release.
