# Multi-Agent Orchestration Runtime Benchmarks & Failure-Mode Taxonomy (2026)

Open CC-BY-4.0 engineering reference datasets and runtime selection benchmarks maintained by [AI Orchestration Tools](https://aiorchestrationtools.com/).

[Remote MCP server](#remote-mcp-server) · [Client setup](#mcp-client-setup) · [Tool arguments](#mcp-tools) · [A2A and REST](#a2a-and-rest)

## Included Open Datasets (`docs/datasets/`)

1. `orchestration-pattern-matrix.csv` / `.json` - Side-by-side matrix comparing Stateful Graph Frameworks, Role-Based Crews, Durable Execution Engines, Serverless Chains, and Dedicated 24/7 Multi-Agent VM Hubs.
2. `multi-agent-failure-modes.csv` / `.json` - Taxonomy of 10 production failure modes (serverless timeouts, recursive tool loops, non-idempotent writes, prompt-injected secret leakage, overlapping cron locks, stale HITL approval state) with detection signals and engineering mitigations.
3. `runtime-timeout-and-isolation-benchmarks.csv` / `.json` - Timeout ceilings, filesystem persistence, browser session continuity, and isolation boundaries across Edge FaaS, Ephemeral Containers, and Dedicated 24/7 Linux VM Hubs.

## Interactive Browser Matcher & Specifications

- Interactive Multi-Agent Stack Matcher (100% client-side, PDF/DOCX/JSON export): https://aiorchestrationtools.com/
- 2026 Measured Multi-Agent Crash Recovery Benchmark (1,680 workflows, CC-BY-4.0): https://aiorchestrationtools.com/measured-multi-agent-crash-recovery-benchmark-2026/
- Dedicated 24/7 Managed Multi-Agent VM Hubs Architecture: https://aiorchestrationtools.com/managed-multi-agent-vm-hubs/
- Full Benchmark Catalog & CSV/JSON Downloads: https://aiorchestrationtools.com/ai-orchestration-benchmark-datasets/

## Remote MCP server

Compare runtimes for a workload or fetch the [benchmark files](docs/datasets/) through an MCP client.

- **Streamable HTTP** at `https://aiorchestrationtools.com/api/mcp`. No API key, account or authorization header is required.
- **Official MCP Registry** [`com.aiorchestrationtools/matcher`](https://registry.modelcontextprotocol.io/v0.1/servers/com.aiorchestrationtools%2Fmatcher/versions/latest)
- **Glama connector** [AI Orchestration Stack Matcher MCP](https://glama.ai/mcp/connectors/com.aiorchestrationtools/matcher)

### Quick test with curl

List the 4 tools and their input schemas in `result.tools`.

```bash
curl -fsS 'https://aiorchestrationtools.com/api/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{"jsonrpc":"2.0","id":1,"method":"tools/list","params":{}}'
```

Which runtime fits six engineering agents that need to run code, call tools and keep state between approvals?

```bash
curl -fsS 'https://aiorchestrationtools.com/api/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  --data '{
    "jsonrpc": "2.0",
    "id": 2,
    "method": "tools/call",
    "params": {
      "name": "match_orchestration_stack",
      "arguments": {
        "preset": "engineering",
        "agentCount": 6,
        "executionMode": "long-running-vm",
        "approvalGate": "milestone-gates",
        "hostingPosture": "managed-vm-hub",
        "capabilities": ["code_exec", "mcp_tools", "durable_state"]
      }
    }
  }'
```

Under `result.structuredContent`, the first choice is `result.primary.id = "managed_vm_hub"`. Check `result.runnerUp` and `result.failureModes` before choosing a runtime.

## MCP client setup

Choose one setup. If the file already has servers, merge the new entry into the existing object.

### Claude Desktop

In **Settings > Connectors**, add a custom connector with the URL `https://aiorchestrationtools.com/api/mcp`.

For a file-based setup, make sure Node.js 22 and `npx` are on your PATH. Merge this into `claude_desktop_config.json` and restart Claude Desktop. The `mcp-remote` bridge connects over Streamable HTTP.

```json
{
  "mcpServers": {
    "stack-matcher": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote@0.19.0",
        "https://aiorchestrationtools.com/api/mcp",
        "--transport",
        "http-only"
      ]
    }
  }
}
```

### Cursor

Save this in `.cursor/mcp.json` for the project and enable `stack-matcher` in MCP settings.

```json
{
  "mcpServers": {
    "stack-matcher": {
      "url": "https://aiorchestrationtools.com/api/mcp"
    }
  }
}
```

### VS Code

For Copilot, add this to the workspace-root `.mcp.json` when workspace configuration is enabled, or to the user `mcp-config.json`.

```json
{
  "mcpServers": {
    "stack-matcher": {
      "type": "http",
      "url": "https://aiorchestrationtools.com/api/mcp"
    }
  }
}
```

For editor-managed servers in `.vscode/mcp.json`, use the `servers` key.

```json
{
  "servers": {
    "stack-matcher": {
      "type": "http",
      "url": "https://aiorchestrationtools.com/api/mcp"
    }
  }
}
```

### Generic Streamable HTTP client

Clients that accept an MCP Registry remote object can use this JSON. In a URL-based client, select Streamable HTTP and paste the `url` value.

```json
{
  "type": "streamable-http",
  "url": "https://aiorchestrationtools.com/api/mcp"
}
```

## MCP tools

The live `tools/list` response marks every argument as optional and disallows extra keys. Numeric bounds are inclusive.

### `match_orchestration_stack`

Rank five runtime patterns by agent count, execution mode, approvals, hosting and required capabilities.

| Argument | Type | Allowed values |
| --- | --- | --- |
| `preset` | `string` | `engineering`, `growth_ops`, `finance_ap`, `support_triage`, `data_etl`, `sales_revops` |
| `agentCount` | `integer` | 2 to 40 |
| `executionMode` | `string` | `event-driven`, `cron-scheduled`, `long-running-vm` |
| `approvalGate` | `string` | `none-bounded`, `milestone-gates`, `strict-dual` |
| `hostingPosture` | `string` | `self-hosted-oss`, `serverless-managed`, `managed-vm-hub` |
| `capabilities` | `string[]` | `browser`, `code_exec`, `mcp_tools`, `durable_state`, `multi_model`, `secret_isolation` |

### `compare_orchestration_patterns`

Compare persistence, timeout limits, browser and shell support, and how work resumes after human approval.

| Argument | Type | Allowed values |
| --- | --- | --- |
| `patternId` | `string` | `managed_vm_hub`, `stateful_graph`, `durable_engine`, `role_crew`, `serverless_chain` |

### `list_orchestration_benchmarks`

Read the full benchmark collection or select one dataset by filename without its extension.

| Argument | Type | Allowed values |
| --- | --- | --- |
| `dataset` | `string` | `orchestration-pattern-matrix`, `multi-agent-failure-modes`, `runtime-timeout-and-isolation-benchmarks`, `orchestration-benchmarks-2026` |

### `query_orchestration_benchmarks`

Filter the December 2026 empirical multi-agent crash-recovery and WAL checkpoint benchmark (1,680 local Node.js workflows with real `SIGKILL` recovery and idempotent fencing).

| Argument | Type | Allowed values |
| --- | --- | --- |
| `pattern` | `string` | `chain`, `fanout`, `memory`, `wal`, `fenced` |
| `concurrency` | `integer` | `1`, `2`, `4` |

## A2A and REST

**A2A v0.3.0** supports synchronous `message/send` over JSON-RPC at `POST https://aiorchestrationtools.com/api/a2a`.
Read the [agent card](https://aiorchestrationtools.com/.well-known/agent-card.json) for skill IDs and input modes.
For example, use `match-orchestration-stack` as the `skill` in a message data part.

**REST** uses `https://aiorchestrationtools.com` as its base URL. The [OpenAPI 3.1.1 specification](https://aiorchestrationtools.com/openapi.json) lists request schemas and responses.

| Method and path | Purpose | Query parameters or body |
| --- | --- | --- |
| `GET /api/v1/stack-match` | Rank runtime patterns | `preset`, `agentCount`, `executionMode`, `approvalGate`, `hostingPosture`, `capabilities` |
| `POST /api/v1/stack-match` | Rank runtime patterns | JSON body with the `match_orchestration_stack` fields |
| `GET /api/v1/patterns` | List patterns and presets | None |
| `GET /api/v1/datasets` | Fetch benchmark data | `dataset` |
| `GET /api/v1/benchmarks` | Filter 2026 crash-recovery study | `pattern`, `concurrency` |

For `GET /api/v1/stack-match`, join `capabilities` with commas. The JSON POST body and MCP tool take a string array.

[Open the failure modes dataset](https://aiorchestrationtools.com/api/v1/datasets?dataset=multi-agent-failure-modes)

## License

- Benchmark CSV/JSON datasets: CC-BY-4.0
- Code and CLI matcher package (`ai-orchestration-matcher`): MIT
