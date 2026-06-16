# Frontend One Click Site Workflow

This workflow is intentionally staged. Stage 1 generates the flowchart immediately after the original requirements are available. Do not move from stage 1 to stage 2 or from stage 2 to stage 3 without explicit user confirmation.

## Stage Gate Rule

For stage 1:

1. Discover local facts first.
2. Archive source materials.
3. Generate the flowchart artifact.
4. Summarize the artifact and ask for confirmation before stage 2.

For stage 2:

1. Discover local facts first.
2. Present a concise PRD plan.
3. Wait for explicit user confirmation.
4. Produce the detailed PRD.
5. Summarize the result and ask for confirmation before stage 3.

For stage 3:

1. Discover local facts first.
2. Read `references/code-targets.md`.
3. Determine `targetType`.
4. If `targetType` is missing, ask the user to choose `vue`, `react`, `vue-mp`, or `react-mp` and stop.
5. Present a concise frontend implementation plan that includes `targetType`.
6. Wait for explicit user confirmation.
7. Produce the frontend code in `code/`.
8. Verify and summarize the result.

Accept confirmations such as:

- `确认`
- `继续`
- `下一步`
- `可以`
- `按这个执行`
- `PLEASE IMPLEMENT THIS PLAN`

If the user changes the stage plan, update the plan and ask for confirmation again.

## Archive Structure

Create and use these folders in the workspace root:

```text
01原始材料/
02流程图/
03细化需求文档/
code/
```

Folder rules:

- `01原始材料/`: move user-provided source requirements, backend API docs, and frontend technical docs here. Root-level duplicates of original material files must not remain.
- `02流程图/`: place generated flowchart files here, such as Mermaid Markdown, PNG exports, or notes linking to FigJam/Figma diagrams.
- `03细化需求文档/`: place generated detailed PRD files here.
- `code/`: place generated frontend source code here. If an existing frontend app already lives elsewhere, ask before relocating; otherwise update in place and note the exception.

Use a real move/rename operation for source materials. Only copy instead of moving when the source is outside the writable workspace or moving would break an existing app/config; explain that exception explicitly.

## Input Collection

Start by discovering local facts:

- List workspace files with `rg --files`.
- Look for original requirements docs, detailed PRDs, frontend technical docs, API docs, screenshots, package manifests, and source folders.
- Read candidate docs before asking the user for paths.

Ask only for inputs missing for the current stage:

- Stage 1 needs the original requirements document.
- Stage 2 needs the confirmed flowchart and source requirements.
- Stage 3 needs the confirmed detailed PRD, design source if available, frontend technical standard, backend API doc, and `targetType`.

If design input is provided:

- Prefer node-specific Figma URLs or screenshots for code generation.
- If only a Figma file URL is provided, inspect metadata to locate page/frame candidates if the Figma tool is available.
- If Figma access fails due to permissions or rate limits, continue only after telling the user visual fidelity will be approximate.

## Stage 1: Flowchart From Original Requirements

Goal: turn the original requirements into a visual process artifact.

Generate this artifact without asking for pre-confirmation once the original requirements document is available.

Before generation, silently decide:

- Source document path or source text.
- Diagram scope, such as core user flow, page flow, or role/process flow.
- Output format, such as Mermaid Markdown, FigJam/Figma diagram, PNG image, or both.
- Expected output path or link under `02流程图/`.

Source material handling:

- Create `01原始材料/` if missing.
- Move the original requirements document into `01原始材料/`.
- If an API doc is already present and clearly related, move it into `01原始材料/` as well.
- If a frontend technical document is already present and clearly related, move it into `01原始材料/` as well.
- After moving, use the archived paths as the canonical source paths for all later stages.
- Do not keep duplicate original material files in the workspace root.

Recommended defaults:

- Use Mermaid when a local Markdown artifact is enough.
- Use FigJam/Figma diagram when the user asks for a visual board or editable diagram.
- Use one overall diagram with clear sections when the requirements describe multiple pages in one product flow.
- Keep a local Markdown artifact in `02流程图/` even if an external FigJam/Figma link is produced, so the workspace remains self-contained.

After generation:

- Provide the artifact link or file path.
- Summarize the main flow.
- Ask the user to confirm before creating the detailed PRD.

Do not create the detailed PRD in the same stage unless the user has already confirmed moving to stage 2.

## Stage 2: Detailed Requirements Document

Goal: expand the confirmed flowchart into an implementable PRD.

Before writing, present a plan with:

- Source documents and flowchart artifact.
- Target audience, usually product, frontend, backend, and QA.
- Document outline.
- Output file path under `03细化需求文档/`.
- Scope boundaries and any assumptions.

The PRD should cover:

- Project goal and scope.
- User flow and page relationships.
- Page modules and field requirements.
- Interactions and navigation.
- Loading, empty, error, image failure, and action feedback states.
- Non-functional requirements.
- Acceptance criteria.

After generation:

- Provide the file path.
- Summarize what changed.
- Ask the user to confirm before generating frontend code.

Do not create frontend source code in the same stage unless the user has already confirmed moving to stage 3.

## Stage 3: Frontend Code Generation

Goal: generate or update frontend code from the confirmed detailed PRD, design source, technical standard, API document, and selected code target.

Before coding, inspect:

- Existing `package.json`, source folders, bundler config, routing files, components, stores, and style config.
- Detailed PRD.
- Frontend technical standard.
- Backend API document.
- `references/code-targets.md`.
- Design source, if accessible.

Determine `targetType`:

- Valid values are `vue`, `react`, `vue-mp`, and `react-mp`.
- If the user has already specified a valid value, use it and restate it in the implementation plan.
- If the value is missing or ambiguous, ask the user to choose one of the four values and do not enter code generation.
- Do not silently default to Vue/Vite when no target is selected.

Then present an implementation plan with:

- `targetType`.
- Target stack and whether it reuses or scaffolds the app.
- Code output root, defaulting to `code/`.
- Pages and routes.
- Component boundaries.
- API mapping and data adapters.
- State ownership.
- Styling and responsive strategy.
- Verification commands for the selected target.

Default choices after `targetType` is known:

- Use the repo's existing stack only when it matches the selected target.
- If no matching app exists, create the generated frontend app inside `code/`.
- Use hash routing for Web targets unless the repo already uses another route mode.
- Use environment variables for API base URL.
- Use adapters so pages do not depend directly on raw API response shapes.

Implement in this order:

1. Project config and app entry.
2. Router/pages, store, styles, and utilities.
3. API services and response adapters.
4. Shared components.
5. Page logic files or hooks.
6. Page templates and scoped/module styles.
7. Verification fixes.

Keep edits scoped:

- Do not implement backend/admin features unless requested.
- Do not assume undocumented API fields.
- Do not force destructive dependency upgrades.
- Preserve unrelated user files.

## Verification And Finalization

Run the actual project commands for the selected target:

- Dependency install if needed.
- Lint.
- Build.
- Dev server startup when applicable.
- HTTP/browser smoke check when possible.

Final response should state:

- Selected `targetType`.
- What was generated.
- Where the main files are.
- Which checks passed.
- Dev server URL, if started.
- Risks: unavailable design source, backend not running, dependency audit warnings, approximate visual fidelity.
