# リンク集(Selenia City)

ゲームに関係するリンクをまとめたもの。ブラウザで開いて見られる。

## パズル

| 内容 | リンク |
|---|---|
| パズルのページ(概要・ルール) | https://www.codingame.com/multiplayer/optimization/selenia-city |
| リーダーボード | https://www.codingame.com/multiplayer/optimization/selenia-city/leaderboard |
| IDE(自分でコードを書いて試す、テストケースのリプレイ、提出の履歴) | https://www.codingame.com/ide/puzzle/selenia-city |
| 元のコンテスト(Fall Challenge 2024。2024 年に開催済み。API の `/challenges` には無い) | https://www.codingame.com/contests/fall-challenge-2024 |

- 最適化パズル(1人で遊ぶ。相手・リーグ・ランキング戦は無い)。終わりの日は無い
- 2026-11-15 時点: 4301 人が順位に載っている(うち C++ 701 人、Python3 1609 人)、評価 4.72
- API のリーダーボードの `score` は、見た範囲(1〜1000 位)がすべて 100.0 だった。実際の点数はサイトのリーダーボードで見る

## ルール

| 内容 | リンク |
|---|---|
| 日本語ルールブック(このリポジトリ) | [rulebook.md](rulebook.md) |
| 原文(API から保存したもの) | [docs/statement_original.md](docs/statement_original.md) |
| **審判プログラムのソース**(CodinGame 公式。Java、テストデータ `config/test*.json` 付き) | https://github.com/CodinGame/FallChallenge2024-SeleniaCity |
| 審判が使っているゲームエンジン(CodinGame SDK) | https://github.com/CodinGame/codingame-game-engine |

## CodinGame API(テストや提出に使うもの)

| 内容 | リンク |
|---|---|
| API の説明(入口) | https://www.codingame.com/api/v1/docs/llms.txt |
| skill(使い方の手順) | https://www.codingame.com/api/v1/docs/skill |
| API リファレンス | https://www.codingame.com/api/v1/docs/api |
| 入力形式(stub generator)の書き方 | https://www.codingame.com/api/v1/docs/stub-generator |
| **API トークンの一覧・取り消し** | https://www.codingame.com/settings/tokens |

このパズルで使う API(パスは `https://www.codingame.com/api/v1` からの相対):

| 用途 | API |
|---|---|
| ルール・テストケースの一覧 | `GET /puzzles/selenia-city` |
| 入力形式 | `GET /puzzles/selenia-city/stub-generator` |
| 人数・評価 | `GET /puzzles/selenia-city/stats` |
| テストケースを1つ実行(=テストゲーム1回) | `POST /puzzles/selenia-city/test-games?wait=30`(本文に `testcase: <番号>`) |
| 提出 | `POST /puzzles/selenia-city/submissions`(ユーザーの了承を得てから) |
| 提出の点数・順位 | `GET /puzzles/selenia-city/progress` |
| 回数制限 | `GET /limits?puzzle=selenia-city` |

## アカウント

| 内容 | リンク |
|---|---|
| CodinGame ホーム(クエストの報酬受け取りもここ) | https://www.codingame.com/home |
| 最適化パズルの一覧 | https://www.codingame.com/multiplayer/optimization |
