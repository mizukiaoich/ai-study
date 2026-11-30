---
type: news
title: Meta のAIエージェント「Muse」が日本で提供開始／共有機能は一時停止
date: 2026-10-23
summary: 10月23日に Muse が日本で使えるようになった。一方、会話の共有リンクが第三者に見つけられる問題が報道され、Meta は共有機能を一時停止した。
tools: [muse]
impact: 日本語で試せる「作業するAI」が増えた。使うなら、共有機能や個人情報の扱いに注意。
tags: [Muse, Meta, AIエージェント, プライバシー]
related: [articles/personal-ai-agents, learning/day009, learning/day010]
sources:
  - type: official
    title: Meta「Muse」日本での提供開始
    url: https://about.fb.com/ja/news/2026/10/muse-personal-ai-agent-launches-in-japan/
  - type: other
    title: Unite.AI：Meta、Muse の会話共有を一時停止
    url: https://www.unite.ai/meta-suspends-muse-chat-sharing-after-researchers-find-links-in-public-dns/
  - type: other
    title: The Next Web：Meta が Muse の共有を再開
    url: https://thenextweb.com/news/meta-muse-sharing-back-on-dns-leak
  - type: official
    title: マネーフォワード「『マネーフォワード ME』、Muse と連携開始」
    url: https://corp.moneyforward.com/news/release/service/20261026-mf-press-2/
  - type: other
    title: Benzinga：約6,800件の会話が見つかった件
    url: https://www.benzinga.com/markets/tech/26/10/62485859/meta-muse-ai-chat-privacy-flaw
---

## 何が変わった？

:::official[Meta の発表より]
- 2026年10月23日、Meta のパーソナルAIエージェント「**Muse**」の日本での提供が始まりました（北米以外では初めて）。
- iOS・Android のアプリと Web（muse.ai）で使えて、基本機能の多くは無料です。
- 国内サービスでは、メルカリ・マネーフォワード ME・チケットぴあとの連携を **進めている** としています（すぐに使えるとは書かれていません）。
:::

## 同じころ報道された問題

:::warning[共有リンクの問題（2026年10月の報道）]
会話を共有したときに作られるアドレスが、インターネットの公開記録（DNS）から見つけられる作りになっていました。セキュリティ会社が約6,800件の共有リンクを見つけ、仕事の資料や融資の申し込みなどが見られる例を確認したと報じられています。
Meta は「報告を確認し、リンクの見つけられ方の変更を検討する間、この機能を停止した」としています。
:::

## 私たちへの影響

- 日本語で試せる「作業するAI」が増えました。くわしくは [MetaのAIエージェント「Muse」とは？](/articles/personal-ai-agents/)
- 使うときは、**会話の共有に個人情報や仕事の情報を入れない**、AIにあたえる権限を最小限にする、などに注意しましょう。

## その後（2026年11月30日追記）

- **共有機能の再開**：Meta によると、問題は成果物（アーティファクト）のリンクの作りにあり、修正したうえで10月22日ごろに共有を再開しました。古いリンクは開けなくなり、送った人に新しいリンクを頼むよう表示されます。（Meta の説明で、修正を第三者が確認したかは分かりません）
- **マネーフォワード ME との連携開始**：10月26日に始まりました。入出金や資産のデータを Muse との会話で確認できますが、売買や振込はできません（マネーフォワードの発表）。
