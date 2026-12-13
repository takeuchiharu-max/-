# 動画テスト

[Remotion](https://www.remotion.dev/)（React で動画をつくる仕組み）を試すためのリポジトリです。

## 入っている Claude Code のスキル

`.claude/skills/` に、Remotion 公式のスキル集（[remotion-dev/skills](https://github.com/remotion-dev/skills)、バージョン 4.0.549）を入れています。
このリポジトリで Claude Code を使うと、次のスキルが使えます。

| スキル | 内容 |
|---|---|
| `/remotion-best-practices` | どれを使えばいいか迷ったとき用（ほかのスキルへの案内） |
| `/remotion-create` | 新しい動画プロジェクト・場面をつくる |
| `/remotion-markup` | アニメーション、文字、効果、音などの書き方 |
| `/remotion-studio` | Remotion Studio（編集画面）を使う |
| `/remotion-render` | 動画ファイルに書き出す |
| `/remotion-captions` | 字幕の文字起こし・表示・アニメーション |
| `/remotion-maps` | 地図のアニメーション |
| `/remotion-multimedia` | 動画・音声・画像の扱い |
| `/remotion-elements` | タイトルや背景などの部品を入れる |
| `/remotion-interactivity` | Studio で編集しやすい書き方にする |
| `/remotion-docs` | Remotion の説明書を調べる |
| `/remotion-upgrade` | Remotion を新しいバージョンにする |
| `/remotion-saas` | 動画をつくるサービスを組み立てる |
| `/remotion-license` | ライセンスの質問 |

使い方の例: `/remotion-create 東京の地図の上を飛ぶ15秒の紹介動画をつくって`

スキルを新しくしたいときは、Claude Code に「remotion-dev/skills の最新版で .claude/skills を更新して」と頼んでください。

## ライセンスについて

Remotion は、個人や3人以下の会社などは無料で使えます。それより大きな会社で使うときは有料のライセンスが必要です。
詳しくは https://www.remotion.dev/license を見てください。
