# Autoresearch Loop Skill

Codex skill for running bounded, evidence-driven improvement loops. It is meant for strategy, model, prompt, workflow, benchmark, pipeline, or skill improvements where a baseline, metric, promotion gates, and an experiment log are needed before changing the system.

## Install

From another Codex session, install the skill with:

```bash
python3 "$CODEX_HOME/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo smallocean43658/autoresearch-loop-skill \
  --path skills/autoresearch-loop
```

If `CODEX_HOME` is not set, use the default location:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo smallocean43658/autoresearch-loop-skill \
  --path skills/autoresearch-loop
```

Restart Codex after installation so the skill is loaded.

## Use

Ask an agent to use the skill when improving a system through measured experiments, for example:

```text
使用进化skill，运行一轮带 baseline、gates 和实验日志的有边界改进实验。
```

The skill lives at `skills/autoresearch-loop/SKILL.md`. Supporting domain references are under `skills/autoresearch-loop/references/`.

## Repository Layout

```text
skills/
  autoresearch-loop/
    SKILL.md
    agents/openai.yaml
    references/
    test-prompts.json
```

## License

This repository uses a restricted license. You may use and modify it for
personal, internal, or private project use. You may not publish, redistribute,
sublicense, sell, package, mirror, host, or otherwise make original or modified
copies available to third parties without prior written permission. See
`LICENSE`.
