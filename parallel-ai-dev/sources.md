# sources.md — 出典一覧（parallel-ai-dev）

`parallel-ai-dev/` のガイド（`README.md`、`00`〜`03` 章、`interactive-guide.html`、SVG 図 7 枚）で根拠にした公式資料の一覧です。

- **確認日**：2026-12-02
- **方針**：GitHub Copilot・VS Code・GitHub Codespaces・Claude Code・Antigravity・OpenAI Codex 等の仕様は、各提供元の公式ドキュメントおよび公式発表に基づいて記述しています。
- **2026-12-02 の見直し**：Copilot coding agent の改称（Copilot cloud agent）と「Copilot in the cloud」への統合（G1, G6）、ファイアウォール設定画面の変更（G3）を反映しました。移転済みの URL を現行のものに差し替え、Antigravity の作業空間の説明を公式ドキュメントに合わせて修正しました（G5）。
- **注意**：AI エージェント機能（特にクラウド実行・Worktree 統合 UI）はアップデートが非常に速いため、導入前に最新の公式ページと社内の利用ポリシーを確認してください。

---

## 1. GitHub Copilot・VS Code・Codespaces 公式ドキュメント

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **G1** | **GitHub Docs：Using Copilot in the cloud on GitHub（Assigning an issue to Copilot）／ GitHub Changelog（改称・ブランチ名）**<br/>https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/use-cloud-agent-on-github<br/>https://github.blog/changelog/2026-03-31-research-plan-and-code-with-copilot-cloud-agent<br/>https://github.blog/changelog/2025-10-16-copilot-coding-agent-uses-better-branch-names-and-pull-request-titles | ・2026-04-01 の Changelog で「Copilot cloud agent（formerly known as Copilot coding agent）」と改称が明記されている。<br/>・Issue の `Assignees` で Copilot を割り当てると作業を始め、PR を作成して完了時にレビューを依頼する。着手時に `copilot/` で始まるブランチを作り、ドラフト PR を開く（2025-10-16 Changelog）。<br/>・PR で `@copilot` とメンションすると新しいセッションが起動し、同じ PR の過去セッションの文脈を引き継いで PR ブランチへ直接コミットする。<br/>・1 タスクにつき 1 ブランチ・1 PR。 | 00, 01, 03, HTML, pd-02, pd-03 |
| **G2** | **GitHub Docs：Configure the development environment for agents on GitHub Actions**<br/>https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customize-the-agent-environment | ・GitHub Actions 環境のセッションは、一時的（ephemeral）な開発環境で実行される。<br/>・`.github/workflows/copilot-setup-steps.yml` にジョブ名 `copilot-setup-steps` で定義すると、依存パッケージの事前インストール等を実行できる。ジョブ名が違うと読み込まれず、デフォルトブランチに置かないと動かない。<br/>・この設定が適用されるのは GitHub Actions 環境のセッションだけ（cloud sandbox には適用されない）。 | 00, 01, 03, HTML, pd-03 |
| **G3** | **GitHub Docs：Customizing or disabling the firewall for GitHub Copilot**<br/>https://docs.github.com/en/copilot/how-tos/copilot-on-github/customize-copilot/customize-the-firewall | ・既定でインターネットアクセスはファイアウォールで制限され、依存取得用の推奨許可リスト（OS・コンテナ・各言語のパッケージレジストリ等）が有効になっている。<br/>・ブロック時は PR 本文（新規 PR）またはコメント（既存 PR）に、ブロックされたアドレスとコマンドつきの警告が表示される。<br/>・許可先の追加は、リポジトリの `Settings → Copilot → Internet access` の「Copilot in the cloud」欄にある `Custom allowlist`、組織では `Organization custom allowlist` で行う。以前 Actions 変数で保存した設定はこの画面に引き継がれる。 | 01, pd-03 |
| **G4** | **GitHub Docs：Creating a codespace for a repository ／ Renaming a codespace**<br/>https://docs.github.com/en/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository<br/>https://docs.github.com/en/codespaces/customizing-your-codespace/renaming-a-codespace | ・1 つのリポジトリ、さらに 1 つのブランチに対しても複数の Codespace を作成できる。<br/>・表示名は `github.com/codespaces` の Rename、または `gh codespace edit -c <名前> -d '<表示名>'` で変更できる（48 文字まで。固有の永続名は変更不可）。 | 00, 01, pd-02 |
| **G6** | **GitHub Changelog：Work from anywhere with a new, connected Copilot cloud experience ／ GitHub Docs：About Copilot in the cloud・About cloud sandboxes**<br/>https://github.blog/changelog/2026-10-28-work-from-anywhere-with-a-new-connected-copilot-cloud-experience/<br/>https://docs.github.com/en/copilot/concepts/agents/cloud-agent/about-cloud-agent<br/>https://docs.github.com/en/copilot/concepts/security-governance-and-network-settings/about-cloud-sandboxes | ・2026-10-28 から有料プラン向けに順次、Copilot のクラウド実行が「Copilot in the cloud」として 1 つの体験に統合された。<br/>・実行環境は Cloud（GitHub ホストの cloud sandbox）／GitHub Actions／Remote（独自環境への接続）の 3 種類。環境を選べる入口では Cloud が既定。<br/>・`copilot-setup-steps.yml` やセルフホストランナーを使う場合は、Actions を環境に選ぶ必要がある。Actions 環境の 1 セッションの上限は 59 分。cloud sandbox は停止時にスナップショットを保存し、cloud agent と同じファイアウォール設定に従う。<br/>・複数の Copilot セッションをクラウドで並列実行できる。 | 00, 01, 03, README |
| **V1** | **Visual Studio Code Docs：Work with agents in worktrees ／ Delegate two tasks without mixing their changes**<br/>https://code.visualstudio.com/docs/agents/run/worktrees<br/>https://code.visualstudio.com/docs/agents/guides/delegate-two-tasks | ・エージェントセッションで Worktree 分離を選ぶと、別の作業ディレクトリとブランチで編集が行われ、メインの作業フォルダを汚さずに複数セッションを並行実行できる。<br/>・新しい Worktree はベースブランチのコミット済みファイルから作られ、元フォルダの未コミット変更・未追跡ファイルは入らない。`.gitignore` 対象（依存・ローカル設定）も既定では入らない。<br/>・片付けると、変更はブランチにコミットされて Worktree フォルダは削除される（ブランチと履歴は残り、ignore 対象ファイルは消える）。 | 00, 01, 03, HTML, pd-02 |

---

## 2. 他 AI コーディングエージェント公式ドキュメント

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **A1** | **Claude Code Docs：Worktrees ／ Subagents ／ Commands（`/batch`）**<br/>https://code.claude.com/docs/en/worktrees<br/>https://code.claude.com/docs/en/sub-agents<br/>https://code.claude.com/docs/en/commands | ・`claude --worktree <name>`（`-w`）で、リポジトリ直下の `.claude/worktrees/<name>/` に Worktree とブランチ `worktree-<name>` を自動作成できる。<br/>・終了時に変更がなければ自動で削除され（名前付きセッションは確認あり）、変更があれば残すか確認される。<br/>・`.worktreeinclude` で `.env` などの gitignore 対象ファイルをコピーできる。`.claude/worktrees/` を `.gitignore` に追加することが推奨されている。<br/>・サブエージェント定義に `isolation: worktree` を指定すると一時 Worktree で隔離実行される。`/batch` は作業単位ごとに隔離 Worktree の背景サブエージェントを起動し、それぞれ PR を作る。 | 03, HTML, pd-05, pd-07 |
| **G5** | **Google Antigravity Docs：Swarm（`/swarm`）／ Custom subagents**<br/>https://antigravity.google/docs/swarm/<br/>https://antigravity.google/docs/subagents/ | ・`/swarm <task>` を実行すると、今の会話が司令塔（coordinator）になる。司令塔はタスクを分割して名前付きワーカーに配り、全員が 1 つの共有メッセージボードで協調する（司令塔は技術作業をせず、配分・評価・報告を担う）。<br/>・ワーカーは既定で会話と同じモデルで動き、それぞれ独立したエージェントとしてクリーンな文脈で始まる。<br/>・作業空間は既定で共有。同時に編集・ビルドするときは、司令塔がワーカーごとにリポジトリの作業コピーを割り当てられる。<br/>・`/swarm` はプレビュー機能で、1 つの会話よりクォータを速く消費する。<br/>・カスタムサブエージェントの作業空間は `inherit`（親と同じ）／`branch`（独立した Git worktree）／`share`（ディレクトリ共有）から選ぶ。 | 03, HTML, pd-05, pd-07 |
| **O1** | **OpenAI Codex Docs：Codex cloud ／ Git worktrees（Codex アプリ）**<br/>https://learn.chatgpt.com/docs/cloud<br/>https://learn.chatgpt.com/docs/environments/git-worktrees | ・Codex cloud ではタスクごとに独立したワークスペースで作業が進み、PC がスリープ中でも継続し、準備ができたらコミットや PR を作成できる。<br/>・Codex アプリは Worktree スレッドで Git worktree を使い、同じプロジェクトで複数の独立したチャットを互いに干渉させずに進められる（既定の作成先は `$CODEX_HOME/worktrees`）。<br/>※ 旧 URL `developers.openai.com/codex/...` は上記へ転送される。 | 03, HTML, pd-05, pd-07 |

---

## 3. 本ガイドの「目安・設計提案」

次の項目はツールの公式制限ではなく、実務でコンフリクトとレビュー渋滞を防ぐために本ガイドが提案する**運用の目安と設計**です。

- 「1 タスク＝1 隔離環境＝1 ブランチ＝1 PR」の整理と、クラウド（方式 A）＋ VS Code 自動隔離（方式 B）の二刀流運用
- 共通土台（型定義・設定・ルーティング等）を先に 1 本直列マージする「土台先行パターン」と、Issue に所有ファイル／非対象範囲を明記するルール
- 1 人あたりの同時並列数をまず **2〜3 本** から始める目安（人間のレビュー処理能力をボトルネックとみなす判断）
- 競合解消時に「両方の PR の意図」を明示して AI へ渡すプロンプト雛形
