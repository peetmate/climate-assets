# Provider follow-up, 25 November 2026

Screened the gap register for all **35 dataset cards** and refreshed **three** entries against provider sources: HarvestStat Africa, CRA5 and household consumption. The other 32 datasets retain their earlier dated evidence; this is not a new whole-catalogue access test. All 35 had already completed an inventory review. Unknowns remain acceptable.

**Three of seven open fields are resolved; one obsolete mirror-scope question is retired.** Three original fields remain: licensing-party contact identities, one per record. A fresh reader also flagged a new CRA5 file-count versus unique-frame question, now logged. They do not negate the explicit data reuse grants. All three entries remain `draft_with_gaps` under local CDH v0.5.0 profile checks because that role is required. No record was submitted to CDH. Three concise optional owner drafts are held privately for Pete's review; none was sent.

## Changes supported by provider evidence

### HarvestStat Africa v1.2 / Dryad release 12

The [official GitHub release](https://github.com/HarvestStat/HarvestStat-Africa/releases/tag/v1.2) supplies a complete 94,024,434-byte ZIP. Independently downloaded files match every filename, size and SHA-256 in the [six-file Dryad inventory](https://datadryad.org/api/v2/versions/452999/files). The deposit's [CC0 grant](https://api.datacite.org/dois/10.5061/dryad.vq83bk42w) therefore has a verified complete anonymous mirror.

Closed `data.complete_release`. Retired `license.mirror`: the selected release now has full deposit identity, and the question about additional GitHub-only components is outside this scope. Their licence coverage was not established. Badges change from rights/access `varies` to `allowed` / `anonymous`. Conversion remains necessary.

The six deposit files total 94,023,588 bytes. Two are nested ZIPs. Their central directories declare 32 raw CSVs totalling 1,496,327,408 bytes and five Shapefile components totalling 7,953,404 bytes. Replacing the nested ZIPs by their members gives **41 files / 1,538,099,934 bytes** fully expanded. These are directory-declared sizes, not a completed expansion/CRC check of every nested payload. The outer ZIP, deposit and expanded volumes are alternative representations, not additive. Converted storage remains unknown.

Card wording now distinguishes the old paper's measurement count from the v1.2 row count. The fresh reader confirmed 217,487 rows, 33 countries, 92 crop labels, 1,041 statistical geographic identifiers and 1,128 boundary features. Records and boundaries join by `fnid`.

### CRA5 selected revision 0e83ac8

The [17 April 2026 revision](https://huggingface.co/datasets/taohan10200/CRA5-Dataset/tree/0e83ac8c9973815078136dd54b1b59a80f0cdde1) explicitly declares CC BY 4.0. Its [commit diff](https://huggingface.co/datasets/taohan10200/CRA5-Dataset/commit/0e83ac8c9973815078136dd54b1b59a80f0cdde1.diff) changes only README.md. All 46 directory object IDs—45 annual directories and the assets directory—match DOI predecessor ff67f4d. The [data descriptor](https://www.nature.com/articles/s41597-026-07381-2) separately confirms the data grant; article and decoder software terms remain distinct.

Closed `license` by selecting the current explicitly licensed distribution. The DOI's historical CDLA-Sharing declaration is preserved as provenance, not claimed to have been retroactively corrected. Rights badge is now `allowed`; complete-hour decoding and conversion are still needed for selective cloud access.

The [selected tree-size endpoint](https://huggingface.co/api/datasets/taohan10200/CRA5-Dataset/treesize/0e83ac8c9973815078136dd54b1b59a80f0cdde1) reports **951,184,000,259 bytes**. File count remains 403,257 because the data subtrees are unchanged: 403,248 bitstreams plus nine ancillary files. README.md alone is 165 bytes smaller. Counts describe stored files, not unique observation times. The paper reports 394,464 hourly frames versus 403,248 stored bitstreams; their relationship remains unreconciled. A new `inventory.unique_times` question records this discrepancy without inferring extra coverage. The matching checkpoint adds about 1.62 GB; reconstructed float32 data require substantially more memory/storage.

### Household consumption v2.0

Closed `variables.qa` using [provider Table 3](https://www.nature.com/articles/s41597-026-07919-4/tables/3), corroborating [versioned production code](https://api.figshare.com/v2/articles/31951353/versions/2), and actual pixels. Separate dictionaries now link to each QA raster. Code 2 means a missing economy total in observed-only rasters, but a regional residual fill in completed rasters. Completed code 6 denotes an interpolated regional aggregate. NoData 255 differs from category 0 outside the built-up mask. The economy-year table's QA status follows the completed variant.

The [deposit](https://zenodo.org/api/records/21122277) still reports **4,208,993,451 bytes / 73 files**: 72 GeoTIFFs plus one metadata CSV. Data licence remains CC BY 4.0. These are nationally constrained model allocations, not surveyed local expenditure. Conversion remains necessary.

## Dataset mapping summary

| Dataset, release and provider route | Cloud format / preparation | Redistribution / conditions | Data access | Can federate? | Download size and scope | Element count and unit | Provider evidence, date and open questions |
|---|---|---|---|---|---|---|---|
| HarvestStat v1.2; complete GitHub mirror of Dryad release 12 | Convert CSV and GeoPackage/Shapefile to Parquet/GeoParquet | Allowed: exact CC0 deposit files; unrelated repository components excluded | Anonymous full release download | No: conversion | 94,023,588 B deposit; 94,024,434 B wrapper; 1,538,099,934 B declared fully expanded | 6 deposit files; 41 fully expanded files including documentation | Release, checksums and nested ZIP directories checked 25 November; CC0 dedicating party unspecified |
| CRA5 0e83ac8; Hugging Face | Decode complete hours, then convert physical variables | Allowed: CC BY 4.0, credit/link/mark changes | Anonymous bitstream and checkpoint routes | No: decoding/conversion | 951,184,000,259 B full selected repository; checkpoint separate | 403,257 files, including 9 ancillary files; not unique times | Current grant, diff and identical subtrees checked 25 November; named licensing party and unique-time reconciliation unknown |
| Household consumption v2.0; Zenodo 21122277 | Convert GeoTIFF/CSV for selective cloud access; inspected QA TIFFs have no overviews | Allowed: CC BY 4.0, credit/link/mark changes | Anonymous QA rasters and metadata CSV | No: conversion | 4,208,993,451 B full deposit | 73 files: 72 TIFFs and 1 CSV | Provider QA dictionary, archived code, manifest and pixels checked 25 November; named licensing party unknown |

Batch: **3 reviewed / 0 pending; 0 qualify for direct federation**. Full-release download sizes: **3 known, 0 subset-only, 0 unconfirmed**. Converted sizes remain unknown. Reuse and access improved without asserting that these distributions are already cloud-ready.

## Entry-only tests and local checks

Fresh independent readers received only an isolated candidate YAML and instructions to follow its URLs anonymously. No title searching, gap register, sibling entries or previous test outputs were supplied. Final YAML hashes and complete results are saved in the companion JSON.

- **HarvestStat:** Mombasa maize, annual 2010: 1,063.314 tonnes production, 1,203.3 ha area, 0.8836649215 t/ha yield, QC 0. Same-release boundary join succeeded for `KE2013A101`. All six release members independently match Dryad.
- **Household consumption:** 2024 Sana'a pixel is observed QA 2 / completed QA 2, with different meanings. New York is 2 / 6; Bogotá is 1 / 1. Economy-year CSV confirms each interpretation. Two complete QA rasters plus CSV total 26,059,797 downloaded data bytes; all MD5 values match. The independent reader's licence/manifest fetch timed out, so its access/interpretation pass is separate from the main reviewer's successful current Zenodo API verification.
- **CRA5:** exact entry instructions ran unchanged in an isolated Python 3.10 CPU environment. Reconstructed 2 m air temperature was **298.3111572265625 K** at **0°N, 0°E**, **1979-01-01 00:00 UTC** (channel 263, row 360, column 0). The 2,386,828-byte bitstream matched its recorded SHA-256; the matching checkpoint was 1,619,702,223 bytes. Full array shape was 268 × 721 × 1,440; the value is a lossy reanalysis reconstruction, not an instrument observation. Decoding took 15.92 seconds after dependency/checkpoint setup; total setup and transfer time was substantially longer.

**All three fresh entry-only tests yielded interpreted values.** Their outcomes are independent of local profile compliance and federation eligibility.

Catalogue schema and duplicate/licence checks passed for 168 entries. Astro build passed. Local profile checks identify only the three already-logged missing licensor roles. Partial inventory status is retained; no external validation requested.

## Remaining catalogue gaps

After this batch: **66 open fields across 31 of 35 dataset cards**, from 69 before this batch: three resolved, one retired, one newly logged. Of those, 25 are `contact.licensor`; these are contact-role gaps rather than evidence that all 25 licences prohibit reuse. Existing local profile totals remain 7 ready and 28 partial.

The current badge filter still identifies three directly federatable routes: WRI forest-loss drivers, ForTy confidence COGs and GMID. These classifications retain their previous dated access evidence and were not retested in this batch.

Full-release byte totals remain unconfirmed for nine cards: Digital Earth Africa discovery service, UNFCCC interface, WFP Humanitarian Data Cube service, BURGER, WorldPop covariates, MERGE, original JECAM release, Forest Data Partnership and ASAP indicators. A subset size or service collection count does not fill this gap.

Physical file totals remain unconfirmed for six of those: Digital Earth Africa, UNFCCC, WFP, BURGER, Forest Data Partnership and ASAP indicators. Their counts of listings, collections, storm durations or commodity–year layers are useful scope indicators, not file counts. All other unknowns remain in the gap register. ASAP questions already sent to JRC are unchanged; this batch sent no correspondence.

See [gap reconciliation](2026-11-25-gap-reconciliation.csv), [provider evidence](2026-11-25-provider-evidence.json) and [entry-only results](2026-11-25-entry-only-tests.json).
