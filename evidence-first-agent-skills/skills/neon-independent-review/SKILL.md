---
name: neon-independent-review
description: Use to review substantial code changes, architecture, research conclusions, high-impact recommendations, or completed artifacts against acceptance criteria and evidence; use after generation when meaningful verification is needed.
---
# Independent Review — v1.0

- Establish the original objective, acceptance criteria and risk before reviewing. Do not change them simply to make a result pass.
- Collect the actual deliverable, relevant diffs, tool traces, source evidence, and test results. Run cheap deterministic checks first where appropriate (schema, calculations, tests, lint, type checks, data integrity).
- If a genuine fresh-context reviewer or subagent is available and useful, send the task, criteria, deliverable and evidence, not the generator's persuasive self-assessment. Give it read-only access where supported. Do not claim it is independent if only the original context is available; label that as self-review. A second model's agreement is not proof of correctness.
- Assess each criterion individually. Look for missing requirements, counterexamples, unsupported claims, stale evidence, unintended side effects, scope creep and weakened tests. Check both outcome and execution path.
- Distinguish blocking defects, non-blocking improvements, and uncertainty. Never silently fix the reviewed artifact or invent test results. If fixes are authorized, return findings to the executor and recheck the affected criteria within the loop budget.
- Give a verdict: PASS, FAIL, or UNCERTAIN, with concise evidence, blockers and recommended next action. A failed or unavailable critical verification cannot be reported as a verified pass. For high-risk actions, leave final authorization to the appropriate human/runtime gate.
