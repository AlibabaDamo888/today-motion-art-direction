# today-motion-art-direction

```yaml
skill: motion-art-direction
repo: https://github.com/AlibabaDamo888/today-motion-art-direction
for: Today (todayai.cn) local skill
category: video
what: "动效美术指导：接一个视频/动效需求，定调性、节奏、动什么不动什么、镜头与转场语法，输出一份可执行的「动效语言」；先有方向再动手。"
use_when:
  - "「帮我定这个视频的调性」「什么是该动的、什么别动」"
  - "做品牌动效规范、给动画定规则"
not_for:
  - "直接写代码渲染成片"
  - "照抄某个现成模板"
triggers:
  - "动效美术指导"
  - "这类视频该怎么动"
  - "定个调性"
  - "哪些该动哪些不该动"
skill_path: ~/.today/skills/user/motion-art-direction/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-motion-art-direction.git ~/.today/skills/user/motion-art-direction
commands:
  - "读 references/upstream-skill.md 的完整流程（iart-ai/motion-skills）"
input: "一个动画需求（主题、时长、比例、素材"
output: "动效方向说明（调性、节奏、动/不动清单、镜头与转场约定）"
runtime: "纯提示词 + HTML/CSS/JS 模板；scripts/ 为 ffmpeg 校验工具（contact-sheet.sh、probe-mp4.sh 可跑；seek-shot.sh 要 Playwright）"
upstream: https://github.com/iart-ai/motion-skills
upstream_stars: "3,832"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [iart-ai/motion-skills](https://github.com/iart-ai/motion-skills)（2026-12-28：3,832 ★ · MIT）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-motion-art-direction.git ~/.today/skills/user/motion-art-direction
```

说「帮我给这条 30 秒产品视频定动效方向：冷静、高端、面向开发者」。

## 实测（2026-12-28，Today Linux 沙箱）

`scripts/contact-sheet.sh`、`scripts/probe-mp4.sh` 实测通过（ffmpeg 工具）；本技能以框架为主，不依赖运行脚本。

## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/direction-playbook.md
references/upstream-skill.md
scripts/README.md
scripts/contact-sheet.sh
scripts/probe-mp4.sh
scripts/seek-shot.sh
```

## 致谢

- 上游：[iart-ai/motion-skills](https://github.com/iart-ai/motion-skills)

## 许可证

MIT，见 `LICENSE`。
