---
name: mock-test
description: TOEIC Reading(Part5/6/7)の本番形式の模試をMarkdownファイルとして生成する。「模試作って」「Part5の模試」「Part7を1セット」「模試30問」など、TOEIC形式の模擬試験・演習問題が欲しいときに使う。
---

# TOEIC Reading 模試生成

`tests/mock/` に本番形式の模試ファイルを生成する。**正解は本文に書かず、`.answers.md` に分離する**(CLAUDE.md「テストファイルの契約」参照)。

## 手順

1. 引数を解釈する: Part(5/6/7/full)と問題数。省略時のデフォルト:
   - Part5 = 30問、Part6 = 4パッセージ16問、Part7 = シングル1+ダブル1パッセージ(計10問前後)、full = Part5〜7フルセット(100問)
2. `progress/weak-points.md` を読む。`要復習`・`克服中` のタグがあれば、**該当タグの問題を全体の2〜3割**自然に混ぜる(どれが弱点問題かはユーザーに見せない)
3. 過去の `tests/mock/*.md` の直近1〜2ファイルにざっと目を通し、問題・題材の重複を避ける
4. テストファイルと answers ファイルを生成する
5. 生成後、「解答欄に記入したら『採点して』と言ってください」と案内する

## 本番形式の仕様

- **Part5(短文穴埋め・4択)**: タイプ配分を本番比率に合わせる — 品詞 約30% / 動詞の形(時制・態・一致) 約20% / 前置詞vs接続詞 約15% / 代名詞・関係詞 約10% / 語彙・語法 約25%
- **Part6(長文穴埋め)**: 1パッセージ4問。うち1問は必ず**文挿入問題**。残りは文脈依存の時制・代名詞・つなぎ言葉・語彙
- **Part7(読解)**: Eメール/告知/広告/チャット/記事などTOEIC頻出ジャンル。設問は概要・詳細・**NOT問題**・推測・言い換え(closest in meaning)・文位置問題を混ぜる。ダブル/トリプルは文書間の情報統合が必要な設問を必ず入れる
- 英文のレベルはTOEIC600〜750目標帯。ビジネス・日常の実用文

## ファイル形式

`tests/mock/YYYY-MM-DD_part5_30q.md`(fullは `_full_100q`。同日同内容が既にあれば `_2` 連番):

```markdown
# Part 5 模試 (30問)

- 種別: mock / part5 | 作成日: YYYY-MM-DD | 目安時間: 10分(1問20秒)
- 開始時刻: ____ / 終了時刻: ____ ←任意記入(ペース評価に使う)

## Q1

The marketing team ( ) its quarterly report by the end of this week.

(A) submit (B) will have submitted (C) submitting (D) to submit

解答: 
```

`tests/mock/YYYY-MM-DD_part5_30q.answers.md`(1問1行):

```markdown
# 解答: 2026-07-12_part5_30q

| Q | 正解 | タグ | 一言解説 |
|---|---|---|---|
| 1 | B | 動詞の形>未来完了 | by the end of this week + 完了のニュアンス |
```

タグは `大分類>小分類` 形式。既存の語彙は `progress/weak-points.md` を見て揃える。
