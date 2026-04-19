# Machine Learning Reference

Use this reference when the loop involves model training, fine-tuning, architecture changes, datasets, hyperparameters, or evaluation metrics.

## Boundaries

Default forbidden surface:

- Production model deployment
- Dataset labels or test sets used as optimization targets
- Safety filters and policy checks
- Training data deletion or irreversible preprocessing
- Credentialed model registry operations

## Required Baseline

Record:

- Dataset versions and splits
- Training command
- Evaluation command
- Random seeds, hardware, and time budget when relevant
- Baseline metrics on train, validation, and test or holdout sets
- Dataset hashes or version IDs, model version, code commit, and artifact paths

## Promotion Gates

- Validation metric improves.
- Holdout or out-of-sample metric does not regress.
- Training remains within the time, memory, and cost budget.
- No evidence of data leakage.
- Ablation or comparison supports the claimed cause of improvement.
- Results are reported across required seeds or splits with spread, not just best run.
- Slice, subgroup, or calibration metrics do not regress when relevant.

## Failure Patterns

- Optimizing directly on the test set.
- Reporting only the best seed.
- Confusing faster training with better final quality.
- Comparing runs with different data, token budgets, or evaluation scripts.
- Hiding instability, divergence, or degraded minority slices.
- Promoting an average metric gain that comes from harming important slices.
