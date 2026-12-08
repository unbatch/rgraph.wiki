# Open Datasets & R2

`rgraph` hosts public `RGRAPH01` snapshots on Cloudflare R2 (`https://data.unbatch.dev/rgraph/`) and ships stdlib-only Python 3 ETL scripts in `scripts/datasets/` for building reproducible corporate and procurement graphs.

Do not commit raw upstream archives or `.rgraph` binaries into Git. Build artifacts in an untracked directory (for example `./r2_ready/`) and upload them to object storage.

## 1. Common Crawl 2026 Web Hostgraph (`cc-2026-domain`)

- **Scale**: 145,593,231 domain nodes, 1,664,605,536 directed edges, 3,329,211,072 CSR arcs.
- **Sizes**: `10.95 GiB` compressed (`.rgraph.gz`), `21.60 GiB` uncompressed (`.rgraph`), `16.72 GiB` hot CSR RAM, `51 KiB` compressed Roaring `LabelIndex`.
- **Hosted URL**: `https://data.unbatch.dev/rgraph/cc-2026-domain/latest/cc-2026-domain.rgraph.gz`
- **Manifest**: `https://data.unbatch.dev/rgraph/cc-2026-domain/latest/manifest.json`
- **SHA-256 (`.rgraph.gz`)**: `1c75f4556fcd6e46178326be32e6ecb64ae83c321b23230050b3293d626f6b51`

### Download and Verify

Linux / macOS:

```bash
./scripts/fetch-dataset.sh \
  --url "https://data.unbatch.dev/rgraph/cc-2026-domain/latest/cc-2026-domain.rgraph.gz" \
  --sha256 "1c75f4556fcd6e46178326be32e6ecb64ae83c321b23230050b3293d626f6b51" \
  --out ./data/cc-2026-domain.rgraph
```

Windows (PowerShell):

```powershell
.\scripts\fetch-dataset.ps1 `
  -Url "https://data.unbatch.dev/rgraph/cc-2026-domain/latest/cc-2026-domain.rgraph.gz" `
  -Sha256 "1c75f4556fcd6e46178326be32e6ecb64ae83c321b23230050b3293d626f6b51" `
  -Out .\data\cc-2026-domain.rgraph
```

Auto-sync directly inside `rgraphd`:

```bash
./target/release/rgraphd \
  --snapshot ./data/cc-2026-domain.rgraph \
  --manifest-url "https://data.unbatch.dev/rgraph/cc-2026-domain/latest/manifest.json" \
  --sync-interval-secs 3600 \
  --allow-anonymous
```

## 2. ICIJ Offshore Leaks (`icij-offshore-leaks`)

- **Upstream**: `https://offshoreleaks-data.icij.org/offshoreleaks/csv/full-oldb.LATEST.zip`
- **Scale**: ~2.02M nodes, ~2.90M collapsed edges (Panama, Paradise, Pandora, Offshore, and Bahamas Leaks).
- **Files**: `scripts/datasets/build_icij.py` and `scripts/datasets/icij_schema.toml`.
- **License**: **ODbL v1.0** (database) and **CC BY-SA 3.0** (contents). Public bundles must ship the generated `NOTICE.txt`.

Key transforms:
- Deduplicates ~1,139 dual-role IDs appearing in both `nodes-intermediaries.csv` and `nodes-officers.csv`, keeping `Intermediary` so `penalized = true` stays intact.
- Flips raw `intermediary_of` (`Intermediary -> Entity`) to `HAS_INTERMEDIARY` (`Entity -> Intermediary`) so `mass_limits = { REGISTERED_ADDRESS = 30, HAS_INTERMEDIARY = 50 }` caps mega-agents on destination endpoints.
- Maps 14 raw `rel_type` values to 13 edge types (7 directed, 6 undirected), collapsing parallel edges to lowest weight while preserving raw roles in `; `-joined `roles`.
- Places curated corporate flagship nodes at `#0` (`Entity:82007599`) through `#5` (`Entity:82005612`).

```bash
python3 scripts/datasets/build_icij.py \
  --rgraph ./target/release/rgraph \
  --out-dir ./r2_ready/icij-offshore-leaks
```

## 3. EU TED 2023 Contract Award Notices (`eu-ted-2023`)

- **Upstream**: `https://data.europa.eu/api/hub/store/data/ted-contract-award-notices-2023.zip` (downloaded via HTTP `GET`).
- **Files**: `scripts/datasets/build_eu_ted.py` and `scripts/datasets/eu_ted_schema.toml`.
- **License**: European Commission Reuse Notice (**Decision 2011/833/EU**).

Key transforms:
- 4 labels: `Buyer`, `Supplier`, `Sector` (CPV), `Region` (NUTS).
- `AWARDED_TO` (`Buyer -> Supplier`) assigns an explicit weight from aggregated EUR contract volume: `w = clamp(3.5 / (1 + 0.35 * log10(1 + total_eur)), 0.25, 3.5)` (`2.0` if `total_eur <= 0`).
- Multi-winner contracts emit undirected `CO_AWARDED` edges; buyers and suppliers link to `Sector` (`IN_SECTOR`) and `Region` (`IN_REGION`).

```bash
python3 scripts/datasets/build_eu_ted.py \
  --rgraph ./target/release/rgraph \
  --out-dir ./r2_ready/eu-ted-2023

# Smoke test (25k rows; --max-rows is supported by build_eu_ted.py only)
python3 scripts/datasets/build_eu_ted.py \
  --rgraph ./target/release/rgraph \
  --out-dir ./r2_ready/eu-ted-smoke \
  --max-rows 25000
```

## Uploading Bundles to Cloudflare R2 / S3

```bash
aws s3 sync ./r2_ready/icij-offshore-leaks/ \
  s3://<bucket>/rgraph/icij-offshore-leaks/latest/ \
  --endpoint-url "https://<account_id>.r2.cloudflarestorage.com" \
  --exclude "*.rgraph"
```
