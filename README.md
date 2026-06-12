# Productivity Skills

This repository packages the `productivity` skill group as a folder containing five installable Codex skills:

- `caveman`
- `grill-me`
- `handoff`
- `teach`
- `write-a-skill`

## Structure

The skills live under `productivity/`. Each subdirectory is an installable skill with its own `SKILL.md`.

## Install

Install one skill:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo mahramzan9/productivity-sup5 \
  --path productivity/caveman
```

Install all five:

```bash
python3 ~/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py \
  --repo mahramzan9/productivity-sup5 \
  --path productivity/caveman \
  --path productivity/grill-me \
  --path productivity/handoff \
  --path productivity/teach \
  --path productivity/write-a-skill
```

Restart Codex after installing new skills.
