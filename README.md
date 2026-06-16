# Frontend One Click Site Skill

`frontend-one-click-site` is a Codex skill for staged frontend generation. It guides a three-step workflow:

1. Generate a visual flowchart from the original requirements.
2. Wait for confirmation, then generate a detailed PRD.
3. Wait for confirmation, then confirm `targetType` and generate frontend code.

Supported code targets:

- `vue`
- `react`
- `vue-mp`
- `react-mp`

## Repository Layout

```text
skills/
  frontend-one-click-site/
    SKILL.md
    agents/openai.yaml
    references/
```

## Install In Codex

After this repository is published to GitHub, install the skill with the built-in installer:

```bash
python "$HOME/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo <github-owner>/<github-repo> \
  --path skills/frontend-one-click-site \
  --method git
```

Restart Codex after installation so the new skill is discovered.

## Manual Install

Copy `skills/frontend-one-click-site` into your local Codex skills directory:

```text
~/.codex/skills/frontend-one-click-site
```

Then restart Codex.
