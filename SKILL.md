---
name: motion-art-direction
description: "动效美术指导：接一个视频/动效需求，定调性、节奏、动什么不动什么、镜头与转场语法，输出一份可执行的「动效语言」；先有方向再动手。用户说「动效美术指导」时用。"
metadata:
  version: "today.1"
  today:
    category: video
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Bash"
---

# motion-art-direction（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。本版脚本在 `scripts/`。

## 何时用 / 何时不用

- **用**：「帮我定这个视频的调性」「什么是该动的、什么别动」
- **用**：做品牌动效规范、给动画定规则
- **不用**：直接写代码渲染成片
- **不用**：照抄某个现成模板

## 怎么做

1. 问清：片子给谁看、多长、什么平台、情绪关键词、已有品牌资产。
2. 给「动效语言」：节奏（快/慢）、镜头运动、转场方式、该动/不该动的清单、字体与颜色动法。
3. 用 3 个具体镜头举例说明这条规则怎么落地。

- **成片自检**：出了渲染结果先 `scripts/contact-sheet.sh sheet.png 开头.png 中间.png 结尾.png` 拼关键帧一眼看构图/裁切，再 `scripts/probe-mp4.sh out.mp4 1080x1920 30` 核对分辨率/帧率/时长（帮不了就按脚本 usage 传参）。

## 规则

- 每个选择都要给理由（为什么快、为什么不动）。
- 宁可在 5 个维度上给明确取舍，不给一张大而全的清单。
