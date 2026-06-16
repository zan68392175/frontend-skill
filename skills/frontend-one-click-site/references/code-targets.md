# Code Targets

Stage 3 must select a `targetType` before any code is generated. The valid values are:

- `vue`
- `react`
- `vue-mp`
- `react-mp`

If the user has not selected a target, ask them to choose one of these four values and stop before editing code. Do not infer or silently default to Vue.

## Required Stage 3 Plan Field

Every Stage 3 implementation plan must include:

```text
targetType: vue | react | vue-mp | react-mp
```

The plan must also restate the matched standard, scaffold strategy, output root, and verification commands.

## `vue`: Vue Web App

Use when the user wants a standard Web frontend implemented with Vue.

- Standard source: workspace `前端开发文档.md` when present.
- Blueprint source: `references/vue-vite-blueprint.md`.
- Scaffold strategy: Vite + Vue 3 + Vue Router + Pinia + Vant + PostCSS.
- Output root: `code/`.
- Recommended directories: `src/pages/pc/`, `src/pages/mobile/`, `src/components/common/`, `src/services/`, `src/hooks/`, `src/router/`, `src/stores/`, `src/utils/`.
- API rule: keep requests in `services/` and normalize raw responses through adapters.
- Styling rule: follow the Vue frontend standard, including PostCSS px-to-rem conversion and PC/mobile layout rules.
- Verification: dependency install, `npm run lint`, `npm run build`, and dev server smoke check when available.

## `react`: React Web App

Use when the user wants a standard Web frontend implemented with React.

- Standard source: workspace `React前端开发规范.md`.
- Build tool: Webpack. Do not use Vite for this target.
- Scaffold strategy: React + Webpack + React Router + Zustand or Redux Toolkit + optional TanStack Query + Ant Design or Ant Design Mobile + PostCSS.
- Output root: `code/`.
- Recommended directories: `src/pages/pc/`, `src/pages/mobile/`, `src/components/common/`, `src/services/`, `src/hooks/`, `src/router/`, `src/store/`, `src/utils/`.
- API rule: keep browser requests in `services/`; use business hooks for page orchestration and data state.
- Styling rule: follow the React frontend standard, including Webpack `postcss-loader` and px-to-rem conversion.
- Verification: dependency install, `npm run lint`, `npm run build`, and dev server smoke check when available.
- Guardrail: generated files should not include `vite.config.*`, Vite scripts, or Vite-only environment access.

## `vue-mp`: uni-app Mini Program

Use when the user wants a mini-program frontend implemented with Vue syntax.

- Standard source: user-provided mini-program requirements plus relevant frontend technical constraints.
- Scaffold strategy: uni-app + Vue, targeting mini-program output such as WeChat Mini Program.
- Output root: `code/`.
- Recommended directories: `pages/`, `components/`, `services/`, `utils/`, `static/`, plus `pages.json`, `manifest.json`, `App.vue`, and `main.js` or `main.ts`.
- Routing rule: define pages and navigation in `pages.json`; use `uni.navigateTo`, `uni.redirectTo`, and related platform APIs.
- API rule: use `uni.request`, `uni.downloadFile`, `uni.previewImage`, and platform-safe storage APIs instead of browser-only APIs.
- Lifecycle rule: use uni-app page and component lifecycle conventions; avoid direct DOM assumptions.
- Verification: dependency install, `npm run dev:mp-weixin` or project-equivalent development command, and `npm run build:mp-weixin` or project-equivalent build command.
- Guardrail: do not generate Web-only router, DOM APIs, or browser download code for mini-program-only flows.

## `react-mp`: TaroJS Mini Program

Use when the user wants a mini-program frontend implemented with React syntax.

- Standard source: user-provided mini-program requirements plus relevant frontend technical constraints.
- Scaffold strategy: TaroJS + React, targeting mini-program output such as WeChat Mini Program.
- Output root: `code/`.
- Recommended directories: `src/pages/`, `src/components/`, `src/services/`, `src/hooks/`, `src/utils/`, `src/store/`, plus `src/app.config.js` or `src/app.config.ts`.
- Routing rule: define pages in Taro app/page config; navigate with `Taro.navigateTo`, `Taro.redirectTo`, and related APIs.
- API rule: use `Taro.request`, `Taro.downloadFile`, `Taro.previewImage`, and platform-safe APIs instead of browser-only APIs.
- Lifecycle rule: use Taro page lifecycle and React hooks compatible with the target platform.
- Verification: dependency install, `npm run dev:weapp` or project-equivalent development command, and `npm run build:weapp` or project-equivalent build command.
- Guardrail: do not generate Vite/Webpack-only Web app files unless the selected Taro template requires its own config internally.

## Ambiguity Handling

- If the user says "Web" but not Vue or React, ask them to choose `vue` or `react`.
- If the user says "小程序" but not framework, ask them to choose `vue-mp` or `react-mp`.
- If the repository already contains a framework but the user chooses a different `targetType`, create the selected target in `code/` unless they explicitly ask to migrate the existing app.
- If a standard document is missing, continue only after noting the missing source and using the target strategy in this file as the fallback.
