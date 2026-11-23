# Provider follow-up: ASAP and pastoral population data

Checked 23 November 2026. Metadata validation and data-use tests stayed local. No submission to the Climate Data Hub and no message to a data owner. Four dataset records reviewed: three existing ASAP entries plus one new pastoral-population entry. Catalogue now has 168 cards, including 35 dataset cards.

## ASAP gap reconciliation

Of the original eleven questions, **two closed, five narrowed and four remain open without resolution**. A newly observed broken raster route adds one open question: **ten current ASAP gaps**. The [reconciliation CSV](2026-11-23-asap-gap-reconciliation.csv) preserves decisions on the original eleven; [gap register](../gaps.csv) holds the remaining questions and new failure.

**Closed:**

- `citation`: the provider download page explicitly asks users of downloaded ASAP data to cite its v8 warning-classification report. Added that structured citation. A dedicated dataset DOI was not necessary to answer the provider's requested-citation question; the report DOI is not assigned as the indicator dataset DOI.
- `temporal.reference`: provider Explorer JavaScript maps date IDs ending 01, 11 and 21 to days 1–10, 11–20 and 21–month end. These are dekad start labels, distinct from publication dates.

**Narrowed:** indicator component licences and licensor identities; warning algorithm lineage and delivery freshness; crop-calendar maintenance. Immutable archive identifiers, full indicator footprint, conflicting indicator encoding/baseline text and current crop-calendar release/reference-period linkage remain unresolved.

## Indicator licensing evidence

| Component | Provider evidence | Assessment and remaining boundary |
|---|---|---|
| CHIRPS v3 | [CHC producer page](https://chc.ucsb.edu/data/chirps3) explicitly links CC BY 4.0, alongside public-domain wording | Attribution-compatible reuse supported; retain attribution rather than assume no obligations |
| AgERA5 | [CDS dataset](https://cds.climate.copernicus.eu/datasets/sis-agrometeorological-indicators?tab=overview), embedded JSON-LD `license=https://spdx.org/licenses/CC-BY-4.0` | Current upstream product terms identified |
| C3S soil moisture | [CDS dataset](https://cds.climate.copernicus.eu/datasets/satellite-soil-moisture?tab=overview), same explicit CC-BY-4.0 JSON-LD | Current upstream terms identified; does not by itself document every JRC gapfilling/legacy product |
| JRC filtered FPAR | [JRC-authored data card](https://github.com/WUR-AI/AgML-CY-Bench/blob/main/data_preparation/global_fpar_500m/README.md), authored by Michele Meroni, names JRC D.5 owner and CC BY 4.0 | Direct producer-authored evidence, but describes an older MODIS/VIIRS series; mapping to current outputs remains incomplete |
| JRC-derived and legacy holdings | [ASAP download data notice](https://agricultural-production-hotspots.ec.europa.eu/download.php) authorizes acknowledged reuse | Keep portfolio rights `varies`; current derived-product coverage, legacy ECMWF holdings and any additional parties/notices still require confirmation |

The [v9 transition notice](https://agricultural-production-hotspots.ec.europa.eu/notification_v9.php) confirms the system change on 15 September 2026. It says WSI retains CHIRPS v2 until full-archive reprocessing planned for Q1 2027; the older homepage cue suggested December 2026. This is a documented dependency, not a new CHIRPS v2 daily shortlist. The notice also explains provisional/final consolidation and says updated methodology documentation is planned for Q2 2027. System version does not identify the exact algorithm or boundary revision in every delivered file.

## Warning freshness and data availability

Three sorted public WFS crop queries still returned **2026-09-01**. Following the live Explorer's own JavaScript download route at `/ows`, including `viewparams=reference_date:2026-11-01`, also returned September 1. This strengthens the evidence of a route/date problem; it does not establish its cause.

Both warning ZIPs were modified on **21 November**, with samples containing **2026-11-01**. The Explorer hidden `refdate` also held November 1. Under the documented five-day latency, warnings for November 1–10 are expected November 15, and November 11–20 on November 25. Thus the sampled archive date is consistent with the latest expected period on November 23. A changed file timestamp does not imply a new observation period. Complete CSV date extents were not enumerated.

New warning snapshot: **104,793,702 compressed bytes** for two ZIPs, containing two CSVs and two dictionaries. CSV sizes sum to **1,866,045,488 expanded bytes**. The previous 19 November totals remain historical evidence in the earlier report.

The independent indicator reader found a new failure: 20261021 discovery reports final rainfall, but its exact advertised TIFF and directory return HTTP 404. The prior 19 November successful TIFF sample is historical evidence only. The reader followed the documented statistics form and decoded a working anonymous Eswatini CSV. Its `ECMWF-CHIRPS` sensor label and `asap-version: 7.0` header do not establish current v9/CHIRPS3 lineage. The final YAML links that working fallback and explicitly records the raster failure. Full indicator archive size and physical file count remain unknown.

## New pastoral-population dataset

The [Scientific Data descriptor](https://www.nature.com/articles/s41597-026-08351-4), published 22 November 2026, links the [OSF dataset](https://doi.org/10.17605/OSF.IO/3SM4H). No existing catalogue duplicate was found. Added one dataset card with the paper as a related link, retaining the dataset's 2025 release identity from OSF rather than treating the new paper as a new dataset release.

Provider paper and OSF licence endpoint agree: **dataset CC BY-NC 4.0**. The paper itself is CC BY 4.0. Non-commercial restriction remains visible; the dataset does not qualify for unrestricted federation. A full WorldPop TIFF download showed striped, untiled storage and no overviews; conversion is needed for cloud-format access. Two small CSVs were decoded independently. The sample describes estimated people within classified pastoral zones, not individually identified pastoralists or seasonal movements.

Recursive OSF manifest totals **265,349,029 bytes / 36 files**: two TIFFs, ten CSVs, twenty shapefile components representing four layers, and four PNG plots. Counts include plots, exclude the external paper/supplements and unlocated code, and do not estimate converted sizes. Provider citation names version 1.0 (2025). Dataset DOI was found and verified by the fresh reader, then added. Copyright holder is blank in OSF, and the early paper's GitHub code URL is empty; both remain logged questions.

## Fresh entry-only tests and local validation

Fresh independent readers received isolated candidate YAMLs and linked-provider-only instructions. They could not read the repository, gap register or author research. [Machine-readable results](2026-11-23-provider-follow-up.json) retain final entry hashes, observations, failed routes and local profile diagnostics.

| Entry | Result | Scope and limit |
|---|---|---|
| ASAP indicators | Working statistics fallback: Hhohho crop rainfall **5.774 mm**, 21–31 October 2026; advertised raster **404** | One country CSV, 419,686 bytes, 5,452 rows; export lineage unconfirmed |
| ASAP warnings | Corrientes, Argentina: crop code **5 / Warning level 2**, rangeland **0 / No warning**, November 1–10 | Bounded ZIP prefix plus separate stale WFS probe; full archive not enumerated |
| Pastoral population | Kenya pastoral-zone WorldPop estimate **5,925,060 people**; continental pastoral-zone estimate **87,851,024** | 2020 reference population, mixed-year model inputs; estimates are not observed identities |

Three entry-only tests returned interpreted observations. Indicator result is specifically statistics-success plus raster-failure, not a raster pass. The unchanged calendar download routes retain their 19 November successful test; this follow-up added provider maintenance evidence, not a new calendar-data test. Metadata-only follow-ups reconciled the pastoral DOI/citation and indicator fallback without repeating successful sample requests.

Catalogue schema, duplicate ID/URL, licence consistency and Astro build checks passed. All four metadata records remain `draft_with_gaps`: indicators lack reconciled portfolio licence/licensor/version; warnings and calendars lack confirmed dataset versions; pastoral population lacks identified licensor. Missing fields remain distinct from inventory review completion. No records were sent for external validation.

## Dataset mapping summary

| Dataset/release and provider route | Format / preparation | Redistribution / conditions | Access | Can federate? | Download bytes and scope | Count and unit | Evidence/date/open questions |
|---|---|---|---|---|---|---|---|
| ASAP indicators, changing provider archive/statistics | Mixed formats; working generated CSV; historical tiled TIFF currently unavailable | Varies; common-input CC BY evidence, unresolved derived/legacy coverage | Anonymous statistics; advertised raster 404 | Unconfirmed across portfolio; tested CSV requires conversion | Entire archive unknown; working Eswatini subset 419,686 bytes | Full physical files unknown; 5,452 rows in sample | Provider pages, discovery and export, 2026-11-23; licence scope, lineage, availability and manifest |
| ASAP warning history snapshot modified 2026-11-21 | Convert ZIP/CSV for selective historical access | EC acknowledgement reuse notice for tables; geometry separate | Anonymous ZIP ranges; stale WFS accessible | No: convert/rehost historical delivery | 104,793,702 bytes, both history ZIPs | 2 ZIPs; 2 CSVs + 2 dictionaries | Live file headers/directories and samples, 2026-11-23; algorithm and WFS freshness |
| ASAP crop-calendar tables, snapshot checked 2026-11-19 | ZIP/CSV; small conversion task | EC acknowledgement notice for tables | Anonymous reads verified 2026-11-19 | No in current format | 29,664 bytes, both calendar ZIPs | 2 ZIPs; 287 + 3,068 rows | Maintenance record revisited 2026-11-23; current reference period/update identity unknown |
| Pastoral-population Africa v1.0 (2025), OSF | Striped TIFF, CSV, shapefiles; convert | CC BY-NC 4.0; attribution/non-commercial; additional permission for broader use | Anonymous actual file reads | No: format plus limited rights | 265,349,029 bytes, complete inspected OSF file inventory | 36 files; 2 rasters, 10 tables, 4 vector layers in 20 files, 4 plots | OSF manifest/licence, descriptor, 2026-11-23; code route and copyright holder |

Four dataset records assessed; zero newly qualify for direct federation. Three scoped complete-distribution byte totals are known (calendar carried forward with its original date), one entire archive total unknown. Indicator subset bytes are not extrapolated. A private JRC draft groups the ten open ASAP fields into six requests for Pete's review; no email sent.
