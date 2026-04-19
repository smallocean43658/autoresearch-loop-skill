# Self-Evaluation Reference

Use this reference when the artifact under test is this skill or another process document.

## Baseline

Record:

- Current `SKILL.md` path, line count, word count, and validation command.
- Current trigger description.
- Known review findings or failure modes.
- Existing reference files and their intended scope.
- Existing iteration log, if present: `references/experiment-log.md`.

## Promotion Gates

A skill-text change is promotable only if:

- It improves at least one rubric item: clarity, second-agent executability, or boundedness.
- It does not make trigger metadata procedural or overly broad.
- It does not add avoidable bloat to the always-loaded `SKILL.md`.
- `quick_validate.py` or the local skill validator passes.
- A second-agent or independent review can identify what changed and how to apply it.

## Minimal Log Entry

Use one line per iteration:

`hypothesis | changed surface | validation command | result | decision | next narrower experiment`

## Second-Agent Review

Ask an independent reviewer to answer:

- What changed?
- Where should the next agent apply it?
- What proof keeps it green?

## Critique Questions

- Did the hypothesis hold, or did the edit only rephrase existing guidance?
- What evidence argues against keeping the change?
- Did the change invite over-triggering, under-triggering, or skipped body reading?
- Did it make the skill easier for a future agent to apply without extra context?
- What uncertainty remains, and what is the next narrower experiment?
