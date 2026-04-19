# Experiment Log

Use one line per iteration:

`hypothesis | changed surface | validation command | result | decision | next narrower experiment`

Append one summary line per iteration. Keep full commands, outputs, diffs, and artifacts in their run outputs, not in this file.

## Entries

2026-04-14 harden-loop | Make baseline/evaluation/logging blocking conditions to reduce research theater | `python3 $CODEX_HOME/skills/.system/skill-creator/scripts/quick_validate.py $CODEX_HOME/skills/autoresearch-loop` | valid; SKILL.md 84 lines after compaction; added replication, provenance, stop rule, and domain hygiene gates | keep | test real project invocation

2026-04-14 self-eval | Add a compact self-evaluation surface so the skill can improve itself without guesswork | same validator | valid; SKILL.md 85 lines / 611 words; added `references/self-eval.md`; trigger description narrowed | keep | pressure-test whether a second agent can run a self-improvement iteration from files alone

2026-04-14 log-handoff | Make self-improvement handoff explicit so the next agent can find the log and review proof | same validator | valid; SKILL.md 85 lines / 618 words; added canonical self-log pointer and second-agent review questions | keep | run a real project invocation before adding more rules

2026-04-14 chinese-trigger | Let the Chinese phrase "使用进化skill" trigger this skill without renaming the ASCII skill directory | same validator | valid; frontmatter 207 chars; SKILL.md 85 lines / 626 words; UI default prompt localized | keep | use the phrase in a future session after skill metadata reload

2026-04-18 triage-defaults | Reduce blocking behavior while preserving measurement discipline | `python3 $CODEX_HOME/skills/.system/skill-creator/scripts/quick_validate.py $CODEX_HOME/skills/autoresearch-loop`; `python3 -m json.tool $CODEX_HOME/skills/autoresearch-loop/test-prompts.json` | valid; SKILL.md 104 lines / 943 words; added fast triage, blocking/nonblocking contract split, default contract seeds, and reusable pressure prompts | keep | run one real optimization task and check whether defaults cause over-triggering

2026-04-18 trigger-dry-run | Test whether the revised trigger and fast triage classify common prompts correctly | dry run against `test-prompts.json`; `python3 $CODEX_HOME/skills/.system/skill-creator/scripts/quick_validate.py $CODEX_HOME/skills/autoresearch-loop` | valid; 3/3 dry-run classifications passed; report in `references/trigger-test-20260418.md` | keep | run a future live invocation to check over-triggering on small direct edits

2026-04-18 live-negative-trigger | Check whether a small direct README typo fix avoids the full loop | local fixture in `/tmp/autoresearch-trigger-test`; `perl -0pi -e 's/tpyo/typo/'`; `! grep -q 'tpyo'` | pass; ordinary implementation path used; report in `references/live-trigger-test-20260418.md` | keep | repeat in a fresh independent session when subagent testing is explicitly requested

2026-04-18 subagent-trigger-test | Independently verify trigger classifications and review trigger risks | explorer subagent read `SKILL.md` and `test-prompts.json`; `python3 $CODEX_HOME/skills/.system/skill-creator/scripts/quick_validate.py $CODEX_HOME/skills/autoresearch-loop` | pass; 3/3 classifications matched; added explicit recovery-path baseline for skill/prompt improvement; report in `references/subagent-trigger-test-20260418.md` | keep | future live test in a fresh session after skill metadata reload
