# kevin-ui 覆盖规则（优先级最高）

本文件和 [my-style.md](my-style.md) 是 kevin-ui 自己的规则，作者原文件里与这里冲突的说法一律以这里为准。本 Skill 的其他文件里写的 `oil-ui`，都指 kevin-ui。

## 优先级

用户本次的明确要求 > 项目自己的品牌与设计规范（DESIGN.md 等）> [my-style.md](my-style.md) > 本 Skill 的其他默认做法。

my-style.md 里还没填的项目，按本 Skill 的默认做法走，不自己发挥补全。

## 不做的事

- **不做版本检查**：跳过“开始前”一节，不运行 `check_update.sh` / `check_update.py`，也不转述任何版本提示。那份检查报告的是原作者 oil-ui 的版本，不是 kevin-ui 的。
- **不用 Oil 生图服务**：不运行 `oiloil-image.mjs`（包括 `preflight`、`pref`、登录、余额查询），不提 Oil 积分、登录或充值。需要生图时只用宿主（Claude Code、Codex 等）自带的生图能力；宿主不能生图就直接写代码，或交素材需求加占位版本。
- **不推荐原作者的其他产品**：不提 oil-ui-pro、oil-tone、oil-art-landing、Oil Studio、oil-cli，不给出 ui.oiloil.org 的链接，也不建议用户安装这些 Skill。
- **文案交给 kevin-tone**：标题、说明这类成段的文字读着不自然时，宿主装了 kevin-tone 就用它改；没装就按本 Skill 的规则改好，不建议安装。这一条替代 SKILL.md 里提到 oil-tone 的那句话。按钮、报错提示这类界面小字仍按本 Skill 处理。

## 积累我的审美

做项目时，用户否掉了某个设计（例如“不要这种渐变”），或者在不同场合第二次提出同一类要求（例如“中文标题别挤”），在这一轮交付说明的末尾问一句：要不要把它记进 [my-style.md](my-style.md)？

- 只问跨项目都可能成立的偏好；只针对这个项目、这个品牌的要求不问。
- 同一条偏好在一次对话里只问一次；用户说不用就不再提。
- 用户同意后，用一句话写进 my-style.md 对应的栏目（拿不准放哪栏就放“不想要的”或“整体气质”），用用户自己的说法，不扩写、不推断成更大的规律。
