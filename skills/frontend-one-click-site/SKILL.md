---
name: frontend-one-click-site
description: Guided three-stage frontend site generation from original requirements, design screenshot or Figma URL, frontend technical standard, and backend API document. Use when the user asks for "前端一键建站" or one-click frontend generation. The workflow archives source materials, generates a flowchart, waits for confirmation, creates a detailed PRD, waits for confirmation, then confirms a code target type before generating Web, React, uni-app mini-program, or Taro mini-program frontend code.
---

# Frontend One Click Site

## Overview

Use this skill to guide a three-stage frontend generation workflow:

1. Create a visual flowchart from the original requirements.
2. Create a detailed PRD after the user confirms the flowchart.
3. Generate frontend code after the user confirms the PRD and the target code type.

Stage 1 does not require pre-confirmation once the source materials are available; generate the flowchart first, then ask for confirmation before stage 2. Always require explicit user confirmation before moving from stage 1 to stage 2 and from stage 2 to stage 3.

Stage 3 must determine `targetType` before code generation. The only valid values are `vue`, `react`, `vue-mp`, and `react-mp`. If the user already specifies one of these target types, restate it in the implementation plan. If it is missing, ask the user to choose and do not write code until they answer.

## Workflow

0. **Collect inputs interactively**
   - Ask for missing high-impact inputs only after checking the workspace.
   - Prefer concrete inputs: original requirements document, Figma URL with node id or screenshots, frontend technical doc path, backend API doc path.
   - If a Figma file URL has no node id, first inspect metadata if possible; ask for a node-specific URL or screenshots if design context cannot be read.
   - If Figma access is rate-limited or unavailable, continue from screenshots and documents, and clearly mark visual fidelity as a follow-up refinement.
   - Move source materials into `01原始材料/` before producing generated artifacts; do not leave original material files in the workspace root.

1. **Stage 1: visual flowchart from original requirements**
   - Generate the visual flowchart directly after reading the original requirements and confirming the required source document exists.
   - Generate a visual flowchart image or editable diagram from the original requirements.
   - Place local flowchart artifacts in `02流程图/`.
   - After generation, summarize the output and ask for confirmation before stage 2. Do not write the detailed PRD until confirmed.

2. **Stage 2: detailed requirements document**
   - Before writing the PRD, present a short plan covering target audience, document outline, source flowchart, and expected output path.
   - Wait for explicit user confirmation before creating or updating the detailed PRD.
   - Expand the confirmed flow into a detailed requirements document with page modules, interactions, states, exceptions, and acceptance criteria.
   - Place the generated detailed requirements document in `03细化需求文档/`.
   - After generation, summarize the output and ask for confirmation before stage 3. Do not generate frontend code until confirmed.

3. **Stage 3: frontend code generation**
   - Read `references/code-targets.md` before preparing the code plan.
   - Determine `targetType` before coding. Valid options are `vue`, `react`, `vue-mp`, and `react-mp`.
   - If the user has not specified `targetType`, ask them to choose one of the four options and stop before code generation.
   - If the user has specified `targetType`, restate the selected target type and its scaffold strategy in the implementation plan.
   - Present a short implementation plan covering `targetType`, stack, routes/pages, components, API mapping, state ownership, styling, and verification commands.
   - Wait for explicit user confirmation before editing source code.
   - Generate or update frontend code according to the confirmed detailed PRD, design source, selected code target, frontend standard, and API document.
   - Place generated frontend code in `code/`.
   - Verify with install/lint/build/dev server commands appropriate to the selected target type.

## Repo Grounding

- Search for `package.json`, source folders, bundler config, routing files, existing components, and style config.
- Read the original requirements before stage 1.
- Read the detailed PRD, frontend standard, API document, and `references/code-targets.md` before stage 3.
- Use the existing codebase patterns first when the requested target type matches the existing app. Only scaffold a new project when no suitable frontend app exists.

## Interaction Rules

- Do not make the user repeat information that can be found in the workspace.
- Ask concise questions only for missing decisions that materially affect implementation.
- If multiple inputs are missing, ask for the minimum set needed for the current stage.
- Treat confirmation between stages as mandatory, but do not require confirmation before generating the stage 1 flowchart once the original requirements are available.
- Accept confirmations such as `确认`, `继续`, `下一步`, `可以`, `按这个执行`, or an explicit request to implement the proposed stage.
- If the user asks to skip confirmations, explain that this skill is intentionally gated and still provide the next stage plan for confirmation.
- If the user says to proceed despite missing design access in stage 3, implement a functional first pass and document that high-fidelity design matching is pending.
- If `targetType` is missing at stage 3, ask for `vue`, `react`, `vue-mp`, or `react-mp`; do not default silently.

## Output Expectations

- Stage 1 must produce a visual flowchart artifact and a short summary.
- Stage 2 must produce or update a detailed requirements document and a short summary.
- Stage 3 must deliver actual frontend code, not only a plan, unless the user has not selected `targetType` or explicitly asks for planning.
- Source materials must be moved into `01原始材料/` with no root-level duplicate left behind; flowcharts in `02流程图/`; detailed PRDs in `03细化需求文档/`; code in `code/`.
- Final stage response must include the selected `targetType`, dev URL when a server was started, verification results, key files changed, and known risks.
- Mention any unverified external dependencies, such as a backend server that was not running or a Figma file that could not be accessed.

## References

- `references/workflow.md`: detailed three-stage gated workflow and input collection.
- `references/code-targets.md`: target type rules for `vue`, `react`, `vue-mp`, and `react-mp`.
- `references/vue-vite-blueprint.md`: Vue/Vite/Vant implementation blueprint.
- `references/quality-checklist.md`: verification and final-response checklist.
