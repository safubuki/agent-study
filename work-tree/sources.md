# sources.md — 出典一覧（work-tree）

`work-tree/` のガイド（`README.md`、`00`〜`02` 章、`interactive-guide.html`、SVG 図 9 枚）で根拠にした公式資料の一覧です。

- **確認日**：2026-12-02
- **方針**：`git worktree` のコマンド構文・制約・復旧サブコマンドは Git 公式マニュアルに基づき、AI ツール側の統合仕様は各公式ドキュメントに基づいて記述しています。

---

## 1. Git 公式マニュアル・リリース経緯

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **G1** | **Git 公式ドキュメント：`git-worktree`**<br/>https://git-scm.com/docs/git-worktree | ・同一リポジトリ（`.git`）に複数のワーキングツリーを紐づけて管理する公式コマンド。<br/>・主要サブコマンド：`add`（`-b` / `--detach` / `--lock`）、`list`（`-v` / `--porcelain`）、`remove`（`-f`）、`prune`（`-n` / `-v`）、`repair`、`lock`、`unlock`。<br/>・同じブランチを複数の Worktree で同時にチェックアウトすることは競合防止のため原則禁止されている。<br/>・手動でフォルダ削除した際の管理台帳残骸は `prune`、手動移動時のリンク不整合は `repair` で復旧する。 | 00, 01, 02, HTML, wt-01, wt-trap-01〜04, wt-04, wt-05 |
| **H1** | **Git 2.5 リリース経緯（2015 年 7 月）および AI エージェント時代の Worktree 再評価知見**<br/>https://github.blog/open-source/git/git-2-5-including-multiple-worktrees-and-triangular-workflows/ | ・`git worktree` は 2015 年 7 月の Git 2.5 で導入された標準機能。<br/>・Git 履歴は共有されるが、`node_modules` や `.env` などの未追跡ファイルは自動共有されず、ローカルポートや共有 DB は隔離されないため並列実行時は配慮が必要。 | 00, 01, wt-trap-05 |

---

## 2. AI ツールによる自動 Worktree 管理（公式ドキュメント）

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **V1** | **Visual Studio Code Docs：GitHub Copilot agents / Git worktree isolation**<br/>https://code.visualstudio.com/docs/copilot/overview | ・VS Code の Copilot バックグラウンドセッション等で Worktree Isolation を選ぶと、専用ブランチと別フォルダが自動生成され、メインワークスペースを汚さず並行開発できる。 | 00, 02, wt-05 |
| **A1** | **Anthropic Docs（Claude Code）：Run parallel sessions with worktrees**<br/>https://docs.anthropic.com/en/docs/claude-code/common-workflows | ・`claude --worktree <name>` やサブエージェントの `isolation: worktree` により Worktree を自動作成・整理でき、未追跡設定ファイルの引き継ぎ（`.worktreeinclude`）等の配慮がある。 | 00, 01, 02, wt-05 |

---

## 3. 本ガイドの「目安・設計提案」

次の項目は Git の必須仕様ではなく、混乱や事故を防ぐために本ガイドが提案する**運用の目安とルール**です。

- 手動で作成する場合は必ず親リポジトリの「外（兄弟フォルダ `../repo-feat-a`）」に置くルール
- ローカルでブランチ切替マージを試みず、「追加 Worktree から push → GitHub PR でマージ → `remove` ＋ `branch -d`」を標準サイクルにする設計
- 2026 年時点での優先順位提案（① クラウド隔離 → ② IDE / AI の自動 Worktree 管理 → ③ 手動 Worktree または別フォルダ Clone）
- 手動で状態がわからなくなった際に AI へ `git worktree list -v` と `git branch -vv` の診断だけを先に依頼する安全プロンプト
