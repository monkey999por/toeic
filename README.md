# TOEIC Reading 学習リポジトリ

AIと対話しながらTOEICリーディングを学習するリポジトリ。**試験日: 2026年9月5日(土) / 目標: 700点**。

## 今なにをやればいいか(この順で)

1. **初回だけ**: [docs/how-to-use.md](docs/how-to-use.md)(操作方法)と [curriculum/00-glossary.md](curriculum/00-glossary.md)(文法用語の超入門。名詞・形容詞・副詞って何?の状態はまずここ)を読む
2. [roadmap.md](roadmap.md) で**今週のフェーズ**を確認する
3. [progress/progress.md](progress/progress.md) で次の「**学習=未**」のセクションを見つける
4. そのセクションの教材(`curriculum/`)をObsidianで読む → Claude Codeに「**〜のテスト作って**」→ 解答記入 → 「**採点して**」

迷ったらClaude Codeに「**次何やればいい?**」と聞けば、roadmapとprogressを見て提案してくれる。

※ `curriculum/06-advanced-native/` は**試験後の任意学習**。9/5までは progress で 06 の行が「未」のままでよい。

## ファイルの地図

| 見る頻度 | ファイル | 何があるか |
|---|---|---|
| 毎回 | [progress/progress.md](progress/progress.md) | 学習状態・テスト回数・最新スコア(自動更新) |
| 毎回 | `curriculum/` | セクション別の教材(全て生成済み) |
| 毎回 | `tests/` | テストと採点結果(解答はここに記入) |
| 週1 | [roadmap.md](roadmap.md) | 週次プランと読み進める順番 |
| 週1 | [progress/weak-points.md](progress/weak-points.md) | 弱点タグの蓄積(自動更新) |
| 随時 | `notes/` | Notionから取り込んだ自分の文法ノート |
| 初回 | [docs/how-to-use.md](docs/how-to-use.md) | 使い方ガイド |

※ `tests/` 内の `.answers.md` は正解ファイルなので**開かない**こと。
