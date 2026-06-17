# vite-vue-template

[简体中文](./README-CN.md) | English

A ready-to-use frontend tech stack template for **AI coding developers**.

This template is designed to be dropped directly into AI-assisted workflows, with a minimal, modern, and opinionated setup that lets you focus on building features instead of configuring tooling.

---

## Tech Stack

| Category         | Technology                                                           |
| ---------------- | -------------------------------------------------------------------- |
| Build Tool       | [Vite 8](https://vitejs.dev/)                                        |
| Framework        | [Vue 3](https://vuejs.org/)                                          |
| State Management | [Pinia](https://pinia.vuejs.org/)                                    |
| Routing          | [Vue Router](https://router.vuejs.org/)                              |
| UI Components    | [daisyUI 5](https://daisyui.com/)                                    |
| CSS Framework    | [Tailwind CSS 4](https://tailwindcss.com/)                           |
| Language         | [TypeScript 6](https://www.typescriptlang.org/)                      |
| Linting          | [oxlint](https://oxc-project.github.io/docs/guide/usage/linter.html) |
| Formatting       | [oxfmt](https://www.npmjs.com/package/oxfmt) (replaces Prettier)     |
| Testing          | [Vitest](https://vitest.dev/) + [Playwright](https://playwright.dev) |

---

## Project-Scoped Skill: daisyui

This project includes a project-scoped `daisyui` skill under `.claude/skills/daisyui/`.

When generating HTML or JSX/Vue components, AI agents should reference this skill to ensure correct usage of daisyUI 5 class names, color rules, and component patterns.

---

## Recommended IDE Setup

- [VS Code](https://code.visualstudio.com/)
- [Vue - Official](https://marketplace.visualstudio.com/items?itemName=Vue.volar) extension (and disable Vetur)
- [OXC](https://marketplace.visualstudio.com/items?itemName=oxc.oxc-vscode) extension for linting and formatting

VSCode workspace settings are pre-configured for format-on-save using the OXC formatter.

---

## Project Setup

```sh
pnpm install
```

### Start Development Server

```sh
pnpm dev
```

### Type-Check and Build for Production

```sh
pnpm build
```

### Run Unit Tests

```sh
pnpm test:unit
```

### Run End-to-End Tests

```sh
# Install browsers for the first run
npx playwright install

# Build first when running on CI
pnpm build

# Run end-to-end tests
pnpm test:e2e
pnpm test:e2e --project=chromium
pnpm test:e2e tests/example.spec.ts
pnpm test:e2e --debug
```

### Lint and Format

```sh
pnpm lint      # Run oxlint + eslint
pnpm format    # Format all files with oxfmt
```

---

## Notes for AI Developers

- The `src/components/showcase/DaisyuiCase.vue` file is a temporary demo page showcasing daisyUI components. Remove `src/components/showcase/` and replace the usage in `App.vue` when starting a real project.
- Formatting is enforced by `oxfmt` with the config in `oxfmt.config.ts`.
- Tailwind CSS v4 is configured entirely through CSS. See `src/global.css`.

---

## License

[MIT](./LICENSE)
