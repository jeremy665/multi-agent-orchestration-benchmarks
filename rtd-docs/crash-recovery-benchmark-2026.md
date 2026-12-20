# 2026 Multi-Agent Crash Recovery & Idempotent Fencing Benchmark

Full study and interactive downloads: [Measured Multi-Agent Crash Recovery Benchmark (2026)](https://aiorchestrationtools.com/measured-multi-agent-crash-recovery-benchmark-2026/)

## Scope & Methodology

- **1,680 measured workflows** (280 per strategy, plus 60 excluded warmups) on Linux 7.0.0-1017-gcp x64, Node v22.23.5, ext4.
- **Fault mix:** 168 confirmed child-process `SIGKILL` events and 336 injected deadline timeouts across seeded balanced blocks (seed `20261220`).
- **Strategies tested:** Sequential chain, Stateless fan-out (2 and 4), In-memory graph, File WAL (`fsync`), and Fenced event log with idempotency keys and stale-lease checks.

## Summary Results

| Strategy | Concurrency | p50 (ms) | p95 (ms) | p99 (ms) | Duplicate writes | Wasted work |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Sequential chain | 1 | 744.1703 | 7738.5539 | 13501.3287 | 156 | 28.7078% |
| Stateless fan-out | 2 | 733.5287 | 7546.9384 | 13278.9358 | 156 | 30% |
| Stateless fan-out | 4 | 578.0163 | 7165.9376 | 12180.9627 | 156 | 32.3671% |
| In-memory graph | 4 | 569.6133 | 8095.7131 | 12916.3928 | 44 | 11.3924% |
| File WAL | 4 | 704.7437 | 6825.4593 | 13082.7648 | 28 | 4.7619% |
| Fenced event log | 4 | 731.4073 | 6840.5842 | 12370.1813 | 0 | 4.7619% |

## Downloads & Live Query Endpoints

- Summary CSV: `https://aiorchestrationtools.com/datasets/orchestration-benchmarks-2026.csv`
- Raw trials CSV: `https://aiorchestrationtools.com/datasets/orchestration-trials-2026.csv`
- SHA-256 manifest: `https://aiorchestrationtools.com/datasets/manifest.json`
- REST API: `GET https://aiorchestrationtools.com/api/v1/benchmarks?pattern=fenced&concurrency=4`
- Remote MCP tool (`https://aiorchestrationtools.com/api/mcp`): `query_orchestration_benchmarks`
