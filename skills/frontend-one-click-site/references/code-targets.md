# Code Targets

Stage 5 must select a `targetType` before any code is generated. The valid values are:

- `vue`
- `react`
- `vue-mp`
- `react-mp`
- `native`

If the user has not selected a target, ask them to choose one of these five values and stop before editing code. Do not infer or silently default to Vue.

## Required Stage 5 Plan Field

Every Stage 5 implementation plan must include:

```text
targetType: vue | react | vue-mp | react-mp | native
```

The plan must also restate the matched standard, scaffold strategy, output root, verification commands, required comment strategy, and UTF-8 encoding expectations.

## `vue`: Vue Web App

Use when the user wants a standard Web frontend implemented with Vue.

- Standard source: workspace `前端开发文档.md` when present.
- Blueprint source: `references/vue-vite-blueprint.md`.
- Scaffold strategy: Vite + Vue 3 + Vue Router + Pinia + Vant + PostCSS.
- Output root: `code/`.
- Recommended directories: `src/pages/pc/`, `src/pages/mobile/`, `src/components/common/`, `src/services/`, `src/hooks/`, `src/router/`, `src/stores/`.
- API rule: keep requests in `services/` and normalize raw responses through adapters.
- Styling rule: follow the Vue frontend standard, including PostCSS px-to-rem conversion and PC/mobile layout rules.
- Comment rule: add module comments in templates and intent comments in page logic or hooks.
- Encoding rule: save Vue source files, styles, Markdown, and config files as UTF-8 and ensure Chinese comments render normally.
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
- Comment rule: add JSX module comments and explain key page orchestration or hook behavior with short comments.
- Encoding rule: save React source files, styles, Markdown, and config files as UTF-8 and ensure Chinese comments render normally.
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
- Comment rule: annotate page sections in templates and explain cross-page flow, request logic, and platform-specific behavior in scripts.
- Encoding rule: save uni-app page files, configuration files, Markdown, and comments as UTF-8 and ensure Chinese content renders normally.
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
- Comment rule: annotate JSX sections and describe lifecycle, request, and platform interaction intent where non-obvious.
- Encoding rule: save Taro source files, configuration files, Markdown, and comments as UTF-8 and ensure Chinese content renders normally.
- Verification: dependency install, `npm run dev:weapp` or project-equivalent development command, and `npm run build:weapp` or project-equivalent build command.
- Guardrail: do not generate Vite/Webpack-only Web app files unless the selected Taro template requires its own config internally.

## `native`: Native Static Site

Use when the user wants a static-site enhanced Web frontend implemented with native HTML, CSS, and JavaScript.

- Standard source: workspace `前端原生开发规范.md`.
- Scaffold strategy: static site structure centered on `index.html`, optional `404.html`, `css/`, `js/`, and `images/`.
- Output root: `code/`.
- Recommended directories: `index.html`, `404.html`, `css/`, `js/`, `images/`.
- Library rule: allow independent libraries such as `jQuery`, `Swiper`, animation libraries, or lightweight `Vue` only when they have a clear purpose.
- Architecture rule: do not default to Vite, Webpack, Vue Router, React Router, Pinia, or other SPA infrastructure.
- Styling rule: follow the native frontend standard, including rem adaptation, public/page style separation, and relative asset paths.
- Comment rule: add clear HTML module comments for page sections and logic comments for initialization, event binding, preloading, and user interaction handling.
- Encoding rule: `index.html` must declare `meta charset="utf-8"`, and HTML, CSS, JS, Markdown, and resource documentation files must be saved as UTF-8.
- Verification: static file structure check, resource path check, browser smoke check, and any project-specific preview command if one exists.

## Ambiguity Handling

- If the user says "Web" but not Vue, React, or native, ask them to choose `vue`, `react`, or `native`.
- If the user says "小程序" but not framework, ask them to choose `vue-mp` or `react-mp`.
- If the repository already contains a framework but the user chooses a different `targetType`, create the selected target in `code/` unless they explicitly ask to migrate the existing app.
- If a standard document is missing, continue only after noting the missing source and using the target strategy in this file as the fallback.
