# sources.md — 出典一覧（parallel-ai-dev）

`parallel-ai-dev/` のガイド（`README.md`、`00`〜`03` 章、`interactive-guide.html`、SVG 図 7 枚）で根拠にした公式資料の一覧です。

- **確認日**：2026-12-02
- **方針**：GitHub Copilot・VS Code・GitHub Codespaces・Claude Code・Antigravity 等の仕様は、各提供元の公式ドキュメントおよび公式発表に基づいて記述しています。
- **注意**：AI エージェント機能（特にクラウド実行・Worktree 統合 UI）はアップデートが非常に速いため、導入前に最新の公式ページと社内の利用ポリシーを確認してください。

---

## 1. GitHub Copilot・VS Code・Codespaces 公式ドキュメント

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **G1** | **GitHub Docs：About GitHub Copilot coding agent**<br/>https://docs.github.com/en/copilot/concepts/coding-agent/coding-agent | ・Issue に `copilot` を割り当てることで、非同期に専用ブランチ（`copilot/*` 等）で実装・テスト・ドラフト PR を作成できる。<br/>・複数タスクを同時に投入して並列 PR を生成でき、PR コメントで `@copilot` に修正依頼して反復できる。 | 00, 01, 03, HTML, pd-02, pd-03 |
| **G2** | **GitHub Docs：Customizing the development environment for GitHub Copilot coding agent**<br/>https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/configure-the-development-environment | ・Copilot Coding Agent はタスクごとに一時的（ephemeral）な GitHub Actions 環境で実行される。<br/>・`.github/workflows/copilot-setup-steps.yml` に `copilot-setup-steps` というジョブ名で定義しておくと、依存パッケージの事前インストール等を実行できる。 | 01, 03, HTML, pd-03 |
| **G3** | **GitHub Docs：Customizing or disabling the firewall for GitHub Copilot coding agent**<br/>https://docs.github.com/en/copilot/how-tos/use-copilot-agents/coding-agent/customizing-or-disabling-the-firewall | ・データ流出防止のため、初期状態でインターネットアクセスがファイアウォールで制限されている。<br/>・ブロック時は PR 本文やコメントに警告が表示され、必要なドメインのみ許可リスト（`COPILOT_AGENT_FIREWALL_ALLOW_LIST_ADDITIONS` 等）で追加できる。 | 01, pd-03 |
| **G4** | **GitHub Docs：Creating a codespace for a repository ／ Managing your codespaces**<br/>https://docs.github.com/en/codespaces/developing-in-a-codespace/creating-a-codespace-for-a-repository<br/>https://docs.github.com/en/codespaces/developing-in-a-codespace/renaming-a-codespace | ・同じリポジトリに対して複数の Codespace をブランチ別に同時起動でき、変更は互いに干渉しない。<br/>・表示名の変更（`gh codespace edit` 等）や同時稼働数・ストレージ上限の管理が可能。 | 00, 01, pd-02 |
| **V1** | **Visual Studio Code Docs：Copilot agents / Background agents & Git worktree isolation**<br/>https://code.visualstudio.com/docs/copilot/overview | ・VS Code の Copilot バックグラウンドセッション／エージェント画面で Git Worktree Isolation を選ぶと、専用ブランチと別フォルダが自動生成され、メインの作業ディレクトリを汚さず複数セッションを並行実行できる。<br/>・新しい Worktree はコミット済み状態から作られるため、未コミット変更は引き継がれない。 | 00, 01, 03, HTML, pd-02 |

---

## 2. 他 AI コーディングエージェント公式ドキュメント

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **A1** | **Anthropic Docs（Claude Code）：Common workflows — Run parallel sessions with worktrees**<br/>https://docs.anthropic.com/en/docs/claude-code/common-workflows | ・`claude --worktree <name>` で `.claude/worktrees/<name>/` に独立 Worktree と専用ブランチを自動生成できる。<br/>・サブエージェント定義に `isolation: worktree` を指定して隔離実行できる。 | 03, HTML, pd-05 |
| **G5** | **Google Antigravity 公式案内**<br/>https://antigravity.google/ | ・Manager View（ミッションコントロール）や複数エージェントの協調実行（`/swarm`、隔離ワークスペース `share` / `branch`）により並列タスクを統括できる。 | 03, HTML, pd-05 |
| **O1** | **OpenAI Codex 公式ドキュメント**<br/>https://openai.com/index/introducing-codex/ | ・クラウド上でタスクごとに独立したサンドボックス環境を起動し、並列で実装・テスト・PR 提案を行う構成を提供する。 | 03, HTML, pd-05 |

---

## 3. 本ガイドの「目安・設計提案」

次の項目はツールの公式制限ではなく、実務でコンフリクトとレビュー渋滞を防ぐために本ガイドが提案する**運用の目安と設計**です。

- 「1 タスク＝1 隔離環境＝1 ブランチ＝1 PR」の整理と、クラウド（方式 A）＋ VS Code 自動隔離（方式 B）の二刀流運用
- 共通土台（型定義・設定・ルーティング等）を先に 1 本直列マージする「土台先行パターン」と、Issue に所有ファイル／非対象範囲を明記するルール
- 1 人あたりの同時並列数をまず **2〜3 本** から始める目安（人間のレビュー処理能力をボトルネックとみなす判断）
- 競合解消時に「両方の PR の意図」を明示して AI へ渡すプロンプト雛形
