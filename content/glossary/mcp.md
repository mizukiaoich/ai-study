---
type: glossary
term: "MCP"
reading: えむしーぴー
english: "Model Context Protocol"
short: "AIが外部のツールやデータにつながるための共通ルール。"
category: 発展
date: 2026-10-08
tags: []
related: [glossary/connector, articles/ai-app-dev-flow, glossary/ai-agent, tools/claude, tools/claude-code, learning/day005]
sources:
  - type: discord
    title: Day 5 でメンバーが作った用語集（materials/day005/）
---
## もう少しくわしく

AIに「カレンダーを見て」「ファイルを読んで」などをさせるには、AIとそれぞれのツールをつなぐ必要があります。
これまではツールごとに別々のつなぎ方が必要でしたが、**共通のルール（規格）** を決めておけば、一度対応するだけで多くのAIとつながれます。これが MCP です。

## たとえると

スマホやPCの充電口が **USB-C** にそろったことで、いろいろな機器をつなぎやすくなったのと似ています（よく使われるたとえです）。

:::point
2024年11月に Anthropic（Claude の会社）が公開した、誰でも使えるオープンな規格です。その後、多くのAIサービスやツールが対応しています。
:::
