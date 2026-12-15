# 個人開発プロジェクトの指示

このプロジェクトは hayato-osh の個人開発リポジトリをまとめて扱う。各リポジトリの構成・コマンド・触ると壊れる制約は、そのリポジトリの `CLAUDE.md` が正なので、作業前に必ず読む。

| リポジトリ | 中身 |
|---|---|
| `dotfiles` | macOS を Nix Flake + nix-darwin + Home Manager で管理 |
| `best-pay` | 店舗ごとに最適なカードを出す React PWA（Vite+） |
| `mahjong-score` | 三麻スコア記録（Next.js on Cloudflare Workers）。main への merge が本番デプロイ |
| `copy-lgtm` | GitHub PR に LGTM 画像を貼る Chrome 拡張（Plasmo） |
| `copy-lgtm-web` | Copy LGTM の紹介サイト（Astro） |
| `studio` | 自分用タスク管理（TanStack Start + Hono）。SpecDD で specs/ が正。main への push が本番反映 |
| `matakore` | 「また買うか」を判定する個人用 PWA + Worker |
| `renovate` | 上記リポジトリの依存更新を回す self-hosted Renovate |

- 本番に出るリポジトリ（`mahjong-score`・`studio`・`matakore` など）で main への merge / push をするときは、何が本番に出るかを伝えて了承を取る。
- 動作確認は各リポジトリの `verify-*` skill があればそれに従い、証拠（スクリーンショットや出力）を返信に添える。
