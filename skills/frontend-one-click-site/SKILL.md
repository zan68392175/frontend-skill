---
name: frontend-one-click-site
description: Guided staged frontend site generation from original requirements, design screenshot or Figma URL, frontend technical standard, and backend API document. Use when the user asks for "前端一键建站" or one-click frontend generation. The workflow archives source materials, generates a flowchart, waits for confirmation, creates a detailed PRD, collects PRD refinement questions for user confirmation, generates a second confirmed PRD, then confirms a code target type before generating Vue, React, uni-app mini-program, Taro mini-program, or native static-site frontend code with required structure comments, logic comments, and UTF-8 encoding checks.
---

# Frontend One Click Site

## Overview

Use this skill to guide a five-stage frontend generation workflow:

1. Create a visual flowchart from the original requirements.
2. Create a detailed PRD after the user confirms the flowchart.
3. List PRD refinement questions with recommended defaults and collect user confirmations.
4. Create a second confirmed PRD from the detailed PRD and the confirmed answers.
5. Generate frontend code after the user confirms the second PRD and the target code type.

Stage 1 does not require pre-confirmation once the source materials are available; generate the flowchart first, then ask for confirmation before stage 2. Always require explicit user confirmation before moving from stage 1 to stage 2, from stage 2 to stage 3, and from stage 4 to stage 5.

Stage 5 must determine `targetType` before code generation. The only valid values are `vue`, `react`, `vue-mp`, `react-mp`, and `native`. If the user already specifies one of these target types, restate it in the implementation plan. If it is missing, ask the user to choose and do not write code until they answer.

## Workflow

0. **Collect inputs interactively**
   - Ask for missing high-impact inputs only after checking the workspace.
   - Prefer concrete inputs: original requirements document, Figma URL with node id or screenshots, frontend technical doc path, backend API doc path.
   - If a Figma file URL has no node id, first inspect metadata if possible; ask for a node-specific URL or screenshots if design context cannot be read.
   - If Figma access is rate-limited or unavailable, continue from screenshots and documents, and clearly mark visual fidelity as a follow-up refinement.
   - Move source materials into `01原始材料/` before producing generated artifacts; do not leave original material files in the workspace root.
   - Treat generated Markdown, HTML, CSS, JS, JSON, and configuration files as UTF-8 by default; if any source or output shows garbled Chinese text, fix the encoding before continuing.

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
   - Ensure the generated document is saved as UTF-8 and the Chinese content is readable before asking for the next confirmation.
   - After generation, summarize the output and ask for confirmation before stage 3. Do not collect PRD refinement questions until confirmed.

3. **Stage 3: PRD refinement question confirmation**
   - Read the detailed PRD and list only the issues that still affect implementation decisions.
   - Each question must include a question id or number, the question itself, a recommended default, and a place for user confirmation or revision.
   - Use a "question + recommended default" format instead of an unstructured brainstorm list.
   - Wait for the user to confirm or revise each question before creating the second PRD.
   - Produce a PRD question artifact when useful so the confirmation set is easy to track.

4. **Stage 4: second confirmed PRD**
   - Create `04二次确认需求文档/` if missing.
   - Generate a second confirmed requirements document from the detailed PRD plus the user-confirmed question answers.
   - The document should keep the stable body of the detailed PRD and add a clear section for confirmed decisions.
   - Place the second confirmed PRD in `04二次确认需求文档/`.
   - Ensure the generated document is saved as UTF-8 and the Chinese content is readable before asking for the next confirmation.
   - After generation, summarize the output and ask for confirmation before stage 5. Do not generate frontend code until the second confirmed PRD is accepted.

5. **Stage 5: frontend code generation**
   - Read `references/code-targets.md` before preparing the code plan.
   - Determine `targetType` before coding. Valid options are `vue`, `react`, `vue-mp`, `react-mp`, and `native`.
   - If the user has not specified `targetType`, ask them to choose one of the five options and stop before code generation.
   - If the user has specified `targetType`, restate the selected target type and its scaffold strategy in the implementation plan.
   - Present a short implementation plan covering `targetType`, stack, routes/pages, components, API mapping, state ownership, styling, comment strategy, and verification commands.
   - Wait for explicit user confirmation before editing source code.
   - Generate or update frontend code according to the second confirmed PRD, design source, selected code target, frontend standard, and API document.
   - Place generated frontend code in `code/`.
   - Verify with install/lint/build/dev server commands appropriate to the selected target type.
   - Ensure generated code includes module-level HTML structure comments and logic comments that explain key intent, data flow, and user interactions.
   - Ensure generated code files, PRD files, README files, and related configuration files are saved as UTF-8; do not treat outputs with garbled Chinese text as complete.

## Repo Grounding

- Search for `package.json`, source folders, bundler config, routing files, existing components, and style config.
- Read the original requirements before stage 1.
- Read the detailed PRD before stage 3.
- Read the second confirmed PRD, frontend standard, API document, and `references/code-targets.md` before stage 5.
- Use the existing codebase patterns first when the requested target type matches the existing app. Only scaffold a new project when no suitable frontend app exists.

## Interaction Rules

- Do not make the user repeat information that can be found in the workspace.
- Ask concise questions only for missing decisions that materially affect implementation.
- If multiple inputs are missing, ask for the minimum set needed for the current stage.
- Treat confirmation between stages as mandatory, but do not require confirmation before generating the stage 1 flowchart once the original requirements are available.
- Accept confirmations such as `确认`, `继续`, `下一步`, `可以`, `按这个执行`, or an explicit request to implement the proposed stage.
- If the user asks to skip confirmations, explain that this skill is intentionally gated and still provide the next stage plan for confirmation.
- If the user says to proceed despite missing design access in stage 5, implement a functional first pass and document that high-fidelity design matching is pending.
- If `targetType` is missing at stage 5, ask for `vue`, `react`, `vue-mp`, `react-mp`, or `native`; do not default silently.
- In stage 3, phrase PRD questions as implementation decisions with recommended defaults; do not ask vague open-ended questions when a reasonable default can be proposed.

## Output Expectations

- Stage 1 must produce a visual flowchart artifact and a short summary.
- Stage 2 must produce or update a detailed requirements document and a short summary.
- Stage 3 must produce a PRD refinement question list with recommended defaults and collect user confirmation.
- Stage 4 must produce or update a second confirmed requirements document and a short summary.
- Stage 5 must deliver actual frontend code, not only a plan, unless the user has not selected `targetType` or explicitly asks for planning.
- Source materials must be moved into `01原始材料/` with no root-level duplicate left behind; flowcharts in `02流程图/`; detailed PRDs in `03细化需求文档/`; second confirmed PRDs in `04二次确认需求文档/`; code in `code/`.
- Stage 5 must treat the second confirmed PRD as the only requirements baseline; do not fall back to the unconfirmed detailed PRD.
- All generated or updated Markdown, HTML, CSS, JS, JSON, and configuration files must use UTF-8 encoding; garbled Chinese content must be fixed before the stage is considered complete.
- Final stage response must include the selected `targetType`, dev URL when a server was started, verification results, key files changed, and known risks.
- Mention any unverified external dependencies, such as a backend server that was not running or a Figma file that could not be accessed.

## References

- `references/workflow.md`: detailed gated workflow and input collection.
- `references/code-targets.md`: target type rules for `vue`, `react`, `vue-mp`, `react-mp`, and `native`.
- `references/vue-vite-blueprint.md`: Vue/Vite/Vant implementation blueprint.
- `references/quality-checklist.md`: verification and final-response checklist.
