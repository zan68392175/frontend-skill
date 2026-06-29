# Quality Checklist

## Before Editing

- Read PRD/requirements.
- Read API docs.
- Read frontend technical standard.
- Inspect existing app structure or confirm no app exists.
- Try to inspect design source; if blocked, record the reason.
- Read `references/code-targets.md` before Stage 5 code planning.
- Create or use the required archive folders: `01原始材料/`, `02流程图/`, `03细化需求文档/`, `04二次确认需求文档/`, `code/`.
- Move source requirements, backend API docs, and frontend technical docs into `01原始材料/`.
- Confirm no duplicate original material files remain in the workspace root.
- Confirm generated and updated files are intended to use UTF-8 before writing stage outputs.

## Stage Gate Checklist

- Stage 1: generate the flowchart after the original requirements are available; do not wait for pre-confirmation.
- Stage 1 output: place flowchart artifacts in `02流程图/`.
- Stage 1 to Stage 2: ask for confirmation after the flowchart artifact is delivered.
- Stage 2: present the detailed PRD plan and wait for confirmation before writing the PRD.
- Stage 2 output: place detailed PRD artifacts in `03细化需求文档/`.
- Stage 2 to Stage 3: ask for confirmation after the detailed PRD is delivered.
- Stage 3: generate a numbered PRD refinement question list with recommended defaults.
- Stage 3: require user confirmation or revision for each implementation-relevant question.
- Stage 4: generate the second confirmed PRD from the detailed PRD plus confirmed answers.
- Stage 4 output: place second confirmed PRD artifacts in `04二次确认需求文档/`.
- Stage 4 to Stage 5: ask for confirmation after the second confirmed PRD is delivered.
- Stage 5: confirm or ask for `targetType` before presenting the implementation plan.
- Stage 5: if `targetType` is missing, ask the user to choose `vue`, `react`, `vue-mp`, `react-mp`, or `native` and do not edit code.
- Stage 5: present the frontend implementation plan with `targetType` and required comment strategy, then wait for confirmation before editing code.
- Stage 5 output: place generated frontend code in `code/` unless adapting an existing app in place with user approval.
- Stage 2, Stage 4, and Stage 5 outputs must pass UTF-8 readability checks before the stage is considered complete.

## During Implementation

- Use existing repo conventions first when they match the selected target.
- Keep route/page config centralized where the selected target supports that pattern.
- Keep requests out of display components.
- Keep raw API payloads out of page templates.
- Provide loading, empty, error, and success states where the target and scope call for them.
- Ensure clickable elements have visible affordances.
- Avoid undocumented backend assumptions.
- Avoid broad unrelated refactors.
- Add module-level HTML or template comments for the main page sections.
- Add short logic comments for initialization, data requests, state switching, and core user actions when those flows are not self-evident.
- Ensure new or updated Markdown, HTML, CSS, JS, JSON, and config files are saved as UTF-8.
- Ensure Chinese titles, text, comments, and directory names do not contain garbled or unreadable characters.

## Target Validation

- `vue`: verify Vue/Vite/Vant structure, Vue Router/Pinia wiring, PostCSS px-to-rem flow, template comments, logic comments, and `npm run build`.
- `react`: verify React/Webpack structure, React Router wiring, selected state library, PostCSS loader flow, JSX comments, logic comments, and no Vite config or Vite scripts.
- `vue-mp`: verify uni-app structure, `pages.json`, `manifest.json`, platform-safe `uni.*` APIs, page comments, logic comments, and mini-program dev/build commands where available.
- `react-mp`: verify TaroJS structure, app/page config, platform-safe `Taro.*` APIs, JSX comments, logic comments, and mini-program dev/build commands where available.
- `native`: verify `index.html` and related static-site structure, `css/`, `js/`, `images/`, relative resource paths, HTML module comments, logic comments, and browser smoke checks.
- All targets: verify generated files are UTF-8 and Chinese content is readable without replacement characters or乱码.

## Validation

Run the repo's actual commands:

- Install dependencies if needed.
- `npm run lint` or equivalent when the selected target provides it.
- `npm run build` or equivalent when the selected target provides it.
- Start the dev server or preview server when the app requires one.
- Check the local URL returns a successful response when a local server is used.
- Use browser verification when the tool is available.
- Check representative generated documents and code files for UTF-8 readability when they contain Chinese text.

## Final Response

Include:

- Selected `targetType` for Stage 5 code generation.
- Main outcome in one short paragraph.
- Local dev URL if started.
- Verification commands and results.
- UTF-8 and Chinese readability check results.
- Important files or directories changed.
- Known risks and follow-up needs.
- The current stage completed and the next stage that requires confirmation, unless Stage 5 is complete.

Mention but do not force:

- Dependency audit fixes that require breaking upgrades.
- Design fidelity limitations caused by inaccessible Figma files.
- Backend integration limits when the backend is not running.
