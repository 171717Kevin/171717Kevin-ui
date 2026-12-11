[English](README.md) · 中文

# kevin-ui

给 AI 编程 Agent（Claude Code、Codex 及任何兼容 `SKILL.md` 的 Agent）用的 UI/UX 设计 Skill：先定设计方向，需要时把几个方案放在一起对比，做出界面，再用真实浏览器截图检查和打磨。

这是我的个人版本。它保留了开源版的完整流程，另外加了一层我自己的审美和规则：

- [`references/overrides.md`](references/overrides.md)：覆盖规则，优先级高于 Skill 里的其他内容
- [`references/my-style.md`](references/my-style.md)：我的审美偏好（持续填写中）

## 安装

```sh
npx skills add KevinLi2004628/171717Kevin-ui
```

可选的辅助功能：生成方案对比页需要 Python 3.10+；截图和素材脚本需要 Node.js 22+，以及本机的 Chrome、Chromium 或 Edge。

## 致谢

基于 [oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)（MIT 协议）修改。设计流程、参考文档和脚本来自原项目；本版本去掉了版本检查、第三方生图积分服务和产品推广，并加入了上面两个文件。

## 协议

[MIT](LICENSE)
