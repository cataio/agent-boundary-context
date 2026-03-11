# Monitoring patterns for agent systems

Infrastructure logs are necessary but not sufficient for agent systems.

The runtime is still a process, a pod, an identity, and a network path. But the workload is making decisions at runtime based on content it ingests. That means the monitoring model has to connect three things:

1. **content**
2. **action**
3. **identity**

## The baseline signals

If the agent runs in AWS and Kubernetes, start here:

| Signal | What it tells you |
| --- | --- |
| CloudTrail | Which AWS APIs the workload identity called |
| EKS audit logs | Which Kubernetes APIs the workload or operators called |
| GuardDuty | Managed detections and high-value AWS findings |
| VPC Flow Logs | Which destinations the workload reached |

Do not start with generic app logs and call it observability.

## The missing signal: harness telemetry

Without harness telemetry, you can see the action but not the decision path.

Minimum event set:

| Event | Required fields |
| --- | --- |
| `session_started` | `session_id`, `trigger`, `trigger_id`, `timestamp` |
| `content_ingested` | `session_id`, `source`, `content_id`, `content_hash`, `timestamp` |
| `tool_invoked` | `session_id`, `tool_name`, `args`, `timestamp` |
| `output_emitted` | `session_id`, `output_channel`, `output_hash`, `timestamp` |
| `session_ended` | `session_id`, `status`, `timestamp` |

That is the minimum viable audit surface.

## The first detections to build

### 1. Secret access outside approved baseline

Question: did this agent read a secret it does not normally need?

### 2. Unexpected egress destination

Question: did this agent talk to something outside its approved provider and tooling set?

### 3. Content ingestion followed by sensitive action

Question: did a sensitive action happen immediately after the session ingested external content?

### 4. Tool invocation rate anomaly

Question: is the agent looping, enumerating, or behaving outside its normal pattern?

### 5. Sensitive output emission

Question: did credentials or internal data leave through comments, logs, or generated artifacts?

## The lookups that make detections useful

| Lookup | Purpose |
| --- | --- |
| agent role to approved secrets | Distinguish normal from suspicious secret reads |
| agent name to approved destinations | Make egress detections meaningful |
| service account to IAM role map | Connect Kubernetes and cloud signals |
| agent type to expected tools | Reduce noise in tool-anomaly detections |

## Practical example: PR review agent in EKS

The agent:

- receives a GitHub webhook
- ingests PR description and diff
- uses a model
- reads one GitHub token secret
- posts a review comment

The normal baseline should be narrow:

- one or two secrets
- one small set of approved destinations
- one defined service account and IAM role
- predictable tool set

If the same agent starts reading unrelated secrets, touching new APIs, or increasing tool-call volume after a specific PR, that is where the investigation starts.

## What good investigations can answer

1. Which content item entered the session?
2. Which tool call followed?
3. Which identity performed the cloud or Kubernetes action?
4. Which output channel or destination was touched next?

If your monitoring stack cannot answer those four questions, the agent boundary is under-instrumented.

## Implementation rule

Treat agent telemetry like a real pipeline:

- receive
- parse
- transform
- map
- ship

Bad telemetry design is still bad pipeline design. If the fields are inconsistent, missing, or badly mapped, the detections rot quickly.
