---
type: glossary
term: コネクター
reading: こねくたー
english: Connector
short: AIを、メール・カレンダー・ネットショップなどの外部サービスにつなぐための「接続口」。
category: 活用・応用
date: 2026-11-30
tags: [AIエージェント, 連携]
related: [glossary/mcp, glossary/api, glossary/least-privilege, articles/combining-ai, tools/muse, learning/day010]
sources:
  - type: discord
    title: Day 10 の資料「Meta AI『Muse』解説ガイド」
---

## もう少しくわしく

AIは、そのままでは自分のメールや予定、使っているサービスの中身を見られません。
**コネクター** で外部サービスとつなぐと、AIがそのサービスの情報を見たり、許可された操作をしたりできるようになります。

## 例

| AI | コネクターでつなぐ先の例 |
| --- | --- |
| [Muse](/tools/muse/) | Gmail、Google カレンダー、Instagram、マネーフォワード ME など |
| [Claude](/tools/claude/) や [ChatGPT](/tools/chatgpt/) | Google ドライブ、メール、カレンダーなど（サービスによる） |

:::point
- コネクターの多くは、[API](/glossary/api/) や [MCP](/glossary/mcp/) といったしくみを使って作られています。
- **つないだだけで何でもできるわけではありません。** 「見るだけ」の連携もあります（例：マネーフォワード ME と Muse の連携は、売買や振込はできません）。
:::

:::warning[つなぐ前に]
- 本当に必要なサービスだけをつなぐ（[最小権限](/glossary/least-privilege/)）
- どんな権限（見る／送る／買う）をあたえるか確認する
- 使わなくなった連携は解除する
:::
