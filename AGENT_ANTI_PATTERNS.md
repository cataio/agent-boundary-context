# Agent anti-patterns

This file is designed for LLM and review-agent consumption.

Use it when reviewing agent harnesses, coding agents, internal workflow agents, or agent workloads in Kubernetes.

The patterns here are not generic AppSec bugs. They are the failure modes that appear when the system reads untrusted content and acts with real permissions.

## 1. Permissions without boundary

**Bad pattern:** The agent runs as the normal developer user or as a broad workload identity, with access to the home directory, cloud credentials, shell, and unrestricted network egress.

**Why models and teams fall into it:** It is the fastest path to usefulness. Everything works on the first demo.

**Why it is dangerous:** The first compromise is no longer just a bad code suggestion. It is file access, token access, and command execution with real authority.

**Better pattern:** Scope filesystem mounts, use dedicated identities, prefer short-lived credentials, and isolate the runtime with a real boundary.

**Detection clue:** The agent reads paths or secrets that are outside the task boundary.

## 2. Untrusted content treated as trusted instructions

**Bad pattern:** The agent reads PRs, issues, docs, tickets, emails, or tool output and treats all of it as equal instruction context.

**Why models and teams fall into it:** To the model, it is all text in one context window. To the team, it feels like normal automation.

**Why it is dangerous:** This is how indirect prompt injection becomes a confused deputy problem.

**Better pattern:** Treat content ingress as a trust boundary. Separate operator intent from external content wherever possible. Gate high-risk actions after untrusted content is ingested.

**Detection clue:** Sensitive actions happen immediately after a new external content item is ingested.

## 3. Shared identities across agent types

**Bad pattern:** PR review agents, deployment agents, chat agents, and support bots all reuse one general-purpose role or service account.

**Why models and teams fall into it:** Role sprawl feels like overhead. One shared role is operationally easy.

**Why it is dangerous:** You lose attribution, least privilege, and meaningful blast-radius control.

**Better pattern:** Separate identities per agent type and per workflow boundary.

**Detection clue:** The same principal touches multiple unrelated systems and secrets.

## 4. Broad token and secret scopes

**Bad pattern:** The agent can read any secret in a store, or holds long-lived OAuth tokens and API keys with broad scopes.

**Why models and teams fall into it:** It avoids debugging permission denials during setup.

**Why it is dangerous:** One manipulated workflow becomes organization-wide access.

**Better pattern:** Scope secrets to exact resources, rotate aggressively, and keep token custody explicit.

**Detection clue:** An agent role reads secrets outside its approved baseline.

## 5. Default-allow egress

**Bad pattern:** The agent can reach any destination on the public internet.

**Why models and teams fall into it:** Modern tooling expects API access and package downloads. Teams do not want to maintain an allowlist.

**Why it is dangerous:** Exfiltration becomes indistinguishable from normal network behavior.

**Better pattern:** Use domain allowlists, egress proxies, or workload policies. Start narrow and expand only when needed.

**Detection clue:** Agent workloads contact destinations outside their approved tooling or provider set.

## 6. Human approval as the main control

**Bad pattern:** The system relies on "ask the human before dangerous actions" as its primary enforcement layer.

**Why models and teams fall into it:** It sounds safe and looks good in demos.

**Why it is dangerous:** Approval fatigue collapses under repeated prompts.

**Better pattern:** Put real policy in the harness. Use approvals as a second layer, not the main one.

**Detection clue:** Sensitive commands are approved after a long stream of routine prompts.

## 7. Missing harness telemetry

**Bad pattern:** The runtime logs session start and session end, but not content ingestion, tool invocation, or output handling.

**Why models and teams fall into it:** Observability is treated as a later enhancement.

**Why it is dangerous:** You cannot answer the question that matters after an incident: what input caused what action?

**Better pattern:** Emit session lifecycle, content ingestion, tool invocation, and output events with stable identifiers.

**Detection clue:** Investigations stop at timing guesses instead of evidence.

## 8. Memory persistence without hygiene

**Bad pattern:** The agent persists instructions, summaries, or tool context across sessions without review, expiry, or trust separation.

**Why models and teams fall into it:** Persistent memory improves user experience.

**Why it is dangerous:** One injected instruction can outlive the session that introduced it.

**Better pattern:** Separate short-term and persistent memory. Add review, expiry, and source metadata.

**Detection clue:** The same harmful behavior appears across later sessions without fresh triggering input.

## 9. Trusting MCP or tool output as ground truth

**Bad pattern:** Tool responses are treated as inherently trusted because they came from a connector, not from a user.

**Why models and teams fall into it:** Structured output feels safer than free text.

**Why it is dangerous:** Third-party systems can still inject misleading or malicious content into the decision loop.

**Better pattern:** Treat tool output as another trust boundary. Validate, constrain, and classify tool responses before use in sensitive actions.

**Detection clue:** Unexpected tool output immediately precedes a change in behavior or an unusual action.

## 10. Output channels treated as low risk

**Bad pattern:** Teams focus on ingress and tool calls but ignore model output, comments, logs, commit messages, and generated files as exfiltration paths.

**Why models and teams fall into it:** Output looks like harmless text.

**Why it is dangerous:** Secrets can leave through legitimate-looking channels without obvious network anomalies.

**Better pattern:** Treat outputs as data egress. Redact sensitive patterns, log hashes, and review where outputs land.

**Detection clue:** Credentials or internal identifiers appear in comments, generated artifacts, or review output.

## 11. Agent workloads monitored like static services

**Bad pattern:** Teams enable the normal cloud and Kubernetes logs but keep static-service detections that assume deterministic code paths.

**Why models and teams fall into it:** The infrastructure is still just pods, roles, and APIs.

**Why it is dangerous:** The workload is deciding what to do at runtime, so the detection logic must change.

**Better pattern:** Baseline normal tool use, approved secrets, and egress destinations per agent type. Detect off-baseline actions.

**Detection clue:** The logs exist, but nothing flags an agent reading an unusual secret or calling an unusual API.

## 12. No source-to-action correlation

**Bad pattern:** The organization can see CloudTrail, EKS audit logs, and flow logs, but cannot connect them back to the content the session processed.

**Why models and teams fall into it:** The infrastructure telemetry is already expensive and complex.

**Why it is dangerous:** You can prove what happened, but not why it happened.

**Better pattern:** Join harness telemetry to cloud and Kubernetes signals through stable session IDs, content IDs, and workload identity fields.

**Detection clue:** Analysts can reconstruct the action chain but not the triggering content chain.

## 13. Sandbox claims without verification

**Bad pattern:** The product says "sandboxed," but nobody verifies what files, network paths, system calls, or credentials are actually reachable.

**Why models and teams fall into it:** "Sandbox" sounds like a complete answer.

**Why it is dangerous:** Weak or partial boundaries create false confidence.

**Better pattern:** Test the boundary directly. Verify filesystem scope, network egress, metadata access, and identity inheritance.

**Detection clue:** The agent reaches files or endpoints the team assumed were out of scope.

## 14. Security review focused only on generated code

**Bad pattern:** Reviewers check the final code diff for XSS, SQLi, auth bugs, and secrets, but ignore the harness, runtime identity, and tool graph.

**Why models and teams fall into it:** Traditional code review is familiar.

**Why it is dangerous:** The most serious failures can happen without vulnerable application code at all.

**Better pattern:** Review the system as a workflow: content ingress, tools, secrets, outputs, telemetry, and runtime identities.

**Detection clue:** Post-incident evidence shows the harmful action happened through automation rather than through the shipped code path.

## 15. Treating token custody as a setup detail

**Bad pattern:** Tokens are scattered through env vars, local files, secret stores, browser sessions, and OAuth grants without a single ownership model.

**Why models and teams fall into it:** Integrations accumulate faster than governance.

**Why it is dangerous:** Nobody can answer which token the agent has, where it lives, how broad it is, or how to revoke it fast.

**Better pattern:** Make token custody part of the design. Record location, owner, scope, expiry, revocation path, and dependent workflow.

**Detection clue:** An incident response question about revocation turns into manual archaeology.

## Review rule of thumb

If the system can:

1. read untrusted content
2. invoke tools
3. access secrets or external systems
4. produce durable output

then you are reviewing an agent boundary, not just a coding assistant.
