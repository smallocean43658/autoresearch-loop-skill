# Trigger Test 2026-04-18

Evaluation mode: dry run against `test-prompts.json` and current `SKILL.md`.

## Trigger Rules Observed

The skill should trigger when:

- The user wants to improve a strategy, model, prompt, workflow, benchmark, pipeline, code path, or skill.
- The task needs measured comparison against a baseline, not intuition or cherry-picked examples.
- There are multiple candidate changes, noisy metrics, optimization pressure, or risk of overfitting/cherry-picking.
- The user explicitly says `使用进化skill` or `进化skill`.

The skill should not trigger fully when:

- The request is a direct one-off edit with ordinary tests or inspection.
- The user already gave an exact change and success can be verified without an experiment loop.

## Dry-Run Results

| Prompt ID | Expected Classification | Observed Classification | Decision |
| --- | --- | --- | --- |
| `skill-self-improve` | Trigger lightly/full self-eval | Triggers. It has a skill artifact, baseline validator, bounded change surface, and dry-run pressure prompts. | pass |
| `too-small-for-loop` | Do not use full loop | Fast triage routes to ordinary implementation because typo fixing has a direct spec and simple verification. | pass |
| `noisy-benchmark` | Trigger full loop | Triggers full loop because performance is noisy, accuracy is a hard boundary, and repeated benchmark gates are needed. | pass |

## Residual Risk

The description is intentionally broad across "strategy, model, prompt, workflow, benchmark, pipeline, or skill". `Fast Triage` is now the guard against over-triggering. A future live test should check whether agents actually stop after triage for small direct edits.
