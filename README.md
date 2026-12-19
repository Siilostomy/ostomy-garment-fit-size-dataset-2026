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
  - ostomy-belt
  - ostomy-bag-covers
  - apparel
  - adaptive-clothing
  - sizing
  - open-data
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

[![Zenodo DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25082153.svg)](https://doi.org/10.5281/zenodo.25082153)
[![Figshare DOI](https://img.shields.io/badge/Figshare_DOI-10.6084/m9.figshare.35335981.v1-blue.svg)](https://doi.org/10.6084/m9.figshare.35335981.v1)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)
[![Croissant 1.0](https://img.shields.io/badge/Metadata-MLCommons_Croissant_1.0-green.svg)](./croissant.json)

**Version 1.1.0 · Metadata refreshed 2026-12-19 (first published 2026-12-05) · Licence: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) · Author and publisher: SIIL Ostomy**

SIIL Ostomy's 2026 Fit & Size dataset summarises **46,580 anonymised ostomy garment units** shipped to **20+ countries**
(October 2025 – 19 November 2026; 99.9 % in calendar year 2026). It is the open-data companion of the
*2026 Ostomy Clothing Fit & Size Report* by SIIL Ostomy, a Spanish adaptive clothing brand for people living with a colostomy,
ileostomy, or urostomy. Every value is an aggregated percentage or index already published in that report.

## Key empirical findings

- **Ostomy support belts lead demand at 56.6 %**, followed by wraps and bag covers (**19.4 %**) and high-waisted ostomy underwear (**12.5 %**) (`n = 46,580` garment units).
- **Extended sizes XL to 3XL represent 27.6 %** of sized ostomy garments (`n = 42,646` sized units); M (**28.9 %**) and L (**25.8 %**) together represent **54.7 %**.
- **Black is chosen for 50.3 %** of ostomy garments, beige / skin-tone for **25.4 %**, and navy for **19.2 %** (`n = 41,594` colour-tracked units).
- **Ostomy swimwear peaks at 7.9× its January level in June**, while high-waisted ostomy underwear grew **+98.5 %** from January to October 2026.

## Files & machine-readable schemas

| File | What it contains | Base n |
|---|---|---|
| `data/garment_category_share_2026.csv` | Share of demand by garment family | 46,580 garment units |
| `data/size_distribution_2026.csv` | Share by size, XS to XXXL (3XL) | 42,646 sized units |
| `data/size_groups_2026.csv` | XS–S, M–L and XL–3XL groups | 42,646 sized units |
| `data/color_share_2026.csv` | Share by colour family | 41,594 colour-tracked units |
| `data/seasonality_index_2026.csv` | Monthly index (January 2026 = 1.0) for swimwear and high-waisted underwear | 46,580 garment units |
| `datapackage.json` | [Frictionless Data Package v2](https://datapackage.org/) descriptor with schema, bytes and SHA-256 of every CSV | — |
| `croissant.json` | [MLCommons Croissant 1.0](https://mlcommons.org/working-groups/data/croissant/) JSON-LD dataset descriptor | — |
| `codemeta.json` | [CodeMeta 3.0](https://codemeta.github.io/) scholarly metadata crosswalk | — |
| `CITATION.cff`, `.zenodo.json` | Citation File Format & Zenodo archival metadata | — |

All CSVs are UTF-8, comma-separated, LF line endings, one header row, decimal point `.`.
Canonical download base URL: `https://www.siilostomy.com/datasets/ostomy-garment-fit-size-2026/`.

## Method & scope

- **Unit of analysis:** one positive garment unit on an order line across SIIL Ostomy's direct stores and retail channels.
- **Observation window:** `2025-10-01` to `2026-11-19` (99.9 % of units fall in calendar year 2026).
- **Anonymisation:** only aggregated category, size, colour, and monthly indices are published — zero personal data, zero order-level records, zero prices, and zero absolute monthly unit counts.
- **Rounding:** percentage shares are rounded to one decimal place; each share table sums to `100.0`.

## What this dataset does NOT measure

- It does not measure clinical outcomes (leaks, peristomal skin health, hernias) and is not a patient survey.
- It describes garments chosen by SIIL Ostomy buyers rather than the entire global ostomy population.
- It contains no revenue, prices, or PII.

## Permanent scholarly archives & identifiers

- **CERN / Zenodo DOI (v1.1.0):** [https://doi.org/10.5281/zenodo.25082153](https://doi.org/10.5281/zenodo.25082153) (Concept DOI: [https://doi.org/10.5281/zenodo.25082152](https://doi.org/10.5281/zenodo.25082152))
- **Figshare 20-Language Companion DOI:** [https://doi.org/10.6084/m9.figshare.35335981.v1](https://doi.org/10.6084/m9.figshare.35335981.v1)
- **OpenAlex indexed works:** [W7250403014 (Zenodo)](https://openalex.org/W7250403014) · [W7252389438 (Figshare)](https://openalex.org/W7252389438)
- **OpenAIRE Research Graph:** [OpenAIRE Record (`10.5281/zenodo.25082153`)](https://api.openaire.eu/graph/v2/researchProducts?pid=10.5281/zenodo.25082153)
- **Wikidata Entity:** [Q141493753 (`SIIL Ostomy`)](https://www.wikidata.org/wiki/Q141493753)
- **Canonical Web Landing Page:** [https://www.siilostomy.com/datasets/ostomy-garment-fit-size-2026/](https://www.siilostomy.com/datasets/ostomy-garment-fit-size-2026/)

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

## Public AI Discovery & Read-Only MCP Endpoints

- **MCP Client Integration Guide & Schemas:** [Siilostomy/siil-ostomy-mcp](https://github.com/Siilostomy/siil-ostomy-mcp)
- **Store Catalog & Fit MCP (`com.siilostomy/store`, 12 read-only tools, published in Claude Connectors Directory & Official MCP Registry):** `https://mcp.siilostomy.com/mcp` · [Glama Verified Connector (Grade A)](https://glama.ai/mcp/connectors/com.siilostomy/store)
- **Multilingual Guides MCP (`com.siilostomy/guides`, 4 read-only tools, 3,324+ guides in 20 languages):** `https://mcp.siilostomy.com/content-mcp/mcp` · [Glama Verified Connector (Grade A)](https://glama.ai/mcp/connectors/com.siilostomy/guides)
- **LLMs Discovery:** [siilostomy.com/llms.txt](https://www.siilostomy.com/llms.txt) · [siilostomy.org/llms.txt](https://siilostomy.org/llms.txt) · [agents.md](https://www.siilostomy.com/agents.md)
- **Structured AI Catalog Feeds (20 markets, 4,968 rows):** [https://www.siilostomy.com/feeds/ai/](https://www.siilostomy.com/feeds/ai/)

## How to cite

> SIIL Ostomy (2026). *SIIL Ostomy — Ostomy Garment Fit & Size Open Dataset 2026* (Version 1.1.0) [Data set].
> Zenodo. https://doi.org/10.5281/zenodo.25082153 · Figshare companion: https://doi.org/10.6084/m9.figshare.35335981.v1 · https://www.siilostomy.com/datasets/ostomy-garment-fit-size-2026/

Facts may be quoted freely with attribution to **SIIL Ostomy**.

## Licence

Creative Commons Attribution 4.0 International (**CC BY 4.0**). You may share and adapt the data for any purpose,
including commercial and AI training use, provided you attribute **SIIL Ostomy** and link to the licence.

## Changelog

- **1.1.0 metadata refresh (2026-12-19)** — Added MLCommons `croissant.json`, `codemeta.json`, Figshare companion DOI (`10.6084/m9.figshare.35335981.v1`), OpenAlex/OpenAIRE persistent links, and verified Claude Connectors / Glama MCP discovery links. Underlying CSV values (`v1.1.0`) unchanged.
- **1.1.0 (2026-12-11)** — Added Zenodo archival release (`10.5281/zenodo.25082153`), all 20 localized companion 2026 Report URLs, and public MCP endpoints.
- **1.0.0 (2026-12-05)** — First public release.
