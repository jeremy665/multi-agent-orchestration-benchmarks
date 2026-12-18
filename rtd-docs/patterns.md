# Multi-Agent Orchestration Patterns

Selecting the right control-plane topology determines whether an agent fleet degrades gracefully or loops silently overnight. See the full interactive topology selector on [Multi-Agent Orchestration Patterns](https://aiorchestrationtools.com/multi-agent-orchestration-patterns/) and the [2026 Framework Comparison](https://aiorchestrationtools.com/langgraph-vs-crewai-vs-durable-engines/).

| Pattern | Control Mechanism | Recommended Scale | Primary Failure Guard |
|---|---|---|---|
| Sequential Checked Pipeline | Linear stage list + schema checks | 2 to 4 agents | Strict typed JSON contracts |
| Intent Router + Specialist Pool | Fast classifier -> narrow domain workers | 3 to 10 agents | 5 to 8 MCP tools max per role |
| Supervisor + Checked Sub-Agents | Central planner + write approval queue | 4 to 12 agents | Hard hop cap + revision lock |
| Hierarchical Control Plane | Top dispatcher + isolated department sub-hubs | 12 to 40 agents | Single-tenant VM boundaries |
