# Agent Boundary Context

Security anti-patterns for AI agents, agent harnesses, and the systems that monitor them.

This repo exists for one specific gap: most "AI secure coding" references stop at code vulnerabilities. That matters, but it is not the whole problem once the system reads untrusted content, calls tools, holds tokens, and acts with real permissions.

This repo is the twist on that model.

It focuses on:

- **agent harnesses**
- **trust boundaries**
- **token custody**
- **prompt injection as a systems problem**
- **monitoring and telemetry for autonomous workloads**

## Who this is for

- Security engineers reviewing coding agents or internal AI agents
- Platform teams operating agent workloads in Kubernetes
- AI builders who need a security and monitoring lens, not generic safety slogans

## What is in here

| File | Purpose |
| --- | --- |
| [AGENT_ANTI_PATTERNS.md](AGENT_ANTI_PATTERNS.md) | A prompt-friendly reference of the failure patterns that matter for AI agents |
| [MONITORING_PATTERNS.md](MONITORING_PATTERNS.md) | The telemetry, detections, and runtime signals that make agent systems observable |
| [REVIEW_PROMPT.md](REVIEW_PROMPT.md) | A pasteable review prompt for coding agents or security review agents |

## The central idea

The model is not the boundary. The harness is.

A model that writes insecure SQL is a normal AppSec problem. A harness that reads a pull request, decides to call a tool, pulls a secret, and posts a comment is a different class of system. The security question moves from "did it generate vulnerable code?" to "what can it actually do, with which permissions, after reading whose content?"

That is the boundary this repo cares about.

## The highest-value anti-patterns

| Pattern | Why it matters |
| --- | --- |
| Permissions without isolation | Powerful agents become full-host risk instantly |
| Untrusted content treated as trusted instructions | Prompt injection becomes an execution problem |
| Shared identities across agent types | You lose attribution and blast-radius control |
| Broad token and secret scopes | One compromised workflow becomes broad data access |
| Default-allow egress | Exfiltration becomes a routine API call |
| Missing harness telemetry | You cannot connect input to action after the fact |
| Human approval as the main control | Approval fatigue defeats the control surface |
| Agent workloads monitored like static services | The logs exist, but the detections are wrong |

## How to use it

### As a reference file

Load [AGENT_ANTI_PATTERNS.md](AGENT_ANTI_PATTERNS.md) into a model or review agent as context when you are designing or reviewing an agent system.

### As a review layer

Use [REVIEW_PROMPT.md](REVIEW_PROMPT.md) with Claude Code, Cursor, or an internal review agent to force a check against the anti-pattern list.

### As an implementation guide

Use [MONITORING_PATTERNS.md](MONITORING_PATTERNS.md) when you need to turn the threat model into telemetry and detections.

## How this differs from generic secure-coding context

Generic secure-coding context focuses on XSS, SQL injection, auth bugs, secrets in code, and unsafe dependency usage.

Those are still relevant.

But agent systems add another layer:

- content as an attack channel
- tools as actuators
- memory as persistence
- tokens as operational trust
- telemetry as the missing audit surface

This repo targets that layer.

## Source material

This repo is original work built around Cata Sarafoleanu's AI and security writing, especially:

- [Agent Harnesses Are the New Attack Surface](https://sarafoleanu.com/blog/ai-agents/agent-harnesses-attack-surface)
- [Your AI Coding Agent Is an Attack Surface](https://sarafoleanu.com/blog/ai-agents/coding-agent-attack-surface)
- [When Your Workload Makes Decisions: Monitoring AI Agents in EKS](https://sarafoleanu.com/blog/sec-monitoring/monitoring-ai-agents-eks)
- [EKS Security Monitoring with Splunk: The Four Sources That Matter](https://sarafoleanu.com/blog/sec-monitoring/monitoring-eks-splunk)
- [What Is an Agent Harness?](https://sarafoleanu.com/fundamentals/what-is-a-harness)

It is also conceptually inspired by the idea behind [Arcanum-Sec/sec-context](https://github.com/Arcanum-Sec/sec-context): create security context that LLMs can actually consume. The difference here is scope and viewpoint. This repo is not a fork and does not try to be a generic secure-coding encyclopedia. It is a practitioner-oriented context pack for AI agents, trust boundaries, and monitoring.

## License

Prose is available under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Code snippets and query examples are available under the MIT license in [LICENSE-CODE](LICENSE-CODE).
