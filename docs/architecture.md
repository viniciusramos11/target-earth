# Architecture (App Side)

> **Status:** Pre-Milestone 0 scaffold. No Python worker, Dockerfile, backfill script, or frontend code exists yet. Infrastructure is defined in the sibling repository [`viniciusramos11/target-earth-infra`](https://github.com/viniciusramos11/target-earth-infra).

## System Overview

Target Earth detects and publishes satellite imagery change views for two fixed Areas of Interest (AOIs) using public Sentinel-2 Level-2A data on AWS (`us-west-2`), staying within a **$0 to under $1/month** operating budget.

```text
Element 84 Public SNS (cirrus-es-prod-publish)
        |  (SNS filter policy: collection, status, cloud_cover, bbox overlap)
        v
SQS Queue (planned, target-earth-infra)
        |
        v
Containerized Lambda on linux/arm64 (this repo, deployed by @sha256 digest)
        |  1. Verify exact grid:code before opening S3 objects
        |  2. Windowed COG reads via /vsis3/ (rasterio + numpy + Pillow)
        |  3. Compute imagery & stats, write WebP + manifests/{aoi}.json
        v
Private S3 Bucket  <-- CloudFront Origin Access Control (PriceClass_100)
        |
        v
Static Frontend (same-origin, zero CORS, zero API Gateway)
```

## Key Design Decisions

### Why Windowed COG Reads + `rasterio` / `numpy` / `Pillow` (No `rio-tiler`)
- Sentinel-2 Cloud-Optimized GeoTIFFs (COGs) support HTTP/S3 range requests. Reading only the AOI window via GDAL's `/vsis3/` avoids downloading full ~100 km × 100 km tiles into Lambda memory or `/tmp`.
- Using `rasterio`, `numpy`, and `Pillow` directly keeps the container image smaller, reduces dependency surface area, and makes reflectance math explicit for learning.
- `rio-tiler` is optimized for dynamic on-the-fly slippy-map tile servers. Because Target Earth pre-generates imagery for two fixed AOIs, a dynamic tile stack adds unnecessary complexity and cold-start weight.

### Why Static S3 JSON Manifests Instead of API Gateway
- The frontend reads precomputed `manifests/{aoi}.json` files and rendered images from a private S3 bucket fronted by CloudFront with Origin Access Control (OAC).
- Same-origin delivery eliminates CORS configuration, removes API Gateway per-request costs, and keeps read latency low at near-zero cost.

### Containerized Lambda on `linux/arm64`
- Packaging as a Lambda container image (`package_type = "Image"`) simplifies native geospatial library management (`GDAL`/`PROJ`/`GEOS` via `rasterio`).
- Targeting `linux/arm64` (Graviton) aligns with lower Lambda compute pricing and native builds on GitHub's `ubuntu-24.04-arm` runners (no slow QEMU emulation).
- Images are deployed strictly by immutable `@sha256:<digest>` rather than mutable tags like `:latest`.

## Two-Repository Digest Handoff (`target-earth` → `target-earth-infra`)

To keep Git as the single source of truth and avoid silent drift or rollback during Terraform runs:

1. **Planned (Milestone 2+):** On push to `main` in `target-earth`, CI builds the `linux/arm64` container image on `ubuntu-24.04-arm`, authenticates to AWS via GitHub OIDC (`target-earth-app-deploy` role), pushes to ECR, and captures the immutable `sha256:<digest>`.
2. `target-earth` opens a commit or pull request updating `environments/prod/image.auto.tfvars.json` in `target-earth-infra`:
   ```json
   {
     "image_digest": "sha256:<64-hex-chars>"
   }
   ```
3. When merged to `main` in `target-earth-infra`, `tf-apply.yml` updates the Lambda function to reference that exact digest.

## Local Tooling & Cross-OS Notes
- Primary dev OS is macOS (Apple Silicon), with possible Windows/WSL2 usage later.
- Python tooling targets **Python 3.12** managed with **`uv`** (cross-platform lockfile planned in Milestone 1).
- `.gitattributes` enforces LF line endings across all text files.
