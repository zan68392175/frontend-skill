# 前端一键建站技能

`frontend-one-click-site` 是 Codex 中一项用于分阶段生成前端的技能。 一共分为三步工作流程：

1. 根据原始需求生成流程图。
2. 等待确认后，生成详细的产品需求文档 (PRD)。
3. 等待确认，然后确认targetType并生成前端代码。

支持的代码语言类型:

- `vue`
- `react`
- `vue-mp`
- `react-mp`

## 存储库布局

```text
skills/
  frontend-one-click-site/
    SKILL.md
    agents/openai.yaml
    references/
```

## 在 Codex 中安装

### 将此代码库发布到 GitHub 后，使用内置安装程序安装该技能：

```bash
python "$HOME/.codex/skills/.system/skill-installer/scripts/install-skill-from-github.py" \
  --repo <github-owner>/<github-repo> \
  --path skills/frontend-one-click-site \
  --method git
```

安装完成后重启 Codex，以便发现新技能。

### 手动安装

复制 `skills/frontend-one-click-site` 到本地 Codex 技能目录：

```text
~/.codex/skills/frontend-one-click-site
```

然后重启 Codex。
