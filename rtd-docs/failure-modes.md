# Production Multi-Agent Failure Modes

Every unattended agent incident traces back to missing deterministic boundaries. Full guardrail checklists live at [Agent Observability, Guardrails & HITL](https://aiorchestrationtools.com/agent-observability-guardrails-hitl/) and [Agent Security & Sandboxing](https://aiorchestrationtools.com/agent-security-and-sandboxing/).

- **FM-01 Serverless Timeout & Lost Browser State:** Move Playwright and git workspaces onto persistent Linux VMs.
- **FM-02 Recursive Tool-Call Loop:** Enforce non-LLM turn limits and terminal 4xx classification.
- **FM-03 Non-Idempotent Write Duplication:** Persist deterministic step idempotency keys prior to outbound dispatch.
- **FM-04 Prompt-Injected Secret Exfiltration:** Isolate secrets inside a host-side proxy outside shell environment variables.
- **FM-07 Stale Approval State:** Verify target object revision hashes (HTTP 409 guard) before resuming paused HITL writes.
