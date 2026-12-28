# Target AOIs & Milestone Roadmap

> **Current Status:** Pre-Milestone 0 scaffold. No AWS account has been bootstrapped yet, and no application code has been written.

## Locked v1 Target AOIs

Target Earth v1 tracks **two** sites, strictly **one MGRS tile per AOI** (no multi-tile mosaicking). Canonical machine-readable config lives in [`src/config/aois.json`](../src/config/aois.json).

| ID | Site | Theme | MGRS Tile | `grid:code` | EPSG | Reference Geometry | Preferred Months | Verified in M1 |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `rondonia` | Rondônia, Brazil | `deforestation` | `20LMR` | `MGRS-20LMR` | `32720` | bbox `[-63.80, -9.05, -63.15, -8.50]` | `[6, 7, 8, 9]` (dry season) | `false` |
| `lake_mead` | Lake Mead, NV/AZ, USA | `aridification` | `11SQA` | `MGRS-11SQA` | `null` (verify in M1) | center `[-114.39, 36.25]`, bbox `null` | `[1..12]` | `false` |

> Exact bounding boxes (and `lake_mead` EPSG) are pending **Milestone 1** STAC verification against `sentinel-2-c1-l2a` tile footprints.

## Milestone Roadmap

- [ ] **Milestone 0 — Scaffold & Bootstrap** *(in progress: scaffold created; AWS bootstrap not yet applied)*
  - Create both repos (`target-earth` and `target-earth-infra`), CI skeletons, docs, and `bootstrap/` Terraform.
  - [x] Generate `.terraform.lock.hcl` for all 5 platforms in `target-earth-infra`.
  - Run local first apply for `bootstrap/` (S3 state bucket, GitHub OIDC provider, IAM roles, AWS Budget SNS alert).
  - Configure GitHub Actions repository variables and confirm SNS email subscription.
- [ ] **Milestone 1 — Data Exploration & AOI Verification**
  - Query Element 84 STAC API to verify `20LMR` and `11SQA` coverage, `epsg`, and exact bounding boxes.
  - Set `verified_in_m1: true` in `src/config/aois.json`.
  - Initialize Python 3.12 + `uv` project and lockfile.
- [ ] **Milestone 2 — Containerized Worker & ECR Handoff**
  - Build `linux/arm64` Lambda container (`rasterio`, `numpy`, `Pillow`).
  - Add ECR module in `target-earth-infra` and scoped push permissions on `target-earth-app-deploy`.
  - Implement digest handoff to `environments/prod/image.auto.tfvars.json`.
- [ ] **Milestone 3 — Historical Backfill**
  - Implement backfill script searching dynamically from `2015-06-01`.
  - Prefer `sentinel-2-c1-l2a`; fill early gaps from `sentinel-2-l2a` (date-deduplicated, guarded against `Element84/earth-search#71`).
- [ ] **Milestone 4 — Live SNS Pipeline & Private Storage/CDN**
  - Provision SQS queue + SNS subscription to `cirrus-es-prod-publish` with bbox overlap filter.
  - Provision private S3 output bucket + CloudFront OAC (`PriceClass_100`).
  - Output WebP imagery and static `manifests/{aoi}.json`.
- [ ] **Milestone 5 — Static Frontend & Polish**
  - Build minimal static viewer consuming `manifests/{aoi}.json` (same-origin).
  - Pin all remaining GitHub Actions to full commit SHAs before production.
