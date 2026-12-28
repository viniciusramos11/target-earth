# Data Sources & Reflectance Notes

> **Status:** Reference documentation. Ingestion worker and backfill script are not implemented yet (planned for Milestones 1–3).

## Copernicus Sentinel & Why Sentinel-2

The European Union's **Copernicus** programme operates the Sentinel Earth-observation satellite family. Target Earth uses **Sentinel-2 (MSI — Multispectral Instrument)** Level-2A (bottom-of-atmosphere surface reflectance) data because:
- **Spatial resolution:** 10 m pixels in the visible (`blue`, `green`, `red`) and near-infrared (`nir`) bands are well suited for deforestation boundaries and reservoir shoreline changes.
- **Revisit cadence:** Twin satellites provide frequent coverage (around 5 days globally under clear skies).
- **Open licensing:** Free, unrestricted access on AWS public datasets in `us-west-2` avoids cross-region data transfer fees when Lambda runs in `us-west-2`.

## Primary STAC API & Collections

- **STAC API:** `https://earth-search.aws.element84.com/v1/` (public, **no SLA**).
- **Primary collection:** `sentinel-2-c1-l2a`
  - **Bucket:** `s3://e84-earth-search-sentinel-data` (public anonymous, **non-requester-pays**, `us-west-2`).
  - **Semantic asset keys:** `blue`, `green`, `red`, `nir`, `scl`, `visual`.
  - **MGRS tile field:** `grid:code` (e.g., `MGRS-20LMR`, `MGRS-11SQA`).
- **Legacy fallback collection (early-year backfill gaps only):** `sentinel-2-l2a`
  - **Bucket:** `s3://sentinel-cogs` (public anonymous, `us-west-2`).
  - Use only to fill early-year backfill gaps where `sentinel-2-c1-l2a` has missing dates, **deduplicated by acquisition date** so the same scene is never processed twice.

## Surface Reflectance Offset Math (`+1000` DN / `-0.1`)

Starting with Sentinel-2 **Processing Baseline `04.00`** (January 2022), ESA added a radiometric offset of `+1000` digital numbers (DN) so negative surface reflectance values over bright/noisy targets are not clipped to zero:

```text
reflectance = (DN * 0.0001) + (-0.1)    # equivalent to (DN - 1000) / 10000
```

Getting this offset wrong silently breaks spectral indices such as NDVI:

```text
NDVI = (NIR - Red) / (NIR + Red)
```

### Forest NDVI Example
Suppose a dense forest pixel has true surface reflectance `Red = 0.04` and `NIR = 0.32`.
With the `+1000` DN offset applied, the raw integer DNs stored in the COG are `Red_DN = 1400` and `NIR_DN = 4200`.

- **Correct** (subtract offset of `1000` DN / `-0.1` reflectance):
  ```text
  Red = 0.14 - 0.10 = 0.04
  NIR = 0.42 - 0.10 = 0.32
  NDVI = (0.32 - 0.04) / (0.32 + 0.04) = 0.28 / 0.36 ≈ 0.78
  ```
- **Wrong** (forgetting the `-0.1` offset):
  ```text
  Red = 0.14
  NIR = 0.42
  NDVI = (0.42 - 0.14) / (0.42 + 0.14) = 0.28 / 0.56 = 0.50
  ```
  (Even a smaller reflectance pair such as `Red = 0.05, NIR = 0.40` shifts from `0.78` down to `0.54` when the `-0.1` offset is ignored.)

### Warning: Legacy Fallback Double-Subtraction Trap (`Element84/earth-search#71`)
In the legacy `sentinel-2-l2a` (`s3://sentinel-cogs`) collection, some post-Processing Baseline `04.00` COGs are **already harmonized** (the `+1000` offset was removed before writing the COG), even though the STAC/asset metadata still declares `offset: -0.1`. Blindly applying `offset: -0.1` to those scenes **double-subtracts** `0.1`, corrupting dark-surface reflectance into negative values. Always prefer `sentinel-2-c1-l2a`, and validate pixel value ranges before trusting offset metadata on any `sentinel-2-l2a` fallback scene.

## Live Ingestion SNS Topic & Filtering Strategy

- **Topic ARN:** `arn:aws:sns:us-west-2:608149789419:cirrus-es-prod-publish`
- Because `grid:code` is **not** a documented top-level SNS `MessageAttribute`, filter subscriptions using `MessageAttributes` on:
  - `collection` (`sentinel-2-c1-l2a`)
  - `status`
  - `cloud_cover`
  - bbox **intersection / overlap** (never strict containment — a Sentinel-2 tile or scene bbox may only partially overlap the AOI or extend past it)
- Perform **exact `grid:code` matching inside the Lambda worker** before opening any S3 COG objects.

## Backfill Strategy (Planned, Milestone 3)
- Dynamically search for the earliest non-requester-pays scenes starting from **`2015-06-01`** (Sentinel-2A launch era).
- Sample seasonally or yearly to keep storage, compute, and manifest size minimal.

## Alternatives Considered

| Source | Pros | Cons / Why Not Primary |
| :--- | :--- | :--- |
| **Element 84 Earth Search (`us-west-2`)** | Free anonymous COGs, colocated in `us-west-2`, live SNS publish topic, STAC API. | No formal SLA. Acceptable for a learning project. |
| **Copernicus Data Space Ecosystem (CDSE)** | Official EU source with full archive. | Outside AWS `us-west-2` (cross-region egress/latency) and requires auth for many flows. |
| **Microsoft Planetary Computer** | Clean STAC catalog and wide dataset coverage. | Hosted on Azure; cross-cloud transfer from AWS `us-west-2` would add latency/cost. |
| **Google Earth Engine (GEE)** | Strong planetary-scale compute API. | Vendor lock-in, different runtime model, does not exercise AWS Lambda/COG/S3 skills. |
| **Sinergise `sentinel-s2-l2a` (AWS)** | Authoritative AWS S3 mirror. | **Requester-pays** bucket; incurs AWS request/transfer charges. |
