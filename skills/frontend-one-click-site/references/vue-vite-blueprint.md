# Vue Vite Blueprint

Use this blueprint when building a Vue/Vite frontend, especially for dual PC/mobile delivery with Vant UI and PostCSS px-to-rem conversion.

## Recommended Stack

- Vite
- Vue 3
- Vue Router
- Pinia
- Vant UI
- PostCSS
- ESLint

Use UnoCSS only if the repo already uses it or it improves readability.

## Suggested Structure

```text
src/
  main.js
  App.vue
  router/
    index.js
  stores/
    app.js
  services/
    http.js
    feature.js
  helpers/
    feature-adapter.js
  hooks/
    useFeatureList.js
    useFeatureDetail.js
  utils/
    device.js
    rem.js
  constants/
  components/
    common/
    pc/
    mobile/
  pages/
    pc/
      feature-list/
        index.vue
        index.js
    mobile/
      feature-list/
        index.vue
        index.js
```

## Routing

- Use `createWebHashHistory()` by default.
- Root route may redirect by device type.
- Centralize route names, titles, device metadata, and page imports.
- Use router navigation for page jumps; avoid manual URL concatenation in components.

## API Layer

Create:

- `services/http.js`: base URL, query serialization, JSON parsing, error parsing.
- Feature services: named functions for each API.
- Adapters: raw API payload to view models.

Adapters should tolerate common wrappers when API docs are brief:

- Direct arrays.
- `{ data }`.
- `{ items }`, `{ list }`, or domain-specific list keys.
- `{ total }` or `{ count }`.

Do not send query fields not documented by the API.

## State

Use Pinia for:

- Device type.
- Global app config.
- Auth/user/global state when present.

Keep page-local state in hooks or page logic files:

- Search/filter form state.
- List/detail data.
- Loading/error/empty states.
- Current download/action state.

## Component Boundaries

Parent page or hook owns:

- API requests.
- Data adaptation.
- Loading/empty/error decisions.
- Navigation and cross-component coordination.

Child components own:

- Pure display.
- Local image fallback state.
- Emitting `select`, `change`, `download`, `retry`, `reset`, `close`.

## Required UI States

Every list/detail/action surface should cover:

- Loading.
- Empty.
- Error with retry.
- Success.
- Image load failure.
- Action in progress.
- Action failure with retry or clear message.

## Styling

- Prefer semantic class names.
- Use scoped styles for pages/components.
- Keep global variables in a global style file.
- If px-to-rem is required, author in `px` and configure PostCSS; do not manually mix `px` and `rem`.
- For PC/mobile dual-end work, split pages/components when layout differs materially.
- Check horizontal overflow on desktop and mobile.

## Design Fidelity

When design data is available:

- Extract colors, spacing, typography, radii, shadows, imagery, and component states.
- Use real assets from Figma or provided files when they are inspectable.

When design data is unavailable:

- Build a functional first pass aligned to the PRD and domain.
- State that high-fidelity design polish is pending design access.
