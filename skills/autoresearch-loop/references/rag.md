# RAG, Search, And Prompt Evaluation Reference

Use this reference when the loop involves retrieval, ranking, prompting, summarization quality, answer accuracy, or agent workflow quality.

## Boundaries

Default forbidden surface:

- Production prompt or routing changes without review
- Safety policies
- Private corpora access controls
- Evaluation labels unless the user asks for label maintenance

## Required Baseline

Record:

- Evaluation set or representative query set
- Retrieval settings, prompt versions, model versions, and routing rules
- Baseline answer quality, citation quality, latency, and cost
- Known failure cases
- Corpus version, eval-set version, prompt hash or version, and artifact paths

## Promotion Gates

- Accuracy or task-success improves on the evaluation set.
- Citation grounding does not regress.
- Hallucination or unsupported-answer rate does not increase.
- Latency and cost stay within budget.
- Improvements are not limited to cherry-picked examples.
- Results include slice reporting for representative queries and adversarial cases such as refusal, stale knowledge, citation failure, and context overload.

## Failure Patterns

- Tuning on a tiny hand-picked query set.
- Improving style while factuality regresses.
- Higher recall that floods the model with irrelevant context.
- Prompt changes that pass examples but break refusal or safety behavior.
- Ignoring model/version drift in comparisons.
- Reporting only aggregate score while hiding degraded slices.
