# GitHub Projects × Issues × AI プロジェクト管理実践ガイド — 別ツール不要で開発と可視化を超高速に回す

**「コードは GitHub、タスク管理は別の表やチケットツール」という二重管理をやめよう。**  
GitHub 標準の **Issues（課題）**・**Issue Types（課題の種類）**・**Labels（ラベル）**・**Projects（ボード／ロードマップ／テーブル）**・**Insights（進捗グラフ）** を正しく組み合わせ、さらに **AI（GitHub Copilot／MCP／GitHub CLI）** とつなぐことで、**「起票 → 優先度判断 → 実装＆PR → 自動クローズ → 進捗可視化」** を GitHub だけで完結させるための実践ガイドです。

![GitHub完結型プロジェクト管理とAI開発の全体ループ](assets/gp-01-overview-loop.svg)

> [!TIP]
> **まず触ってわかる！ブラウザで開く動的ガイド（ビルド・外部通信不要）**
> - **[GitHub プロジェクト管理 わかる動的ガイド（interactive-guide.html）](interactive-guide.html)**（図も表示する場合はこのフォルダごと利用してください）
>   - Issue 3 軸分類シミュレーター、**カンバン（WIP 上限アラート体験）× 優先度ボード × ロードマップ × インサイト**の切替ラボ、PR マージ自動クローズ連動デモ、すぐ使えるコピペ雛形 4 種を収録！
>
> **30 秒でわかる要点（4 つの設計原則）**
> 1. **分類は「3 軸」で役割を分ける**：`Issue Type` に「何の仕事か（Bug / Feature / Task）」、ラベルに「誰からの声か（顧客／社内）と領域」、Projects の項目に「優先度・状態・日程」を分担すると、優先度判断がブレなくなる。
> 2. **1 つのデータに複数の「窓（View）」を作る**：カンバン（WIP 上限つき）・優先度ボード・ロードマップ・テーブル・自分の担当一覧を切り替えれば、開発者も上長も転記なしで同じ最新状況を見られる。
> 3. **PR マージで Issue とボードを自動完了にする**：PR 本文に `Closes #番号` と書くだけで、デフォルトブランチへのマージと同時に Issue が閉じ、Projects の組み込み自動化でカードも `Done` へ移る。
> 4. **AI に「分解・実装・PR・更新」を任せ、人は「判断と承認」に集中する**：Issue に背景と完了条件を書いておけば、Copilot cloud agent（旧称 Copilot coding agent）・GitHub MCP・`gh` CLI からそのまま着工でき、進捗は Insights（バーンアップ等）に自動で積み上がる。

---

## 今週やること（最短ルート）

1. **Issue Type と「誰の声か」ラベルを整える**（[01 章](01_issue-design-and-taxonomy.md)）：`Bug / Feature / Task` は Type に任せ、ラベルに `voice:customer`・`voice:internal` を用意する。
2. **Projects に 4 つのビューと WIP 上限を作る**（[02 章](02_views-workflows-and-insights.md)）：カンバン（`In progress` 上限 3、`In review` 上限 5 の目安）・優先度ボード・ロードマップ・テーブルを揃え、組み込み自動化（`Auto-add` と `Item closed → Done`）をオンにする。
3. **PR 作成時のルールに `Closes #番号` を徹底する**（[02 章](02_views-workflows-and-insights.md)）：AI の指示ファイル（`.github/copilot-instructions.md`）にも書き、閉じ忘れとボード更新漏れをゼロにする。
4. **週 1 回、Insights と Status Update を見る**（[02 章](02_views-workflows-and-insights.md)／[03 章](03_ai-driven-project-loop.md)）：バーンアップチャートで停滞がないか確認し、プロジェクトの健康度を 3 行で共有する。

---

## どこから読むか（目的別マップ）

| 知りたいこと | 読むファイル | 主な内容 |
|---|---|---|
| **まず触ってカンバン・WIP 上限・自動クローズ連動を体験したい** | [interactive-guide.html](interactive-guide.html) | 3 軸分類シミュレーター、4 ビュー切替＋WIP アラート体験、PR マージ連動デモ、雛形コピー |
| **なぜ Jira 等の別ツールなしで GitHub だけで回るのか知りたい** | [00. 全体像：GitHub 完結型プロジェクト管理](00_why-github-projects.md) | 唯一の情報源（Single Source of Truth）、別ツール併用との比較、GitHub だけで十分な境界線 |
| **Issue Type・ラベル（「誰の声か」）・子課題の設計を知りたい** | [01. Issue 設計：3 軸分類と階層管理](01_issue-design-and-taxonomy.md) | Issue Types、声ラベル設計、Sub-issues・依存関係（`blocked by`）、Issue Form の書き方 |
| **カンバン・WIP 制限・ロードマップ・自動化・Insights を知りたい** | [02. Projects の可視化・自動化・インサイト](02_views-workflows-and-insights.md) | 5 ビュー構成、Column limits（WIP 上限）、`Closes #XX` 連動、Insights のグラフと注意点、Status Update |
| **AI と組み合わせて超高速に回す方法と雛形がほしい** | [03. AI 連携ループ＆コピペ雛形集](03_ai-driven-project-loop.md) | Copilot cloud agent / MCP / `gh` CLI の使い分け、Issue Form・ラベル表・AI ルール雛形 |
| **公式ドキュメントの出典を確認したい** | [sources.md](sources.md) | GitHub Docs・GitHub CLI 公式マニュアルの確認済み一覧と、本ガイド独自の運用目安の区別 |

---

## 収録ベクター図解（SVG 全 10 枚）

| 図 | テーマ | 主な収録章 |
|---|---|---|
| [gp-01](assets/gp-01-overview-loop.svg) | **全体ループ**：起票 → 優先度＆計画 → AI＋人の実装＆PR → 自動完了 → インサイト可視化 | README / 00 |
| [gp-02](assets/gp-02-issue-taxonomy.svg) | **3 軸分類＋階層**：Issue Type × ラベル（声・領域）× Projects 項目 ＋ Sub-issues / 依存関係 | 01 |
| [gp-07](assets/gp-07-parent-child-hierarchy.svg) | **現実的な親子 Issue 4 パターン**：単体 `Feature`/`Bug` 爆速型・`Feature → 子Task`・親まとめ枠→小 `Feature`・`大Task → 小Task` | 01 |
| [gp-08](assets/gp-08-relationships-ui.svg) | **実画面 Relationships メニュー**：`Add parent` / `Mark as blocked by` / `Mark as blocking` / `Add relates to` / `Add security alert` | 01 |
| [gp-09](assets/gp-09-milestone-grouping.svg) | **Milestone（マイルストーン）活用**：Issue の入れ子を避け、単体 `Feature`・`Bug` を自動進捗バーで束ねる王道 | 01 |
| [gp-03](assets/gp-03-views-and-wip.svg) | **ビュー設計＆WIP 上限**：1 つのデータを切り替えるカンバン・優先度ボード・ロードマップ・テーブル | 02 |
| [gp-04](assets/gp-04-auto-close-chain.svg) | **自動クローズ連鎖**：`Closes #番号` の PR マージ → Issue 自動閉鎖 → Projects 自動 Done → グラフ反映 | 02 |
| [gp-05](assets/gp-05-insights-and-status.svg) | **Insights ＆ Status Update**：バーンアップ・担当者負荷グラフ・定期報告・アーカイブ注意点 | 02 |
| [gp-06](assets/gp-06-ai-workflow.svg) | **AI 連携ワークフロー**：人間の役割と AI 連携 3 ルート（cloud agent / MCP / `gh` CLI） | 03 |
| [gp-10](assets/gp-10-gh-auth-and-scopes.svg) | **`gh` CLI 認証と `project` 権限**：OAuth ブラウザ承認で何を許可したか・保存先・取り消し方法 | 03 / HTML |

---

## 関連ガイド・実践サンプル（このリポジトリ内外）

- **🎥 実物のサンプルプロジェクト（公開リポジトリ＆ボード）**：[safubuki/github-prj-sample-camera-pj（SnapLite Camera）](https://github.com/safubuki/github-prj-sample-camera-pj) ／ **[📋 公開 GitHub Projects ボード（#3）](https://github.com/users/safubuki/projects/3)** — 実際に動くブラウザカメラアプリを開発途中の状態で公開。ネイティブ Issue Type（`Feature`/`Bug`/`Task`）・声ラベル・3 つのマイルストーン（`v0.1` 完了 / `v0.2` 進行中 / `v0.3` 計画中）・親子 Issue（Sub-issues）・依存関係（`blocked by`）・レビュー中 PR・5 列 Status／Priority／日程付き Projects ボードの実例をそのまま確認できます。
- [parallel-ai-dev/README.md](../parallel-ai-dev/README.md) — Projects に並べた複数の Issue を、AI を使って安全に同時並行で実装する手法
- [work-tree/README.md](../work-tree/README.md) — ローカルで複数 Issue を並行作業する際の Git Worktree の仕組みと注意点
- [knowledge-share/README.md](../knowledge-share/README.md) — GitHub を軽量なナレッジ蓄積先として使い、実行ログから AI のスキルを育てる方法
- [mcp-guide/README.md](../mcp-guide/README.md) — AI から GitHub などの外部ツールを直接操作する共通規格（MCP）の基礎

---

## フォルダ構成

```text
github-prj/
├─ README.md                            ← この全体案内
├─ 00_why-github-projects.md            ← なぜ GitHub だけでプロジェクト管理が回るのか
├─ 01_issue-design-and-taxonomy.md      ← Issue Type・声ラベル・子課題・依存関係・Issue Form
├─ 02_views-workflows-and-insights.md   ← ビュー設計・WIP上限・自動クローズ・Insights・Status Update
├─ 03_ai-driven-project-loop.md         ← AI 連携 3 ルートとコピペ雛形 4 種
├─ sources.md                           ← 公式ドキュメント出典一覧と運用目安の区別
├─ interactive-guide.html               ← 体験型ボード・自動クローズ連動・雛形コピー付き動的ガイド
└─ assets/                              ← 説明用ベクター図解（SVG 全 10 枚）＋ 実物ビュー画面 4 枚
```
