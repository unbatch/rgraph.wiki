# HTTP Service & MCP

`crates/rgraph-service` builds two binaries:
- **`rgraphd`**: multi-dataset HTTP/1.1 service, split sparse/dense arena pools, persistent async cross jobs, CDC `DeltaOverlay`, R2/S3 `manifest.json` sync puller, embedded Web Graph Explorer (`GET /`), and Streamable HTTP MCP (`POST /mcp`).
- **`rgraph-mcp`**: standalone stdio JSON-RPC 2.0 MCP server (`2025-03-26`, backward-compatible with `2024-11-05`).

## Startup and Configuration

### Zero-Config CLI

```bash
# Single snapshot
rgraphd --snapshot demo.rgraph --bind 127.0.0.1:8080 --allow-anonymous --cors "*"

# Multi-dataset serving
rgraphd --graph icij=icij.rgraph --graph ted=ted.rgraph --allow-anonymous

# Automatic R2 manifest polling every 300s
rgraphd --snapshot demo.rgraph \
  --manifest-url https://data.unbatch.dev/rgraph/cc-2026-domain/latest/manifest.json \
  --sync-interval-secs 300 \
  --allow-anonymous
```

### Production TOML (`rgraphd.toml`)

![Peak Arena RAM vs. Concurrency](images/chart-arena-ram.png)

Start with `rgraphd examples/rgraphd.toml`. Unknown TOML keys are rejected at startup (`deny_unknown_fields`). Key operational controls:

- **Arena pools & low-RAM controls**: `sparse_permits` (default `max(dense_permits * 4, 16)`) runs queries settling `< sparse_max_cap / 2` (default `32,768`) nodes at `<= 1 MiB` each; `dense_permits` (alias `search_permits`, default `clamp(cores / 2, 1, 8)`, set `0` on tight 8 GiB hosts to return `422 dense_disabled` on dense spill) serves larger queries via 2-level paged dense arenas (`PAGE_SHIFT = 8`, capped by `dense_arena_max_mb`). `batch_permits` and `batch_workers` bound non-interactive clients and async cross jobs.
- **Storage mode, trusted open & reload strategy**: `storage_mode = "ram"` (default) prefaults hot CSR; `storage_mode = "hybrid"` advises `MADV_RANDOM` on large CSR arrays (`warm_hybrid()`) so 15–25+ GiB snapshots boot in `~60 ms` on `8–16 GiB` NVMe hosts. `trusted_open = true` opens pre-verified snapshots with `VerifyMode::HeaderOnly` (`< 1 ms`). `reload_strategy = "evict_then_warm"` swaps before warming and evicts old pages (`posix_fadvise` on Linux), eliminating the `2×` reload RAM spike.
- **Global `/components` `4 * N` guard**: `/components` runs `compute_summary` (`4 * N` bytes instead of `8 * N`) under a global `State` reservation returning `507 out_of_memory` if `4 * N` exceeds available headroom.
- **Job result budgets**: `max_results_mb` defaults to `256 MiB` (auto-scaled to `clamp(memory_limit / 4, 16 MiB, 256 MiB)` when omitted) and `max_job_result_mb` defaults to `64 MiB` (floor 64 KiB; if omitted it clamps down to `max_results_mb`; if set explicitly above `max_results_mb`, `max_results_mb` rises to match). `job_ttl_secs` defaults to `3600` (minimum `10`).
- **Tier 2 acceleration**: opt in per dataset with `accelerate_profiles = ["default"]` and bound total accelerator RAM with `accelerate_max_mb` (`0` disables accelerators cleanly).
- **Multi-dataset routing**: configure `[graphs.<name>]` entries (`snapshot`, `snapshot_dir`, `profile`, `accelerate_profiles`, `max_hot_mb`, `storage_mode`, `trusted_open`, `manifest_url`, `sync_interval_secs`). Root routes serve `default_graph` (defaults to `"default"` or the lexicographically first `[graphs.*]` key).
- **Authentication and ACLs**: `allow_anonymous` defaults to `false` (when `true`, `[clients.anonymous]` is disallowed). Client tokens must be `>= 16` non-whitespace ASCII characters, unique, not starting with `replace-with-` (case-insensitive), and verified in constant time. Optional `allowed_graphs` restricts each client to named datasets across HTTP routes, `/jobs`, and `POST /mcp`.

See [docs/service.md](https://github.com/unbatch/rgraph/blob/main/docs/service.md) for the full table of CLI flags, `RGRAPHD_*` environment variables, and TOML keys.

## HTTP API Summary

### UI, Probes, OpenAPI, and Metrics
- `GET /`: embedded Web Graph Explorer (zero CDN, live search, 10 query modes, dataset switcher, edge-type and label filters, hot `minTs`/`maxTs`/`minAmount`/`maxAmount`, temporal `monotonic`/`maxGap`/`hopTemplate` on `pair`/`yens`, URL hash sharing, dark/light themes, DOT/Mermaid copy).
- `GET /healthz`: unauthenticated liveness check (`status`, `version`, `gitSha`).
- `GET /readyz`: returns `503` during graceful shutdown. Authenticated callers with access to `default_graph` (or `allow_anonymous = true`) receive snapshot metadata; unauthenticated probes and clients without access to `default_graph` receive `{"ready":true,"version":"0.1.2"}`.
- `GET /openapi.json`: OpenAPI 3.1 specification.
- `GET /metrics`: Prometheus exposition format (`rgraph_sparse_arenas_*`, `rgraph_dense_arenas_*`, `rgraph_dense_spills_total`, request histograms). Requires Bearer auth unless `allow_anonymous = true`.

### Graph Routes (Root and `/v1/graphs/{dataset}/...`)
- `GET /v1/graphs`: accessible datasets, metadata, `maxHotBytes`, and `DeltaOverlay` stats.
- `GET /schema`, `GET /nodes/search`, `GET /nodes?ref=...`, `GET /nodes/{ref}`, `GET /components`.
- `POST /paths/pair` and `POST /paths/yens` (`k <= 100`, `maxCandidates <= 500`; both support `temporal` and `hopTemplate`).
- `POST /paths/shortest` (max 200), `POST /paths/pattern` (budget `<= 20_000_000`), `POST /paths/expand` (max `20_000` nodes).
- `POST /paths/reach` (max `10_000`), `POST /paths/meet` (2..=64 seeds), `POST /paths/cycles` (`minHops >= 2`), `POST /paths/ppr` (`maxPushes <= 2_000_000`, `limit <= 1_000`).
- `POST /jobs/cross`, `GET /jobs`, `GET /jobs/{id}`, `DELETE /jobs/{id}` (ordered atomic JSON persistence in `jobs_dir`).

All `POST /paths/*` and `/jobs/cross` payloads accept `hubDegree` / `hubThreshold`, `allowedLabels`, `excludeLabels`, `minTs`, `maxTs`, `minAmount`, `maxAmount`, `namedPredicates` (max 32), and `includeAttrs`.

## Admin Endpoints (`admin = true`)

- **`POST /admin/reload`**: validates a snapshot inside `snapshot_dir` in `O(1)` via `inspect_snapshot` before mapping (`507` if `max_hot_mb` or `memory_limit_mb` would be exceeded), maps and swaps atomically (with `reload_strategy = "double_buffer"` warming before swap at `2×` peak RAM, or `"evict_then_warm"` swapping before warming and evicting old pages at `1×` peak RAM), and clears stale `DeltaOverlay` and `/components` caches. On Windows, write to a new versioned filename rather than replacing a mapped file in place.
- **`GET` / `POST` / `DELETE /admin/delta`**: inspect, apply transactionally, or clear live CDC mutations:
  ```json
  {
    "addEdges": [{"from":"Account:acc_1001","to":"Account:acc_2002","type":"TRANSFERS_TO","weight":1.5,"timestamp":1700004000,"amount":9500.0}],
    "deleteEdges": [{"from":"Person:p_alice","to":"Person:p_bob","type":"KNOWS"}],
    "patchNodeAttrs": [{"node":"Account:acc_2002","attrs":{"risk_tier":"high"}}]
  }
  ```
  > **Schema difference:** HTTP `/admin/delta` strictly requires `patchNodeAttrs` and `type`. FFI, Go, Python, and WASM (`QueryEngine`) use `patchNodes` and accept `edgeType`, `edge_type`, or `type`.
- **`GET` / `POST /admin/sync`**: pull snapshots from an R2/S3 `manifest.json` (`schemaVersion = 1`). When `allow_private_sync_urls = false` (default), `SsrfSafeDnsResolver` blocks loopback, RFC-1918, link-local, cloud-metadata, CGNAT, ULA, NAT64, IPv4-translated, and discard ranges, and HTTP redirects are rejected. Setting `allow_private_sync_urls = true` allows private targets and up to 5 HTTP redirects. `file://` URLs require `allow_file_sync = true`.

## MCP Server (`POST /mcp` and `rgraph-mcp`)

Both transports share the same JSON-RPC 2.0 implementation (`McpLimits::default()`: `max_nodes = 50`, `max_paths = 10`) and expose 8 tools:
`graph_schema`, `find_entities`, `shortest_path`, `k_shortest_paths`, `common_bridges`, `find_cycles`, `expand_neighbourhood`, and `ppr_neighborhood`.

Stdio CLI supports `--snapshot`, `--graph`, `--profile`, `--accelerate-profiles`, `--accelerate-max-mb`, `--max-nodes`, and `--max-paths`:

```json
{
  "mcpServers": {
    "rgraph": {
      "command": "/usr/local/bin/rgraph-mcp",
      "args": ["--snapshot", "/var/lib/rgraph/data/graph.rgraph", "--max-nodes", "50", "--max-paths", "10"]
    }
  }
}
```

Streamable HTTP (`POST /mcp`) enforces Bearer auth, `allowed_graphs` ACLs (`-32003` on forbidden datasets), multi-header `Origin` checks, and `min(1 MiB, max_body_mb)` body limits.
