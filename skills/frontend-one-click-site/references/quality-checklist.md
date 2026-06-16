# Quality Checklist

## Before Editing

- Read PRD/requirements.
- Read API docs.
- Read frontend technical standard.
- Inspect existing app structure or confirm no app exists.
- Try to inspect design source; if blocked, record the reason.
- Read `references/code-targets.md` before Stage 3 code planning.
- Create or use the required archive folders: `01原始材料/`, `02流程图/`, `03细化需求文档/`, `code/`.
- Move source requirements, backend API docs, and frontend technical docs into `01原始材料/`.
- Confirm no duplicate original material files remain in the workspace root.

## Stage Gate Checklist

- Stage 1: generate the flowchart after the original requirements are available; do not wait for pre-confirmation.
- Stage 1 output: place flowchart artifacts in `02流程图/`.
- Stage 1 to Stage 2: ask for confirmation after the flowchart artifact is delivered.
- Stage 2: present the detailed PRD plan and wait for confirmation before writing the PRD.
- Stage 2 output: place detailed PRD artifacts in `03细化需求文档/`.
- Stage 2 to Stage 3: ask for confirmation after the detailed PRD is delivered.
- Stage 3: confirm or ask for `targetType` before presenting the implementation plan.
- Stage 3: if `targetType` is missing, ask the user to choose `vue`, `react`, `vue-mp`, or `react-mp` and do not edit code.
- Stage 3: present the frontend implementation plan with `targetType` and wait for confirmation before editing code.
- Stage 3 output: place generated frontend code in `code/` unless adapting an existing app in place with user approval.

## During Implementation

- Use existing repo conventions first when they match the selected target.
- Keep route/page config centralized.
- Keep requests out of display components.
- Keep raw API payloads out of page templates.
- Provide loading, empty, error, and success states.
- Ensure clickable elements have visible affordances.
- Avoid undocumented backend assumptions.
- Avoid broad unrelated refactors.

## Target Validation

- `vue`: verify Vue/Vite/Vant structure, Vue Router/Pinia wiring, PostCSS px-to-rem flow, and `npm run build`.
- `react`: verify React/Webpack structure, React Router wiring, selected state library, PostCSS loader flow, and no Vite config or Vite scripts.
- `vue-mp`: verify uni-app structure, `pages.json`, `manifest.json`, platform-safe `uni.*` APIs, and mini-program dev/build commands where available.
- `react-mp`: verify TaroJS structure, app/page config, platform-safe `Taro.*` APIs, and mini-program dev/build commands where available.

## Validation

Run the repo's actual commands:

- Install dependencies if needed.
- `npm run lint` or equivalent.
- `npm run build` or equivalent.
- Start the dev server when the app requires one.
- Check the local URL returns a successful response.
- Use browser verification when the tool is available.

## Final Response

Include:

- Selected `targetType` for Stage 3 code generation.
- Main outcome in one short paragraph.
- Local dev URL if started.
- Verification commands and results.
- Important files or directories changed.
- Known risks and follow-up needs.
- The current stage completed and the next stage that requires confirmation, unless stage 3 is complete.

Mention but do not force:

- Dependency audit fixes that require breaking upgrades.
- Design fidelity limitations caused by inaccessible Figma files.
- Backend integration limits when the backend is not running.
