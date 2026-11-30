---
type: glossary
term: "ウォーターマーク"
reading: うぉーたーまーく
english: "Watermark"
short: "AIで作ったものだと分かるようにするための、しるしや目印。"
category: 社会・ルール
date: 2026-10-08
tags: []
related: [learning/day010, glossary/deepfake, glossary/copyright-training-data, learning/day005]
sources:
  - type: discord
    title: Day 5 でメンバーが作った用語集（materials/day005/）
---
## もう少しくわしく

もともとは、紙幣や写真に入れる「すかし」のことです。AIの世界では、**AIで作った画像・音声・文章に、目に見えない（または見える）しるしを入れる** 取り組みを指します。

## 例

- 画像の中に、人の目には分からない形でしるしを埋め込む技術（Google の SynthID など）
- 「いつ・何で作ったか」という情報を画像につけておく規格（C2PA など）

:::point
[ディープフェイク](/glossary/deepfake/) 対策として期待されていますが、加工で消えてしまうこともあり、まだ完全ではないと言われています。
:::

## このサイトで見つけた実例

:::tried[Day 10 の資料に入っていた]
[Day 10](/learning/day010/) でメンバーから受け取ったPDFの中を調べたところ、**C2PA（Content Credentials）** の情報が入っていて、「**ChatGPT（OpenAI）で作られた、AI生成のファイル**」と記録されていました。見た目では分からなくても、ファイルの中にしるしが残っていた例です。
:::

:::point
- C2PA の情報は、対応しているツールやWebサイトで確認できます。
- ただし、スクリーンショットを撮ったり、別の形式に変換したりすると、しるしが消えることがあります。「しるしがない＝人が作った」とは言えません。
:::
