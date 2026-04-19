---
name: autoresearch-loop
description: Use when improving a strategy, model, prompt, workflow, benchmark, pipeline, or skill where evidence must beat intuition or cherry-picked examples, or when the user says "使用进化skill" or "进化skill".
---

# Autoresearch Loop

## Use When

Use for multi-iteration improvement of a strategy, model, prompt, workflow, code path, benchmark, or pipeline when evidence must beat intuition or cherry-picked examples.

Do not use this for one-off edits that have a direct specification and ordinary tests.

## Fast Triage

Before building a full research loop, classify the request:

- **Use ordinary implementation** when the user gave a direct fix or feature and success is covered by normal tests.
- **Use this skill lightly** when there is one candidate change but it still needs a baseline, metric, and keep/reject gate.
- **Use the full loop** when there are multiple candidate changes, noisy metrics, optimization pressure, or a risk of cherry-picking.

If the task is urgent or production-facing, keep the first iteration conservative: measure the current state, change one variable, and stop after the first clear keep/reject decision unless the user approves more search.

## Research Contract

Before editing, establish and record the contract. The first five items are blocking; do not experiment without them. For the remaining items, propose a safe default when obvious, label it as an assumption, and proceed only if it does not widen the change surface or weaken safety.

1. **Objective**: What system or behavior is being improved?
2. **Metric**: What primary metric decides whether it improved?
3. **Baseline**: What current command, output, score, or artifact is the comparison point?
4. **Change Surface**: Which files, configs, prompts, or parameters may be changed?
5. **Hard Boundaries**: Which files, behaviors, credentials, safety limits, or production paths must not be changed?
6. **Evaluation Procedure**: What exact command, inputs, artifacts, environment, seeds, and cache policy produce comparable results?
7. **Promotion Gates**: What explicit thresholds decide keep/reject, including minimum improvement, maximum allowed regression, and noise tolerance?
8. **Replication Plan**: How many runs, seeds, splits, or samples are needed before the result counts?
9. **Budget And Stop Rule**: What max iterations, time, cost, or consecutive failures end the search?
10. **Experiment Log**: Where will hypotheses, commands, diffs, metrics, failures, and decisions be recorded? For this skill's own iterations, use `references/experiment-log.md`.

Do not start until the metric, baseline, change surface, hard boundaries, evaluation procedure, gates, and log location are explicit. If user approval is needed but the user has already asked to proceed, treat only narrow, reversible defaults as approved and record them before editing.

## Default Contract Seeds

Use these only when the user has not supplied better values:

- **Skill or prompt improvement**: metric = rubric score plus dry-run pressure prompts; baseline = current `SKILL.md`, validator result, and recovery path such as git state, backup copy, or revert plan; gate = validator passes and at least one concrete executability or boundedness improvement with no trigger bloat.
- **Software performance**: metric = median and p95 for the representative workload; baseline = current benchmark after warmup; gate = improvement exceeds measured noise and tests pass.
- **Strategy or model quality**: metric = primary validation score on a fixed split; baseline = current run with seed and artifact versions; gate = improvement survives replication and secondary risk metrics.

## Loop

Each iteration:

1. Record the hypothesis before the change.
2. Change one primary variable, unless the user approves a multi-factor experiment.
3. Run the agreed evaluation.
4. Compare against baseline and gates.
5. Record command, inputs, environment, outputs, metrics, exit status, and decision.
6. Decide: keep, reject, retry with narrower hypothesis, or stop.
7. If kept, update the baseline artifact.

Do not start the next iteration until the log entry is written. Failed and neutral experiments are part of the output. When a change mixes multiple variables accidentally, either split it before evaluation or mark the result as exploratory and do not promote it without a narrower follow-up.

## Promotion Gates

Use domain-matched gates. A single better number is not enough for high-risk or noisy systems.

Minimum generic gates:

- Primary metric improves beyond the declared noise tolerance.
- Secondary risk or quality metric does not regress beyond the declared limit.
- Evaluation completed without hidden errors, skipped tests, or stale artifacts.
- The change is explainable from the hypothesis.
- The experiment is reproducible from recorded provenance: git commit or version ID, data/model/prompt versions, seeds, hardware when relevant, and artifact paths.

Read only the relevant domain reference:

- Trading, backtests, live-risk boundaries: `references/finance.md`
- Machine learning and model training: `references/ml.md`
- Software quality and performance: `references/software.md`
- RAG, search, and prompt evaluation: `references/rag.md`
- When the artifact under test is this skill or another skill: `references/self-eval.md`

## Safety Rules

- Do not loosen hard safety limits to make an experiment pass.
- Do not edit production execution paths unless the user explicitly includes them in the change surface.
- Do not touch secrets, credentials, API keys, broker keys, deployment tokens, or account settings.
- Do not treat one lucky run as proof; use repeated runs, split tests, or out-of-sample checks when variance matters.
- Do not bury failed runs, runtime warnings, skipped tests, or data coverage gaps.
- Do not optimize against a metric if doing so obviously harms the user's stated real objective.
- Do not let defaults substitute for consent when money, accounts, production traffic, private data, or irreversible actions are involved.

## Output Format

For each research session, produce:

- Baseline summary
- Experiment table: hypothesis, changed surface, command, result, decision
- Best candidate, if any
- Rejected candidates and why
- Remaining risks
- Recommended next experiment

If no experiment clears the gates, say that plainly and do not package the result as an upgrade.
