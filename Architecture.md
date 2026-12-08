# Architecture

## Dual-Arc Sorted CSR Graph

Every edge `(u, v)` of type `t` (`0..64`) is written twice into one Compressed Sparse Row structure:

1. **Forward arc** in `u`'s slice: `adj[a] = v`, `etype[a] = t | 0x80` (`FORWARD` bit set).
2. **Reverse arc** in `v`'s slice: `adj[b] = u`, `etype[b] = t` (`FORWARD` bit clear).

When `COMPAT_FLAG_SORTED_CSR` (`1 << 16`) is set, each node's slice `(etype, adj, optional weights, optional hot edge columns)` is sorted by `(etype, adj)`. Sorting allows `O(log deg)` edge-type range slicing (`Graph::arcs_of_code`), exact arc lookup (`Graph::find_arc_exact`), and binary-search induced-edge probing in `expand::neighbourhood`.

This layout supports five traversal directions on a single CSR without storing a separate transposed copy:

- `Direction::Undirected`: follows both forward and reverse arcs.
- `Direction::Outgoing`: follows arcs with `FORWARD` bit set.
- `Direction::Incoming`: follows arcs with `FORWARD` bit clear.
- `Direction::Schema`: follows forward arcs for directed edge types and both directions for undirected edge types. `Direction::SchemaReverse` is the exact transpose used by reverse A* and bidirectional BFS.

## Weight and Degree-Penalty Model

For an arc `a` from `u` to `v` of edge type `t` and direction `is_fwd`:

```text
weight(u -> v) = base + hop_penalty(u, v, t) + (t + 1) * tie_break_eps
```

- **`base > 0.0`**: explicit per-arc `arc_weights[a]` if present and finite, otherwise `schema.base_weight(t, is_fwd)` (supports asymmetric `reverse_weight`).
- **Node penalties**: precomputed as `alpha * ln(1 + degree(x))` for labels with `penalized = true`, and `0.0` otherwise.
- **Per-edge-type `EndpointPenalty`**:
  - `LabelDefault` (default): `max(node_penalty[u], node_penalty[v])`.
  - `Target`: `max(node_penalty[u], node_penalty[v], degree_penalty(v))`.
  - `Both`: `max(degree_penalty(u), degree_penalty(v))`.
- **`penalty_lut`**: whenever `degree_penalty_alpha > 0.0`, `Graph` precomputes a 4,096-entry (`16 KiB`) L1-resident table for `deg < 4096` and falls back to `alpha * ln(1 + deg)` above.
- **`tie_break_eps`**: default `1e-6`, providing deterministic edge-type tie breaking.

All arc weights are strictly positive, guaranteeing simple (loopless) optimal walks and strictly increasing path costs.

![Logarithmic Degree Penalty Model](images/chart-degree-penalty.png)

## Search, Enumeration, and Analytics Kernels

### Hop-Constrained Shortest Path (`search.rs`)
- Runs `1..=max_hops` synchronous Bellman-Ford rounds reading only round `r - 1`'s frontier so hop bounds are exact.
- **Lazy 2-level paged dense arenas**: `Searcher::new(n)` allocates `0` dense bytes. Queries settling fewer than `sparse_max_cap / 2` (default `32,768`) distinct nodes stay inside a `<= 1 MiB` open-addressing hash table (`rehash_buf` is freed immediately after growth). Setting `set_allow_dense_spill(false)` stops cleanly with `SearchStats::spilled_blocked = true`; dense-enabled arenas use a **2-level paged dense table** (`PAGE_SHIFT = 8`, 256 nodes = `2.25 KiB`/page, lazy `page_dir`, `O(dirty_pages)` reset) bounded by `set_max_dense_bytes(...)` and reclaimed on `release()`.
- **Superseded-label history**: overwrites in later rounds log the replaced `(node, round, dist)` entry so backward path reconstruction never hits stale-parent bugs.
- **Reverse A* `Potential`**: bounded reverse Dijkstra from target(s) using compact 8-byte `PotSlot` entries (`NodeId` + `f32::next_down` lower bound), admissible on directed, undirected, and asymmetric graphs.
- **Last-round pull-back**: pulls directly from target incoming arcs whenever scanning targets is cheaper than scanning the `(max_hops - 1)` frontier.

### Yen's *k*-Shortest Simple Paths (`yen.rs`)
Uses Lawler's spur-node restriction (`dev_index`), dynamic cost-cap tightening from pool candidates, and shared reverse A* potential reuse. Degree-based endpoint swapping triggers only when `view.is_reversible() && path_filter.is_symmetric()`.

### Enumeration and Expansion (`enumerate.rs`, `expand.rs`)
- **`shortest_only = true`**: balanced bidirectional BFS finds the minimum valid hop count `l`, constructs a layered acyclic DAG, computes suffix costs bottom-up, and extracts simple paths in non-decreasing cost order.
- **`shortest_only = false` (`pattern`)**: reverse BFS distance table up to `floor(max_hops / 2)`, pre-indexed incoming target arcs (`target_adj`), and guided simple-path DFS bounded by relaxation budget and path limit.
- **`expand::neighbourhood`**: hop-by-hop BFS with `node_limit`, `hubs_held`, and Chiba-Nishizeki `(deg(u), u)` orientation; probes `(etype_code, v)` pairs via `O(log deg)` binary search on high-degree hubs (`deg(u) > 4 * nodes.len()`) when CSR rows are sorted.

### AML Analytics and WCC (`analytics.rs`, `components.rs`)
- **`reach`**: bounded single-source shortest-path reachability tree (`ReachQuery`).
- **`meet`**: multi-seed common bridge discovery (`MeetQuery`) returning aggregate rankings with per-seed `(seed, cost, hops)` legs.
- **`cycles`**: bounded simple cycles returning to `seed` (`CyclesQuery`), rejecting 2-hop mirror backtracks while preserving minimum-cost parallel-edge cycles.
- **`ppr`**: Local Push Personalized PageRank (`PprQuery`) with filtered outgoing degree caching (`deg_cache`).
- **`components`**: lock-free parallel Afforest union-find (`components.rs`) with sampled neighbor hooking, largest-component skipping, remaining-edge linking, and path compression. `compute_summary` uses an in-place MSB-tagged reverse sweep for `N < 2^31`, halving RAM to **`4 * N`** bytes (`8 * N` -> `4 * N`).

### Chronological Paths and Hop Templates (`temporal.rs`)
- **`TemporalBounds`**: enforces monotonic edge timestamps `t(e_i) <= t(e_{i+1})`, absolute `[min_ts, max_ts]` windows, and inter-hop `[min_gap, max_gap]` gaps. When `hop_template` is absent, `max_gap` is unbounded, and `min_gap >= 0`, runs exact Pareto-minimal `(cost, last_ts)` Bellman-Ford and chronological Yen's *k*-shortest. When `max_gap`, negative gaps, or a `HopTemplate` are set, runs forward/backward stage-DAG lower-bound DP + best-first A* extraction.
- **`HopTemplate`**: restricts each hop `r` to stage-specific `(allowed_types, target_labels)` bitmasks (`HopStage`), parsed from specs like `"HAS_ACCOUNT:Account,TRANSFERS_TO:Account"` or JSON stage arrays.

## Live CDC `DeltaOverlay` (`delta.rs`)

`DeltaOverlay` composites bounded in-memory edge additions, canonical `(from, to, edge_type)` base-CSR tombstones, and per-node `AttrValue` patches over an immutable snapshot via `View::with_delta(&delta)`. Memory is capped by `DeltaLimits` (`max_added_edges`, `max_deleted_edges`, `max_patched_nodes`, `max_node_attr_bytes` defaulting to `64 MiB`). When no topology mutations exist, kernel checks compile to a single `Option::is_some()` branch.

## Tier 2 `ProfileAccelerator` (`accel.rs`)

Opt-in per-profile acceleration (`--accelerate-profiles`, `accelerate_profiles = [...]`) pre-materializes an `8 B/arc` (`target: u32`, `weight: f32`) weight-sorted sequential CSR projection and an L3-resident `hub_bits` bitset (`N / 8` bytes). `estimate_bytes` calculates exact resident RAM in a zero-allocation pass, and `try_build_with_budget` skips allocation cleanly if a profile exceeds `accelerate_max_mb`.

Accelerated `pair` and parallel `cross` queries execute over the projected rows using reusable `AccelScratch`, then reconstruct exact `Path` instances (`nodes`, `hops`, `f64` `cost`) against the base `Graph`. Any dynamic override (`DeltaOverlay`, `EdgePredicate`, `TemporalBounds`, `HopTemplate`, or non-profile masks) routes automatically to Tier 0.

## Unified `QueryEngine` Facade and `CancelToken`

All CLI commands, HTTP endpoints, MCP tools, and language bindings execute through `rgraph_core::engine::QueryEngine`, which handles profile resolution, `View` construction, predicate/temporal/template/delta composition, Tier 2 eligibility, cooperative `CancelToken` polling, and delta-aware hydration.

See [RGRAPH01 Binary Format](RGRAPH01-Binary-Format) for the on-disk layout and [HTTP Service & MCP](HTTP-Service-and-MCP) for `rgraphd`'s split arena pools.
