# Ingestion & CLI Reference

The `rgraph` CLI (`crates/rgraph-cli`) provides 18 subcommands for building, refreshing, inspecting, querying, analyzing, and benchmarking `RGRAPH01` snapshots.

## Subcommand Overview

| Group | Subcommands |
|---|---|
| Build & maintenance | `generate`, `import`, `refresh`, `inspect` |
| Entity lookup | `find`, `node` |
| Pathfinding & enumeration | `path`, `yens`, `shortest`, `pattern`, `expand`, `cross` |
| AML & analytics | `reach`, `meet`, `cycles`, `ppr`, `components` |
| Benchmarking | `bench` |

Run `rgraph help <subcommand>` or `rgraph <subcommand> --help` for full option lists.

## Input File Conventions

### Nodes File (`nodes.csv`, `nodes.tsv`, `nodes.jsonl`, or `nodes.parquet`)
Optional when importing edge-list-only graphs.
- `key` (required): unique entity identifier (combine with `label` via `Label:key` references).
- `label` (optional): node type name (up to 255 named labels; missing values map to `Unknown`).
- `name` (optional): human-readable display name indexed by `rgraph find`.
- Extra columns: inferred automatically as `bool`, `i64`, `f64`, or string-dictionary `String`. Pass `--string-cols col1,col2` to prevent numeric coercion on IDs with leading zeros, account numbers, phone numbers, or date strings.

### Edges File (`edges.csv`, `edges.tsv`, `edges.jsonl`, or `edges.parquet`)
- `src` (`from` / `source`) and `dst` (`to` / `target`): endpoint node keys. Pass `--skip-dangling` to ignore edges referencing missing nodes when `--nodes` is supplied.
- `type` (`edge_type`, optional): edge type name (defaults to `"LINK"`, max 64 types).
- `weight` (optional): explicit strictly positive finite `f32` weight (`> 0.0`). Empty or `NaN` falls back to the schema's edge-type weight.
- Extra columns: stored in orientation-aware `EdgeAttrs`.

### Hot Column Auto-Detection

Standard column names (case-insensitive) are automatically written to aligned hot CSR sections during CSV, TSV, JSONL, Parquet, and `--external` imports:

| Column Names | Section | Type | Missing Sentinel |
|---|---|---|---|
| `timestamp`, `ts` | `CsrArcTimestamps` (`29`) | `i64` (Unix seconds) | `i64::MIN` |
| `amount` | `CsrArcAmounts` (`30`) | `f64` | `f64::NAN` |
| `category_code`, `jurisdiction_code` | `NodeHotCodes` (`31`) | `u32` | `0` |
| `risk_score`, `score` | `NodeHotScores` (`32`) | `f32` | `f32::NAN` |

## Authoring `schema.toml`

Schemas declare labels, edge weights, directionality, hub caps, and named query profiles:

```toml
[model]
degree_penalty_alpha = 0.5
tie_break_eps = 1e-6

[[labels]]
name = "Person"
penalized = false

[[labels]]
name = "Organization"
penalized = true

[[edge_types]]
name = "TRANSFERS_TO"
weight = 2.0
reverse_weight = 3.5
directed = true

[[profiles]]
name = "cashflow"
allowed_types = ["TRANSFERS_TO", "HAS_ACCOUNT"]
direction = "outgoing"
hub_threshold = 10_000
max_hops = 6
default_cost_cap = 20.0
exempt_endpoints = true
```

Note on `mass_limits`: `rgraph` checks per-edge-type `mass_limits` against the destination (far) endpoint of each stored edge. When modeling hub-like entities such as virtual addresses or registered agents, orient the edge toward the hub (for example `Entity -[REGISTERED_AT]-> Address`).

## In-Memory vs. Disk-Spilling External Builds (`--external`)

For graphs whose intermediate edge arrays fit in RAM:

```bash
rgraph import \
  --nodes examples/nodes.csv \
  --edges examples/edges.csv \
  --schema examples/schema.toml \
  --string-cols country,currency \
  --skip-dangling --dedup-nodes \
  --out mygraph.rgraph
```

For 500M+ node / 5B+ edge graphs on 32 to 64 GiB build machines, add `--external`. The builder partitions forward and reverse half-arcs into sorted disk runs under `--memory-budget-mb`, builds string dictionaries with bounded k-way external merge, and streams finalized sections directly to the output snapshot:

```bash
rgraph import \
  --nodes nodes.csv \
  --edges edges.csv \
  --schema schema.toml \
  --external \
  --spill-dir /mnt/nvme/rgraph-spill \
  --memory-budget-mb 8192 \
  --partitions 64 \
  --out huge-graph.rgraph
```

Streaming Apache Parquet import works in both in-memory and `--external` modes when built with `--features parquet`:

```bash
cargo build --release -p rgraph-cli --features parquet
rgraph import --format parquet --nodes nodes.parquet --edges edges.parquet --schema schema.toml --out graph.rgraph
```

## Incremental Edge Refresh (`rgraph refresh`)

```bash
rgraph refresh mygraph.rgraph --edges new_transfers.csv --types TRANSFERS_TO --out mygraph-v2.rgraph
```

`rgraph refresh` reuses node IDs, keys, display names, hot node columns, and `NodeAttrs` via `O(1)` mapped region clones while rebuilding only the specified edge types. Untouched edge types retain their built-in hot edge columns; replacement edges receive missing sentinels (`i64::MIN`, `f64::NAN`) in built-in hot edge columns (all columns are preserved in cold `EdgeAttrs`). On Windows, always write to a new filename rather than overwriting an open memory-mapped snapshot in place.

## Querying, Predicates, and Exports

All path and analytics subcommands support `--format text|json|dot|mermaid`, `--attrs`, `--profile`, `--direction`, `--edge-types`, `--allowed-labels`, `--exclude-labels`, `--hub-threshold`, built-in hot bounds (`--min-ts`, `--max-ts`, `--min-amount`, `--max-amount`, `--allowed-node-codes`, `--min-node-score`, `--max-node-score`), and named hot-column predicates:

```bash
# Built-in temporal + amount + hop-template path query
rgraph path mygraph.rgraph Person:p_alice Account:acc_2002 \
  --min-ts 1700000000 --min-amount 1000 \
  --monotonic --max-gap 86400 \
  --hop-template "HAS_ACCOUNT:Account,TRANSFERS_TO:Account" \
  --attrs

# Named RGRAPH01 hot-column predicate syntax
rgraph path custom.rgraph Person:p_alice Account:acc_2002 \
  --named-pred arc:fee:f64:..5.0 \
  --named-pred node:tier:u32:in=1,2 \
  --named-pred-json '{"name":"epoch","scope":"arc","type":"i64","min":1700000000}'

# Yen's k-shortest and Mermaid export
rgraph yens demo.rgraph "#5" "#120" -k 5 --format mermaid

# Batch cross-product (inline refs, @file, file path, or `-` stdin)
rgraph cross demo.rgraph --left "#1,#2,#3" --right "#50,#60" --max-hops 6 --threads 4
```
