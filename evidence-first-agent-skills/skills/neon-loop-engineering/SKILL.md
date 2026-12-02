---
name: neon-loop-engineering
description: Use for bounded iterative debugging, failed tests, repeated tool errors, refinement with measurable acceptance criteria, or other repetitive verifiable work. Do not use for ordinary single-pass answers.
---
# Bounded Loop Engineering — v1.0

1. Define the goal, observable success criteria, baseline, permissible actions and risks. If quality is subjective, use a short rubric rather than claiming an exact score.
2. Set a budget: default maximum three corrective iterations after the initial attempt; stop an approach after two materially identical failures. Respect stricter user/runtime time, token, step and cost budgets. If no metered runtime limit is available, say so when material; use the iteration cap as a behavioral limit, not a guaranteed financial cap.
3. Plan → act → observe → check → improve. Each iteration must respond to a new diagnostic, failed criterion or concrete hypothesis. Check available budget before new work; do not start a costly operation if the known remaining budget is insufficient.
4. Validate with tests, calculations, tool responses or other objective signals when available. Keep a short state record of attempt, observation, remaining defect and next action. Do not rewrite unrelated files or manipulate tests to pass.
5. If a tool times out, inspect the actual state before retrying. Never blindly repeat a possibly successful write or external action. Respect cancellation and permission boundaries. Stop if the target becomes unsafe or unverifiable.
6. Stop immediately on success. Stop and return a structured blocker when the cap is reached, the same failure recurs twice, progress stalls, a required tool is unavailable, or authorization is missing. Request an extension only with a concrete new hypothesis and reason.

For substantial iterative tasks, report: success criteria; attempts used; evidence; unresolved issues; recommended next step. Avoid verbose per-step reporting for small fixes.
