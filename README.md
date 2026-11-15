# Selenia City (CodinGame)

CodinGame の最適化パズル「Fall Challenge 2024 - Selenia City」(`selenia-city`)の bot。
月の都市に、チューブ・転送装置・ポッドで交通網を作り、毎月降りてくる宇宙飛行士を職種の建物へ速く・偏らずに運んで点を稼ぐ(1人用)。

- **ルール**: [rulebook.md](rulebook.md)(日本語のルールブック)。原文は [docs/statement_original.md](docs/statement_original.md)
- **リンク集**: [links.md](links.md)(パズルのページ、IDE、リーダーボード、審判のソース、API)
- **改良リスト**: [roadmap.md](roadmap.md)
- **意思決定の記録**: [docs/decisions.md](docs/decisions.md)
- **調査**: [手元で評価する手段](docs/research/2026-11-15_local_evaluation.md)
- **会話ログ**: [docs/conversation_log/](docs/conversation_log/)(1セッション1ファイル)
- 審判プログラム: https://github.com/CodinGame/FallChallenge2024-SeleniaCity

## ゲームの要点

- 20 か月 × 20 日。毎月のはじめに1回だけ行動を出す(=1ターン、全 20 ターン)
- 到着1人につき最大 100 点 = 速さ(50 − 日数)+ 分散(50 − その月にその建物へ先に着いた人数)
- テストケース 12 個。提出は隠しテスト(見えるものと似たもの)で採点
- 制限時間: 1ターン 500 ms(最初は 1000 ms)

## フォルダ構成

| ファイル・フォルダ | 内容 |
|---|---|
| `bot.cpp` | 最新版(提出用、C++)。まだ無い |
| `bot.py` | 最新版(読む用、Python。`bot.cpp` と同じロジック)。まだ無い |
| `versions/vN/` | 各バージョンのコードと、戦略・分かったこと・結果。まだ無い |
| `simulator/` | 手元で点数を出すシミュレーター(審判の書き写し、C++。WSL でビルドして動かす)。まだ無い |
| `tests/` | 標準評価・CodinGame のテストゲームのスクリプト。まだ無い |
| `tools/` | 審判のテストデータの取得などの道具。まだ無い |
| `referee/` | 審判のリポジトリから取ってきたテストデータ(git に入れない) |
| `logs/` | テストゲーム・シミュレーターのログ(git に入れない。worktree から実行してもメインの作業フォルダに置く) |
| `docs/` | 原文、API の応答、調査、意思決定、会話ログ |

トークンは `~/.config/codingame/token` から読む(このフォルダには置かない)。

## バージョン

| 版 | 内容 | 手元の点数(テスト 1〜12 / 当時の validator 13〜24) | 提出 | 提出後の順位・点数 |
|---|---|---|---|---|
| (まだ無い) | | | | |

提出したバージョンは `versions/` にそのまま残し、書き換えない(変更は新しいバージョンで行う)。
