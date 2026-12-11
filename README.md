English · [中文](README.zh-CN.md)

# kevin-ui

A UI/UX design skill for AI coding agents (Claude Code, Codex and any `SKILL.md`-compatible agent): explore a design direction, compare options side by side when asked, build the interface, and review it against real-browser screenshots.

This is my personal edition. It keeps the full open-source workflow and adds a layer for my own taste and rules:

- [`references/overrides.md`](references/overrides.md): rules that take priority over everything else in the skill
- [`references/my-style.md`](references/my-style.md): my aesthetic preferences (work in progress)

## Install

```sh
npx skills add KevinLi2004628/171717Kevin-ui
```

Optional helpers: the comparison-page generator needs Python 3.10+; the screenshot and media scripts need Node.js 22+ and a local Chrome, Chromium or Edge.

## Credits

Based on [oil-oil/oil-ui](https://github.com/oil-oil/oil-ui) (MIT). The design workflow, references and scripts come from the original project; this edition removes the version check, the third-party image-credit service and product promotions, and adds the files above.

## License

[MIT](LICENSE)
