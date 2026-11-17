# 开发与贡献

## 本地开发

```sh
git clone https://github.com/Labradorca/aheart-ui.git
cd aheart-ui
corepack pnpm install
corepack pnpm dev
```

仓库使用 pnpm workspace；包管理器版本以 `package.json` 的 `packageManager` 为准。开发端口以终端输出为准。

| 目录 | 内容 |
| --- | --- |
| `packages/components` | 核心组件 |
| `packages/dnd` | 拖拽组件 |
| `packages/ai` | AI 产品组件 |
| `docs` | VitePress 文档与示例 |
| `e2e` | Playwright 端到端用例 |
| `scripts` | 发布、类型及生成产物检查 |

## 常用检查

```sh
corepack pnpm test
corepack pnpm typecheck
corepack pnpm build
corepack pnpm docs:build
```

涉及交互时运行相应 E2E；发布完整检查使用 `corepack pnpm release:check`，环境与详细流程见 [发布指南](https://labradorca.github.io/aheart-ui/guide/releasing.html)。

## 提交问题和修改

在 [Issues](https://github.com/Labradorca/aheart-ui/issues) 中提供包版本、Vue 版本、浏览器、复现步骤、预期与实际表现，尽可能附最小复现。PR 说明改动目的、影响范围和实际完成的验证；公开 API 变化同步更新文档。

安全问题遵循仓库 [安全政策](https://github.com/Labradorca/aheart-ui/blob/master/SECURITY.md)。
