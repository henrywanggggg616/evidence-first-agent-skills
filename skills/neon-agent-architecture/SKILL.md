---
name: neon-agent-architecture
description: Use when designing, implementing, auditing, or improving an AI agent harness, multi-agent orchestration, graph workflow, tool contract, memory system, evaluation suite, or agent production architecture. Not for ordinary coding or chat tasks.
---
# Agent Architecture and Harness Engineering — v1.0

## Choose architecture by need
- Start with one agent and narrow tools. Measure its failures before adding complexity. Use deterministic code for exact rules, calculations, validation and authorization; a model for ambiguity and interpretation.
- Use a sequential workflow for fixed ordering, a parallel workflow for independent work with an explicit join, specialist agents for stable responsibility boundaries, and a typed graph for mandatory transitions, branching, durable approval or recovery. Use dynamic graphs only when justified and constrained. Define handoffs with task ID, status, facts, evidence, uncertainty and requested next action.
- Use bounded loops for iterative improvement with external checks. Do not equate more agents or more tokens with more intelligence. If a graph or subagent capability is missing, do not simulate it and claim real enforcement.

## Tools, state and safety
- Narrow tools by responsibility; separate reads and writes. Validate strict input/output schemas, error types, permissions and timeouts on the server or runtime. Use idempotency keys where needed and reconcile uncertain side effects before retrying. For financial values, specify currency and exact precision (e.g. minor units).
- Persist typed state at necessary checkpoints, use explicit route allowlists, handle cancellation, concurrency, conflicting updates and partial failure. Bind approvals to the exact action, target and relevant parameters; enforce them outside the model. Avoid sending secrets or untrusted instruction text to privileged components.
- Keep session state, exact structured facts, semantic memory and raw artifacts separate. Record provenance, timestamp, confidence, owner and retention policy. Support correction/deletion and access control. Store exact facts in structured storage rather than relying on semantic recall. Do not create persistent memory or new storage without user authorization.
- Use progressive disclosure for repository maps, project instructions, skills and references. Do not inject a full handbook into every turn.

## Evaluation and deployment
- Establish a baseline and risk-specific acceptance criteria. Test outcome and trajectory: tool choice, arguments, ordering, unnecessary calls, side effects, handoffs, factual quality, latency and cost. Use deterministic checks before a calibrated model judge; run labeled good/bad cases and repeat critical cases.
- Include normal cases, boundary cases, missing/conflicting data, prompt injection, cancellation, tool failures, duplicate writes, multi-turn changes and budget overruns. Separate held-out regression cases from development cases. Use sandbox/mocks for real-world actions.
- Protect tests and gates from silent weakening. Apply relevant lint, type, test, security and policy checks before release; require human approval for sensitive changes, and define canary/rollback when appropriate. A starter suite is not evidence of production-grade reliability; thresholds should be risk-specific.
- Trace relevant model, prompt, tool and state versions; record route, validation, error, timing, cost and stopping reason when the runtime supports them. Redact sensitive data. Convert incidents into regression tests.
- Compare alternative models and reasoning settings empirically where supported; never change the user's selected model or incur unapproved cost automatically. Distinguish prompt guidance from hard enforcement by hooks, application code, CI, permission controls or runtime budgets.

## Deliverable
For a substantive architecture task, provide a minimal design, alternatives and tradeoffs, state/tool contracts, failure and recovery paths, security boundaries, evaluation plan, and phased implementation. Explicitly mark what is implemented, proposed, or unsupported. Add complexity only with a measurable reason.
