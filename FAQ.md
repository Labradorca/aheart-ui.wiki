# 常见问题

## 组件没有样式？

确认已加载所用包的 CSS。核心兼容入口使用 `aheart-ui/style.css`；AI 与 DND 各有独立样式。按需使用时按 [安装指南](https://labradorca.github.io/aheart-ui/guide/installation.html) 选择匹配版本的 CSS 入口。

## Wiki 和文档站看哪个？

Wiki 用于项目导航、版本概览与贡献入口。组件 API、主题和交互示例以 [文档站](https://labradorca.github.io/aheart-ui/) 为准；旧版本使用对应 tag 的源码和发布说明。

## AI 组件是否直接提供模型服务？

不提供。组件负责界面，应用负责模型后端、鉴权和业务逻辑。接入编码助手的 Skill 也不是模型服务。

## v1.x 完成是否等于 v2 完成？

不是。v1.x 兼容交付与 v2 破坏性架构调整分别管理，详见 [[版本与路线|Versions-and-Roadmap]]。

## 如何反馈问题？

到 [Issues](https://github.com/Labradorca/aheart-ui/issues) 提供版本、复现步骤和最小示例。不要在公开问题中附密钥、令牌或个人数据。
