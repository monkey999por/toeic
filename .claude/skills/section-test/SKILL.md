---
name: section-test
description: カリキュラムのセクション(品詞、関係詞、仮定法など)を指定して文法確認テストを生成する。「関係詞のテスト作って」「品詞のテスト」「中学英語の確認テスト」など、特定の文法範囲の理解確認テストが欲しいときに使う。
---

# セクション別テスト生成

`tests/section/` に、指定されたセクションの範囲に限定した確認テストを生成する。**正解は本文に書かず、`.answers.md` に分離する**(CLAUDE.md「テストファイルの契約」参照)。

## 手順

1. セクションを特定する。曖昧なら `curriculum/*/00-overview.md` のセクション一覧から最も近いものを選ぶ(複数候補で迷う場合のみユーザーに確認)
2. 該当エリアの `00-overview.md` と、そこに書かれた参照ノート(`notes/`)、および該当セクションの要点まとめ(`curriculum/<area>/NN-*.md`、あれば)を読む
3. **その範囲に限定した10〜15問**を生成する。形式のミックス:
   - 4択穴埋め(TOEIC Part5形式に寄せる)を中心に
   - 正誤判定(○×と、×なら理由)や書き換え・記述を2〜3割(理解確認重視)
4. 過去に同セクションのテストがあれば読み、**問題を毎回変える**(再生成は何度でも可)
5. `progress/weak-points.md` に該当セクション関連の弱点タグがあれば優先的に出題する
6. 生成後、「解答欄に記入したら『採点して』と言ってください」と案内する

## ファイル形式

`tests/section/YYYY-MM-DD_<section-slug>.md`(例 `2026-07-12_kankeishi.md` ではなく英語slug `2026-07-12_relatives.md`。同日同セクションは `_2` 連番):

```markdown
# 確認テスト: 関係詞

- 種別: section / 03-senior-grammar / 関係詞 | 作成日: YYYY-MM-DD | 目安時間: 15分
- 開始時刻: ____ / 終了時刻: ____ ←任意記入

## Q1

The candidate ( ) resume impressed the hiring manager was called for an interview.

(A) who (B) whose (C) whom (D) which

解答: 

## Q11 (正誤判定)

次の文が正しければ○、誤りがあれば×と訂正を書く:
**This is the house which I lived for ten years.**

解答: 
```

`.answers.md` は mock-test と同じテーブル形式(Q|正解|タグ|一言解説)。記述問題は「正解例」と判定基準を書く。
