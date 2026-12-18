# Long-Running VM-Backed Agents vs Serverless Chains

Serverless functions work cleanly for sub-30-second stateless webhooks. Teams running authenticated browser checks, local git worktrees, or recurring cron sweeps outgrow serverless cutoffs rapidly. Read the complete engineering breakdown at [VM-Backed Agents vs Serverless Chains](https://aiorchestrationtools.com/vm-backed-agents-vs-serverless-chains/) or explore [Managed 24/7 Multi-Agent VM Hubs](https://aiorchestrationtools.com/managed-multi-agent-vm-hubs/).

## Key Runtime Envelopes

- **Edge / FaaS Isolates:** 30s to 5m ceiling, no persistent filesystem, no local Chromium binary.
- **Ephemeral Containers:** 15m to 60m job cutoff, scratch disk wiped on exit, cookies dropped between runs.
- **Dedicated 24/7 Linux VM Hub:** Unbounded systemd execution, NVMe git worktrees, persistent Playwright profiles, single-flight cron locks, and host-side secret isolation.
