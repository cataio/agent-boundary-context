# Review prompt for coding agents

Use this prompt with Claude Code, Cursor, Codex, or an internal review agent when you want a security review that is specific to AI agents and harnesses.

```text
Review this change as an AI agent security and monitoring review, not just a generic code review.

Use the anti-patterns in AGENT_ANTI_PATTERNS.md and the telemetry model in MONITORING_PATTERNS.md.

Focus on:
- trust boundaries
- untrusted content ingestion
- tool invocation and actuator design
- token custody and secret scope
- runtime identity and permissions
- sandbox and egress assumptions
- memory persistence risks
- output and exfiltration channels
- missing telemetry that would block investigation
- detections or monitoring gaps introduced by the change

Do not stop at code-level issues like SQL injection or XSS unless they are part of the actual change.
Prioritize system-level agent failures:
- prompt injection becoming action
- broad permissions without isolation
- shared identities across agent types
- missing source-to-action correlation
- monitoring assumptions that break for agent workloads

Output format:
1. High-severity findings first
2. For each finding: what is wrong, why it matters, and what control or telemetry is missing
3. End with a short note on what should be monitored if this ships
```

## When this prompt is most useful

- PR review agents
- internal workflow agents
- coding-agent harness changes
- MCP server and connector integrations
- Kubernetes deployments of agent workloads
