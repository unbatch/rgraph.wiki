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

`Searcher::new(n)` allocates `0` dense bytes initially. Queries settling strictly fewer than `32,768` distinct nodes stay inside the open-addressing sparse table (`<= 2 MiB` across `sparse` + `rehash_buf`). Only queries spilling at 32,768 settled nodes promote to a `9 * N`-byte dense arena:

```text
Service Peak Arena RAM ≈ sparse_permits * 2 MiB + dense_permits * (9 * N bytes)
```

On the 145.6M-node Common Crawl hostgraph (`9 * N ≈ 1.22 GiB`), 32 sparse permits + 4 dense permits use **~4.9 GiB** of arena RAM instead of ~39.0 GiB for 32 uniform dense arenas.

---

## Common Crawl 2026 Web Hostgraph (145.6M Nodes / 3.33B CSR Arcs)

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
