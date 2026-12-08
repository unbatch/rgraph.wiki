<p align="center"><img src="images/banner.png" alt="rgraph"></p>

`rgraph` is a memory-mapped CSR graph engine written in Rust (`rgraph-core` depends only on optional `memmap2`, and zero external crates on `wasm32`). It targets exact hop-constrained weighted shortest paths, Yen's *k*-shortest simple paths, chronological and hop-typed AML queries, local graph analytics, and multi-dataset GraphRAG serving on graphs with 100M+ nodes on a single host.

![Query Latency vs. Graph Size (10k to 5M Nodes)](images/chart-bench-scaling.png)

## Where to Start

| Goal | Recommended Pages |
|---|---|
| Decide whether `rgraph` fits your workload vs. other graph DBs | [Why rgraph & Non-Goals](Why-rgraph) |
| Run a local demo with Web Graph Explorer in 2 minutes | [Getting Started](Getting-Started) |
| Import CSV, TSV, JSONL, or Parquet and author `schema.toml` | [Ingestion & CLI Reference](Ingestion-and-CLI-Reference) |
| Understand the CSR layout, `EndpointPenalty`, and kernels | [Architecture](Architecture), [RGRAPH01 Binary Format](RGRAPH01-Binary-Format) |
| Deploy `rgraphd`, multi-dataset ACLs, R2 sync, or MCP | [HTTP Service & MCP](HTTP-Service-and-MCP) |
| Embed `rgraph` from Rust, C, Go, Python, or WebAssembly | [Language Bindings](Language-Bindings) |
| Size RAM, arena pools, and review Common Crawl 2026 numbers | [Benchmarks & Memory](Benchmarks-and-Memory) |
| Download hosted R2 snapshots or build ICIJ / EU TED graphs | [Open Datasets & R2](Open-Datasets-and-R2) |
| Review threat model, untrusted snapshot checks, and fuzzing | [Security & Fuzzing](Security-and-Fuzzing) |

## Design Trade-offs

`rgraph` separates offline graph construction from online read-heavy traversal:

- **What it optimizes for**: sub-millisecond `mmap` open, `9 * N + 10 * M`-byte hot CSR RAM footprint, exact hop-bounded weighted paths with reverse A* pruning, hub caps, temporal monotonicity, and predictable single-host latency under concurrent queries.
- **How live updates work**: pair immutable `RGRAPH01` snapshots with `rgraph refresh` (replacing selected edge types), atomic `POST /admin/reload` or `/admin/sync` swaps, and the bounded in-memory CDC `DeltaOverlay` for real-time edge additions, tombstones, and node attribute patches.
- **What stays out of scope**: multi-writer OLTP ACID transactions, Cypher/Gremlin/SPARQL query planners, and distributed multi-host graph sharding. See [Why rgraph & Non-Goals](Why-rgraph) for a detailed comparison against Neo4j, Memgraph, Kuzu, `petgraph`, and SQL recursive CTEs.
