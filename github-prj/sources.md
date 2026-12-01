# sources.md — 出典一覧（github-prj）

`github-prj/` のガイド（`README.md`、`00`〜`03` 章、`interactive-guide.html`、SVG 図 10 枚）で根拠にした公式資料の一覧です。

- **確認日**：2026-12-02
- **方針**：GitHub の仕様・上限値・機能名はすべて GitHub 公式ドキュメントおよび GitHub CLI 公式マニュアルの内容に基づいて記述しています。
- **注意**：GitHub の上限値や UI 名称・AI 機能の提供プランは更新されることがあります。導入前に最新の公式ページを確認してください。
- **2026-12-02 の見直し**：Best practices を公式の 10 項目に合わせて修正し（G10）、Issue Types の個人アカウント対応（G1）、Copilot coding agent の改称（G11）を反映しました。移転済みの URL（G9, G11）も現行のものに差し替えました。

---

## 1. GitHub 公式ドキュメント・公式マニュアル

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **G1** | **GitHub Docs：Managing issue types ／ GitHub Changelog：Issue types and fields are available for personal accounts**<br/>https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/managing-issue-types-in-an-organization<br/>https://github.blog/changelog/2026-11-11-issue-types-and-fields-are-available-for-personal-accounts/ | ・デフォルトの Issue Type として `task`・`bug`・`feature` が、すべての組織とユーザーアカウントに用意されている（個人アカウント所有のリポジトリでも 2026-11-11 から GA。設定は `Settings → Planning → Issue types`）。<br/>・最大 25 個までカスタムの Issue Type を作成可能。<br/>・既存のタイプは編集・無効化（Disable／後から再有効化可能）・削除ができる。<br/>・検索や GitHub Projects のフィルタリング条件に利用できる。 | 01, HTML, gp-02 |
| **G2** | **GitHub Docs：About sub-issues ／ Creating issue dependencies ／ Projects parent-issue field**<br/>https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/adding-sub-issues<br/>https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/creating-issue-dependencies | ・Sub-issues（子課題）は最大 8 階層までネストでき、1 つの親 Issue につき最大 100 個の子 Issue を紐づけ可能（別リポジトリ間にも対応）。親 Issue に進捗バー（例：`1/3 (33%)`）が自動表示される。<br/>・Issue 右サイドバーの **Relationships** メニューから `Add parent`・`Mark as blocked by`・`Mark as blocking`・`Add relates to`・`Add security alert` を設定できる。<br/>・GitHub Projects では `Parent issue` フィールド（グルーピング・`parent-issue:"owner/repo#番号"` 絞り込み）と `Sub-issues progress` フィールドを利用できる。 | 01, HTML, gp-02, gp-07, gp-08 |
| **G3** | **GitHub Docs：Syntax for GitHub's form schema**<br/>https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-githubs-form-schema | ・`.github/ISSUE_TEMPLATE/*.yml` に YAML 形式で Issue Form（dropdown・textarea・必須検証等）を定義し、起票項目を標準化できる。 | 01, 03, HTML |
| **G4** | **GitHub Docs：Customizing a view ／ Sharing project updates**<br/>https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/customizing-a-view<br/>https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/sharing-project-updates | ・同じデータから Table（表）・Board（カンバン）・Roadmap（タイムライン）の複数ビューを作成・保存できる。<br/>・Status updates により `On track` / `At risk` / `Off track` / `Complete` 等のステータスと要約を共有できる。 | 00, 02, HTML, gp-03, gp-05 |
| **G5** | **GitHub Docs：Setting column limits in a board layout（Customizing the board layout）**<br/>https://docs.github.com/en/issues/planning-and-tracking-with-projects/customizing-views-in-your-project/customizing-the-board-layout | ・ボードの列ごとにカード上限数（Column limit / WIP 上限）を設定できる（ビューごとに固有）。<br/>・上限を超えると視覚的に強調表示されるが、カード追加自体は禁止されない（ソフトリミット）。 | 02, HTML, gp-03 |
| **G6** | **GitHub Docs：Linking a pull request to an issue**<br/>https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue | ・PR 説明欄やコミットメッセージに `close` / `closes` / `closed`、`fix` / `fixes` / `fixed`、`resolve` / `resolves` / `resolved` と `#番号` を書くとリンクされ、デフォルトブランチへのマージ時に Issue が自動クローズされる。 | 02, 03, HTML, gp-04 |
| **G7** | **GitHub Docs：Using the built-in automations（Projects）**<br/>https://docs.github.com/en/issues/planning-and-tracking-with-projects/automating-your-project/using-the-built-in-automations | ・UI から組み込みワークフロー（Auto-add、Item added、Item reopened、Item closed → Done、Pull request merged → Done、Auto-archive 等）を設定できる。 | 02, HTML, gp-04 |
| **G8** | **GitHub Docs：About insights for Projects**<br/>https://docs.github.com/en/issues/planning-and-tracking-with-projects/viewing-insights-from-your-project/about-insights-for-projects | ・Insights には「現在のグラフ（Current charts）」と「履歴グラフ（Historical charts）」がある。<br/>・履歴グラフのデフォルトとしてバーンアップチャート（Burn up chart）があり、`Open` / `Completed` / `Closed pull requests` / `Not planned` を時系列で追跡する。<br/>・アーカイブまたは削除されたアイテムは Insights の追跡・集計対象外となる。 | 02, HTML, gp-05 |
| **G9** | **GitHub Docs：About Projects ／ About issue fields**<br/>https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/about-projects<br/>https://docs.github.com/en/issues/planning-and-tracking-with-projects/understanding-fields/about-issue-fields | ・1 つのプロジェクトで使えるフィールドは、組み込みのメタデータとカスタムフィールドを合わせて最大 50 個まで（Issue フィールドとシステムフィールドもこの上限に含まれる）。 | 02, gp-05 |
| **G10** | **GitHub Docs：Best practices for Projects**<br/>https://docs.github.com/en/issues/planning-and-tracking-with-projects/learning-about-projects/best-practices-for-projects | ・公式のベストプラクティスは次の 10 項目：① Issue と PR を横断したコミュニケーション ② 大きな Issue の分割（Sub-issues・Issue Types・依存関係・Milestone／ラベル） ③ 説明・README・Status Update の活用 ④ 目的別ビューの作成（フィルタ・グループ化・並べ替え・スライス・フィールド合計・列上限） ⑤ フィールド型（日付・数値・単一選択・テキスト・イテレーション）の活用 ⑥ 自動化（組み込みワークフロー・自動アーカイブ・自動追加、Actions／GraphQL API） ⑦ チャートとインサイトによる可視化 ⑧ プロジェクトテンプレートによる標準化 ⑨ チーム・リポジトリへのリンク ⑩ Single Source of Truth（唯一の情報源）の維持。 | 00, 02, 03 |
| **G11** | **GitHub Docs：Using Copilot in the cloud on GitHub ／ Configure MCP servers ／ GitHub Changelog（改称）**<br/>https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/use-cloud-agent-on-github<br/>https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/configure-mcp-servers<br/>https://github.blog/changelog/2026-03-31-research-plan-and-code-with-copilot-cloud-agent | ・Copilot cloud agent は旧称 Copilot coding agent（2026-04-01 の Changelog で改称を明記）。2026-10-28 からは「Copilot in the cloud」に統合されている。<br/>・Issue の担当者に Copilot を割り当てると、非同期に実装・テスト・PR 作成を行う。PR 上の `@copilot` コメントで修正を反復できる。<br/>・リポジトリ設定で MCP サーバーを構成できる（GitHub と Playwright は既定で構成済み）。エージェントは MCP のツールを承認なしで自律的に使う。 | 00, 03, HTML, gp-06 |
| **G12** | **GitHub CLI 公式マニュアル：`gh auth login` / `gh issue` / `gh pr` / `gh project`**<br/>https://cli.github.com/manual/gh_auth_login<br/>https://cli.github.com/manual/gh_project_item-edit | ・`gh issue`・`gh pr`・`gh project` でターミナルから Issue 起票・PR 作成・Projects の作成と項目更新を一貫して実行できる。<br/>・Projects 操作には `project` スコープが必要（`gh auth login -s project` による OAuth 認証で OS の資格情報ストアへ安全保存され、GitHub の Authorized OAuth Apps からいつでも確認・失効可能）。 | 03, HTML, gp-06, gp-10 |
| **G13** | **GitHub Docs：About milestones**<br/>https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/about-milestones | ・Milestone はリポジトリ単位で関連する Issue / PR を束ね、タイトル・説明・目標日（Due date）・自動計算される進捗バー（完了率）で追跡できる。<br/>・GitHub Projects 側でも `Milestone` フィールドでグルーピングや絞り込みができる。 | 01, HTML, gp-09 |
| **G14** | **GitHub Blog / Changelog（Projects・Issue Types・Dependencies の進化履歴）**<br/>https://github.blog/2022-07-27-planning-next-to-your-code-github-projects-is-now-generally-available/<br/>https://github.blog/changelog/2024-01-18-github-issues-projects-project-status-updates-issues-side-panel/<br/>https://github.blog/changelog/2025-08-21-dependencies-on-issues/ | ・2022年7月27日に現行 GitHub Projects（v2）が一般提供（GA）、2023年に Roadmap（3月）と Board Column Limits（6月）、2024年1月18日に Project Status Updates が追加。<br/>・2025年4月9日に Issue Types・Sub-issues・高度検索が一般提供（GA）、2025年8月21日に Issue Dependencies（`blocked by` / `blocking`）が提供開始。 | 00, HTML |

---

## 2. 本ガイドの「目安・設計提案」

次の項目は GitHub の公式制限や必須ルールではなく、本ガイドが実践しやすい型として提案する**運用の目安と設計**です。チームの規模や文化に合わせて調整してください。

- Issue 情報を「軸① Issue Type（何の仕事か）× 軸② ラベル（誰からの声か・領域）× 軸③ Projects 項目（優先度・状態・日程）」の 3 軸に役割分担する設計
- ラベル命名例（`voice:customer` / `voice:internal` / `voice:dev`、`area:*`、`future-backlog`、`ai-ready`）と、最初は 10 個前後に絞る目安
- 5 ビュー構成（`Backlog`・`Priority board`・`Team items`・`Roadmap`・`My items`）および WIP 上限の初期目安（`In progress: 3`、`In review: 5`）
- 子課題の粒度目安（1〜2 時間で PR 1 本にまとまる大きさ）と、週 1 回の Insights 確認・Status Update 習慣
- `.github/ISSUE_TEMPLATE/work-item.yml` および `.github/copilot-instructions.md` の記載テンプレート
