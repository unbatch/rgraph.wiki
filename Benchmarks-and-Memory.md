# Benchmarks & Memory

## Memory Sizing Formulas

![Hot RAM Footprint vs. Graph Size (10M to 500M Nodes)](images/chart-memory-scaling.png)

### Snapshot Hot CSR Memory

For `N` nodes and `M` edges (`2M` stored CSR half-arcs, up to `2M <= 4.29B` where offsets fit in `u32`):

```text
Base hot CSR (implicit deg)      =  9 * N + 10 * M  bytes
Base hot CSR (explicit node.deg) = 13 * N + 10 * M  bytes
```

Optional sections added to hot RAM only when present:
- Explicit per-edge `arc_weights` (`f32`): `+ 8 * M` bytes
- `CsrArcTimestamps` (`i64`): `+ 16 * M` bytes
- `CsrArcAmounts` (`f64`): `+ 16 * M` bytes
- `NodeHotCodes` (`u32`): `+ 4 * N` bytes
- `NodeHotScores` (`f32`): `+ 4 * N` bytes
- Opt-in Tier 2 `ProfileAccelerator`: `+ 8 * arcs_in_profile + N / 8` bytes (pre-checkable via `ProfileAccelerator::estimate_bytes` and bounded by `accelerate_max_mb`)

Cold sections (keys, key index, display names, `NodeAttrs`, `EdgeAttrs`, `LabelIndex`) remain `MADV_RANDOM` demand-paged on disk.

### Service Arena Pool Memory (`rgraphd`)

![Peak Arena RAM vs. Concurrency](images/chart-arena-ram.png)

`Searcher::new(n)` allocates `0` dense bytes initially. Queries settling fewer than `sparse_max_cap / 2` (default `32,768`) distinct nodes stay inside the open-addressing sparse table (`<= 1 MiB`; `rehash_buf` is freed immediately after growth). Larger queries promote to a **2-level paged dense arena** (`PAGE_SHIFT = 8`, 256 nodes = `2.25 KiB`/page, capped by `dense_arena_max_mb`, or disabled via `dense_permits = 0` on 8 GiB hosts):

```text
Service Peak Arena RAM ≈ sparse_permits * 1 MiB + dense_permits * min(9 * N, dense_arena_max_bytes)
```

On the 250.6M-node Common Crawl hostgraph (`9 * N ≈ 2.10 GiB`), `16` sparse permits + `1` dense permit capped at `256 MiB` bound arena RAM to **`~272 MiB`** (and `dense_permits = 0` bounds it to `~16 MiB`).

---

## Common Crawl 2026 Hostgraph (250.6M Nodes / 4.39B CSR Arcs, Compressed `RGRAPH01`)

Measured on `cc-main-2026-sep-oct-nov` host-level graph (**250,557,393 nodes, 2,195,482,268 directed edges, 4,390,964,536 CSR arcs** — crossing `u32::MAX`) on `Intel Core i9-14900KF`, NVMe SSD, with `rgraph` / `rgraphd` executed inside **OS-enforced hard memory limits** (`8 GiB`, `16 GiB`, `64 GiB`):

| Workload / RAM Cap | Configuration | Result | Notes |
|---|---|---:|---|
| External build (`8 GiB` cap) | `--external --compress-csr --id-mode dense-u32 --memory-budget-mb 2048 --partitions 1024 --threads 16` | **`1.51 GiB` peak RSS** (`2.26 GiB` commit) | Built from 240 `.gz` shards (`24.49 GiB` `.rgraph`, **`15.14 GiB` hot CSR** vs `23.48 GiB` flat) |
| Full `--verify` (`8 GiB` cap) | Parallel CRC32C + structural verification across 29 sections | **`20.74 s`** | `50.2 MiB` peak commit |
| `rgraphd` @ **8 GiB** RAM | `hybrid` NVMe, `dense_permits=0`, `--trusted-open` | **`63.4 ms` boot**, **`4.22 ms` `pair` p50** | `51 MiB` private heap, `ppr` `1.02 ms`, `4 * N` `/components` `4.10 s` (`5,415,456` WCC) |
| `rgraphd` @ **16 GiB** RAM | `hybrid` NVMe, `dense=1` (`256 MiB`), `--trusted-open` | **`59.0 ms` boot**, **`1.17 ms` `pair` p50** | `52 MiB` private heap, `ppr` `0.50 ms`, `/components` `4.34 s` |
| `rgraphd` @ **64 GiB** RAM | `ram` resident (`16.09 GiB` WS), `dense=4` (`1024 MiB`), `evict_then_warm` | **`1.60 s` ready**, **`2.57 ms` `pair` p50** | `52 MiB` private heap, `ppr` `0.66 ms`, `/components` `4.13 s` |

### Flat vs. Compressed CSR (`cc-2026-domain`, 145.6M Nodes / 3.33B CSR Arcs)

Streaming compression (`rgraph compress`) locally shrank the `21.60 GiB` flat snapshot to `15.50 GiB` (`10.62 GiB` hot CSR) in `175.7 s` at **`234 MiB` peak RSS**, with **100% bit-identical paths and settled counts**:

| Metric (`--trusted-open`) | Flat CSR | Compressed CSR | Difference |
|---|---:|---:|---|
| Hot CSR RAM | `16.72 GiB` | **`10.62 GiB`** | **`-36.5%` — fits 100% resident in `16 GiB` RAM** |
| `open + warm` (`rgraph bench`) | `1,299 ms` | **`829–899 ms`** | **`-31%` faster warmup** |
| `pair` p50 (`strict`, `hops=5`) | `2.70 ms` | **`2.74 ms`** | `+1.5%` |
| `rgraphd` `@ 16 GiB` `ram` mode + reload (`evict_then_warm`) | Cannot fit in `ram` mode (`16.72 GiB`) | **`200 OK`** | Resident + `1×`-RAM hot reload inside `16 GiB` |
| `rgraphd` `@ 8 GiB` (`hybrid`, `dense=0`) | Requires `hybrid` NVMe (cannot fit `ram`) | **`58.2 ms` boot**, `1.60 ms` `pair` p50 | Runs in `hybrid` NVMe on `8 GiB` RAM (`34 MiB` heap) |

### Where Compressed CSR & Hybrid Mode Pay Off
- **Use compressed CSR + hybrid/evict-reload** when building `100M–250M+` node / `2B–4B+` arc graphs on `8–16 GiB` build hosts (`1.5 GiB` RSS instead of OOM), fitting `3B+` arcs resident in `16 GiB` RAM, or hot-reloading within `1×` RAM.
- **Stick with flat CSR** on smaller graphs (`< 50M` nodes) on `64–256 GiB` hosts where flat CSR already fits comfortably and you want zero varint decode overhead.

---

## Common Crawl 2026 Domain Hostgraph (145.6M Nodes / 3.33B CSR Arcs)

Measured on `cc-main-2026-sep-oct-nov` (**145,593,231 nodes, 1,664,605,536 directed edges, 3,329,211,072 CSR arcs**) on an `Intel Core i9-14900KF`, 256 GiB DDR5, NVMe SSD (`--release`, `lto = true`, `codegen-units = 1`):

| Workload | Parameters | Result | Notes |
|---|---|---:|---|
| Snapshot build | Stream `.gz` + CSR + index + CRC32C | **~5 min** | `21.60 GiB` `.rgraph` (`10.95 GiB` `.rgraph.gz`) |
| Hot CSR RAM | Adaptive `u32` offsets, implicit `deg` | **16.72 GiB** | Exact `9 * N + 10 * M` bytes |
| `open` (`mmap`) | Map `21.60 GiB` file + header checksum | **0.164 ms** | Instant startup |
| `warm` (prefault) | 4-thread parallel hot CSR prefault | **1.24 s** | `13.5 GiB/s` sustained |
| `pair` (`hub=5k`, `hops=5`, A*) | 100 random active pairs | **8.42 ms** p50 | Admissible reverse A* pruning |
| `pair` (`hub=50k`, `hops=5`, A*) | 100 random active pairs | **79.39 ms** p50 | 3.03× faster p50 vs `240.7 ms` no-A*; 2.54× fewer settled |
| `ppr` (Local Push) | 20 seeds, `alpha=0.15`, `eps=1e-4` | **0.083 ms** p50 | Sub-millisecond on 3.33B arcs |
| `cross` (`100 × 100`) | 10,000 directed pairs, `hops=4`, 16 threads | **0.96 s** | `10,389 pairs/sec` |
| `components` (Afforest WCC) | Full 145.6M nodes / 3.33B arcs | **1.39 s** | `2.40B arcs/sec` (`2,856,670` components, giant `142.67M`) |

---

## Scaling Benchmarks (10k to 5M Nodes)

![Query Latency vs. Graph Size (10k to 5M Nodes)](images/chart-bench-scaling.png)

Measured on the same `Intel Core i9-14900KF` host (`rgraph generate --nodes N --avg-degree 10 --seed 42`, `rgraph bench --queries 100 --max-hops 5 --cost-cap 18 -k 3 --seed 7`, `rgraph components --top 3 --json`):

| Nodes | Edges (CSR Arcs) | `open + warm` | `pair` p50 | `pair` p95 | `yen` (k=3) p50 | `components` (WCC) |
|---:|---:|---:|---:|---:|---:|---:|
| 10,000 | 50k (100k) | 0.6 ms | 0.41 ms | 0.79 ms | 0.51 ms | 4.91 ms |
| 25,000 | 125k (250k) | 0.9 ms | 0.64 ms | 1.29 ms | 0.70 ms | 6.85 ms |
| 50,000 | 250k (500k) | 2.1 ms | 0.63 ms | 1.26 ms | 0.63 ms | 8.09 ms |
| 100,000 | 500k (1M) | 2.4 ms | 0.90 ms | 1.70 ms | 0.84 ms | 10.84 ms |
| 250,000 | 1.25M (2.5M) | 5.4 ms | 0.87 ms | 1.60 ms | 0.91 ms | 15.75 ms |
| 500,000 | 2.5M (5M) | 9.5 ms | 0.83 ms | 2.03 ms | 0.80 ms | 22.63 ms |
| 1,000,000 | 5M (10M) | 19.4 ms | 1.09 ms | 2.12 ms | 1.00 ms | 42.58 ms |
| 2,000,000 | 10M (20M) | 38.8 ms | 1.09 ms | 2.43 ms | 1.01 ms | 73.56 ms |
| 5,000,000 | 25M (50M) | 99.1 ms | 1.16 ms | 2.68 ms | 1.18 ms | 173.37 ms |

## Kernel Microbenchmarks

| Primitive | Measured | Comparison / Mechanism |
|---|---|---|
| Hardware SSE4.2 CRC32C checksum | **11.93 to 12.00 GiB/s** | 9.1× faster than `FNV-1a-64` (`1.31 to 1.32 GiB/s`) |
| Sorted-CSR `expand::neighbourhood` (500k hub) | **2.9 µs** p50 | `O(log deg)` Chiba-Nishizeki binary search |
| Empty `DeltaOverlay` fast path | **0 ns** | Single `Option::is_some()` branch |

## Reproducible Local Benchmarks

```bash
# Built-in 50k-node / 250k-edge microbenchmark suite (no extra crates)
cargo bench --locked -p rgraph-core --bench engine_bench

# Benchmark any synthetic or production snapshot via CLI
rgraph generate --nodes 50000 --avg-degree 10 --out bench.rgraph
rgraph bench bench.rgraph --queries 200 -k 5
```

See [docs/benchmarks.md](https://github.com/unbatch/rgraph/blob/main/docs/benchmarks.md) for the full 50k-node `engine_bench` table (mean, p50, p95, p99).
