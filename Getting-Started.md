# 快速开始

在 Vue 3 项目中安装：

```sh
pnpm add aheart-ui vue
```

在应用入口注册并引入样式：

```ts
import { createApp } from 'vue'
import AheartUI from 'aheart-ui'
import 'aheart-ui/style.css'
import App from './App.vue'

createApp(App).use(AheartUI).mount('#app')
```

这是兼容的全量入口。需要按需组件、独立 CSS 或自动导入时，按 [安装指南](https://labradorca.github.io/aheart-ui/guide/installation.html) 和 [M3 迁移指南](https://labradorca.github.io/aheart-ui/guide/m3-migration.html) 选择对应入口，不要混用其他版本的路径。

## AI 与拖拽

按需安装领域包：

```sh
pnpm add @aheart-ui/ai @aheart-ui/dnd
```

使用对应领域包时加载其样式：

```ts
import '@aheart-ui/dnd/style.css'
import '@aheart-ui/ai/style.css'
```

- [使用指南](https://labradorca.github.io/aheart-ui/guide/usage.html)
- [主题 Token](https://labradorca.github.io/aheart-ui/guide/theme.html)
- [组件总览与示例](https://labradorca.github.io/aheart-ui/components/overview.html)
