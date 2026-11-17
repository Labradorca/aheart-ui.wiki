# AI 接入

## 让 Codex 使用 Aheart UI

在你的 Vue 项目根目录运行以下命令，需要 Node.js 22.20 或更新版本：

```sh
npx skills add https://labradorca.github.io/aheart-ui/ai/aheart-ui/SKILL.md --skill aheart-ui -a codex
```

用 Codex 打开同一个项目，在对话中调用：

```text
$aheart-ui 帮我用当前安装的组件版本实现可筛选、可分页的用户列表
```

安装方式、版本约束和更多示例见 [AI 接入指南](https://labradorca.github.io/aheart-ui/guide/ai-integration.html)。

## 在产品中使用 AI 组件

`@aheart-ui/ai` 提供界面组件，与给编码助手安装 Skill 是不同用途。组件不绑定具体模型 SDK；真实模型请求、鉴权和业务处理需要由应用接入。模型密钥应留在服务端。

查看 [AI 组件文档](https://labradorca.github.io/aheart-ui/components/ai.html) 与 [Agent Workbench](https://labradorca.github.io/aheart-ui/components/ai-agent-workbench.html)。
