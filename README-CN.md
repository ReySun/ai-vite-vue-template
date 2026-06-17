# vite-vue-template

简体中文 | [English](./README.md)

一个为 **AI 编程开发者** 直接使用的现代前端技术栈模板。

本模板采用最小化、现代化且自带最佳实践的配置，让你无需折腾工具链，专注于用 AI 辅助构建业务功能。

---

## 技术栈

| 类别       | 技术                                                                 |
| ---------- | -------------------------------------------------------------------- |
| 构建工具   | [Vite 8](https://vitejs.dev/)                                        |
| 前端框架   | [Vue 3](https://vuejs.org/)                                          |
| 状态管理   | [Pinia](https://pinia.vuejs.org/)                                    |
| 路由       | [Vue Router](https://router.vuejs.org/)                              |
| UI 组件库  | [daisyUI 5](https://daisyui.com/)                                    |
| CSS 框架   | [Tailwind CSS 4](https://tailwindcss.com/)                           |
| 开发语言   | [TypeScript 6](https://www.typescriptlang.org/)                      |
| 代码检查   | [oxlint](https://oxc-project.github.io/docs/guide/usage/linter.html) |
| 代码格式化 | [oxfmt](https://www.npmjs.com/package/oxfmt)（替代 Prettier）        |
| 测试       | [Vitest](https://vitest.dev/) + [Playwright](https://playwright.dev) |

---

## 项目级 Skill：daisyui

本项目在 `.claude/skills/daisyui/` 下内置了项目级 `daisyui` skill。

当 AI 生成 HTML、JSX 或 Vue 组件时，应优先引用该 skill，以确保正确使用 daisyUI 5 的类名、颜色规则和组件写法。

---

## 推荐 IDE 配置

- [VS Code](https://code.visualstudio.com/)
- [Vue - Official](https://marketplace.visualstudio.com/items?itemName=Vue.volar) 扩展（并禁用 Vetur）
- [OXC](https://marketplace.visualstudio.com/items?itemName=oxc.oxc-vscode) 扩展，用于代码检查与格式化

工作区已配置保存时自动使用 OXC 格式化。

---

## 项目初始化

```sh
pnpm install
```

### 启动开发服务器

```sh
pnpm dev
```

### 类型检查并构建生产版本

```sh
pnpm build
```

### 运行单元测试

```sh
pnpm test:unit
```

### 运行端到端测试

```sh
# 首次运行需安装浏览器
npx playwright install

# CI 环境下需先构建
pnpm build

# 运行端到端测试
pnpm test:e2e
pnpm test:e2e --project=chromium
pnpm test:e2e tests/example.spec.ts
pnpm test:e2e --debug
```

### 代码检查与格式化

```sh
pnpm lint      # 运行 oxlint + eslint
pnpm format    # 使用 oxfmt 格式化所有文件
```

---

## 给 AI 开发者的说明

- `src/components/showcase/DaisyuiCase.vue` 是用于展示 daisyUI 组件的临时示例页面。开始正式项目时，请删除 `src/components/showcase/` 目录，并替换 `App.vue` 中的引用。
- 代码格式化由 `oxfmt` 强制执行，配置见 `oxfmt.config.ts`。
- Tailwind CSS v4 完全通过 CSS 配置，参见 `src/global.css`。

---

## 许可证

[MIT](./LICENSE)
