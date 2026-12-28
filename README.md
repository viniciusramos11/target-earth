# target-earth

Application repository for **Target Earth**, a serverless Sentinel-2 satellite imagery change-detection learning project running on AWS `us-west-2` with a $0 to under $1/month cost target.

> **Status:** Scaffold only (pre-Milestone 0). No Python worker, Dockerfile, backfill script, or frontend code has been written yet, and AWS infrastructure has not yet been provisioned.

Infrastructure, Terraform modules, remote state, and OIDC IAM roles live in the sibling repository: [`viniciusramos11/target-earth-infra`](https://github.com/viniciusramos11/target-earth-infra).

## Planned Application Capabilities
- Consume new Sentinel-2 Level-2A scene notifications from Element 84's public SNS topic (`cirrus-es-prod-publish`).
- Filter scenes by exact `grid:code` inside a containerized `linux/arm64` AWS Lambda worker.
- Read windowed Cloud-Optimized GeoTIFFs (COGs) via `/vsis3/` using `rasterio`, `numpy`, and `Pillow` (no `rio-tiler`).
- Render WebP imagery and static `manifests/{aoi}.json` files served from private S3 behind CloudFront OAC.
- Backfill historical imagery dynamically starting from `2015-06-01` for two fixed AOIs (`rondonia` and `lake_mead`).

## Repository Layout

```text
.
├── .github/workflows/ci-app.yml   # ARM64 CI workflow (arch + AOI JSON checks)
├── .gitattributes                 # LF line-ending rules
├── .gitignore
├── backfill/.gitkeep              # Planned: historical backfill script (M3)
├── docs/
│   ├── architecture.md            # App architecture & digest handoff flow
│   ├── data-sources.md            # Sentinel-2, reflectance math, SNS filtering
│   └── aois-and-milestones.md     # Locked v1 AOIs and Milestone 0–5 roadmap
├── frontend/.gitkeep              # Planned: static web viewer (M5)
├── src/config/aois.json           # Locked v1 target AOIs (unverified until M1)
├── tests/.gitkeep                 # Planned: unit tests (M1+)
└── README.md
```

## Tech Stack
- **Compute target:** Containerized AWS Lambda (`linux/arm64`, Graviton) deployed by immutable `@sha256:<digest>`
- **Geospatial stack (planned):** Python 3.12, `uv`, `rasterio`, `numpy`, `Pillow`
- **Data source:** Element 84 Earth Search STAC API (`sentinel-2-c1-l2a` primary, `sentinel-2-l2a` legacy gap fallback)
- **CI runner:** GitHub native ARM64 (`ubuntu-24.04-arm`)

## Local Prerequisites
- Python **3.12** and [`uv`](https://docs.astral.sh/uv/) (planned for Milestone 1+)
- `jq` (to validate `src/config/aois.json`)
- **OS note:** Primary development is on macOS (Apple Silicon). Windows/WSL2 is supported later via enforced LF line endings in `.gitattributes`.

## Current CI Checks
`ci-app.yml` runs on `pull_request` and `push` to `main` on `ubuntu-24.04-arm`:
1. Verifies the runner architecture is `aarch64`.
2. Validates `src/config/aois.json` contains 2 AOIs with `jq -e '.aois | length == 2' src/config/aois.json`.

> **Supply-chain note:** `actions/checkout@v7` is not yet pinned to a full commit SHA (flagged with a `TODO` for pinning before production). `astral-sh/setup-uv` is already pinned by SHA.

## Documentation
- [docs/architecture.md](docs/architecture.md) — App-side architecture, why windowed COG reads, static JSON manifests, and digest handoff.
- [docs/data-sources.md](docs/data-sources.md) — STAC collections, `+1000` DN / `-0.1` offset math, `#71` trap, SNS filtering, and alternatives.
- [docs/aois-and-milestones.md](docs/aois-and-milestones.md) — The 2 locked v1 AOIs and Milestone 0–5 roadmap.

## Milestones
- [ ] M0 — Scaffold & AWS bootstrap (scaffold created; bootstrap not applied)
- [ ] M1 — Data exploration, AOI verification, `uv` setup
- [ ] M2 — Containerized Lambda worker, ECR & digest handoff
- [ ] M3 — Historical backfill (`2015-06-01` onward)
- [ ] M4 — Live SNS pipeline, private S3 & CloudFront OAC
- [ ] M5 — Static frontend & SHA-pinning hardening
