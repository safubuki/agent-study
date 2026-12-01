# sources.md — 出典一覧（work-tree）

`work-tree/` のガイド（`README.md`、`00`〜`02` 章、`interactive-guide.html`、SVG 図 9 枚）で根拠にした公式資料の一覧です。

- **確認日**：2026-12-02
- **方針**：`git worktree` のコマンド構文・制約・復旧サブコマンドは Git 公式マニュアルに基づき、AI ツール側の統合仕様は各公式ドキュメントに基づいて記述しています。
- **2026-12-02 の見直し**：2015 年の GitHub Blog（旧 H1）に書かれていない内容（未追跡ファイル・ポート・AI 時代の再評価）をこの記事の出典としていた誤りを修正しました。歴史は Git 公式リリースノート、現在の注意点は最新の公式マニュアル（Git 2.56）と各ツールの現行ドキュメントに差し替えています。

---

## 1. Git 公式マニュアル・リリースノート

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **G1** | **Git 公式ドキュメント：`git-worktree`（最新版。2.56.0 / 2026-09-28 更新）**<br/>https://git-scm.com/docs/git-worktree | ・同一リポジトリ（`.git`）に複数のワーキングツリーを紐づけて管理する公式コマンド。追加した Worktree の `.git` はリポジトリを指すファイル。<br/>・主要サブコマンド：`add`（`-b` / `--detach` / `--lock`）、`list`（`-v` / `--porcelain`）、`remove`（`-f`）、`prune`（`-n` / `-v`）、`repair`、`lock`、`unlock`、`move`。<br/>・別の Worktree でチェックアウト中のブランチを `add` しようとすると、既定で拒否される（`--force` で上書き可能）。<br/>・`git worktree remove` を使わずにフォルダを消すと管理ファイルが残る（`list` では `prunable` と表示）。`prune` で掃除するか、`gc.worktreePruneExpire` に従って自動で削除される。手動移動時のリンク不整合は `repair` で直す。<br/>・BUGS 節：「Multiple checkout in general is still experimental, and the support for submodules is incomplete. It is NOT recommended to make multiple checkouts of a superproject.」<br/>・リポジトリの中に Worktree を作ること（入れ子）を禁止・非推奨とする記述はない。 | 00, 01, 02, HTML, wt-01, wt-trap-01〜04, wt-04, wt-05 |
| **H1** | **Git 公式リリースノート（2.5.0 / 2.7.0 / 2.10.0 / 2.29.0 / 2.48.0）**<br/>https://github.com/git/git/blob/master/Documentation/RelNotes/2.5.0.adoc<br/>https://github.com/git/git/blob/master/Documentation/RelNotes/2.7.0.adoc<br/>https://github.com/git/git/blob/master/Documentation/RelNotes/2.10.0.adoc<br/>https://github.com/git/git/blob/master/Documentation/RelNotes/2.29.0.adoc<br/>https://github.com/git/git/blob/master/Documentation/RelNotes/2.48.0.adoc<br/>（参考：GitHub Blog「Git 2.5, including multiple worktrees and triangular workflows」2015-07-29 https://github.blog/open-source/git/git-2-5-including-multiple-worktrees-and-triangular-workflows/ ） | ・2.5.0（2015 年 7 月）：git-new-workdir に代わる機能として導入。「Consider this as still an experimental feature; its UI is still likely to change.」と明記（2015 年の GitHub Blog も「experimental」と記載）。<br/>・2.7.0：`list` サブコマンドを追加。<br/>・2.10.0：`prune` から守るロックを作成・削除するコマンド（`lock` / `unlock`）を追加。<br/>・2.29.0：手動で移動した Worktree やリポジトリを直す `repair` サブコマンドを追加。<br/>・2.48.0：Worktree とリポジトリのリンクに相対パスを使えるようにし、古い Git が誤読しないための拡張を導入。 | 00 |

---

## 2. AI ツールによる自動 Worktree 管理（公式ドキュメント）

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **V1** | **Visual Studio Code Docs：Work with agents in worktrees**<br/>https://code.visualstudio.com/docs/agents/run/worktrees | ・エージェントセッションで Worktree 分離を選ぶと、別の作業ディレクトリとブランチで編集が行われ、メインの作業フォルダを汚さず並行開発できる。<br/>・新しい Worktree はベースブランチのコミット済みファイルから作られ、未コミット変更・未追跡ファイルは入らない。依存やローカル設定などの `.gitignore` 対象も既定では入らない。<br/>・Worktree が分けるのは作業ファイルで、PC や外部サービスへのアクセスは分けない。 | 00, 01, 02, wt-05 |
| **A1** | **Claude Code Docs：Worktrees ／ Subagents**<br/>https://code.claude.com/docs/en/worktrees<br/>https://code.claude.com/docs/en/sub-agents | ・`claude --worktree <name>` で、リポジトリ直下の `.claude/worktrees/<name>/` に Worktree とブランチを自動作成する（リポジトリの中に作る方式）。公式は `.claude/worktrees/` を `.gitignore` に追加するよう案内している（未追跡として表示されないようにするため）。<br/>・終了時に変更がなければ自動で削除され、変更があれば残すか確認される。<br/>・`.worktreeinclude` に書いた gitignore 対象ファイル（`.env` 等）は新しい Worktree へコピーされる。<br/>・サブエージェントの `isolation: worktree` で一時 Worktree による隔離実行ができる。 | 00, 01, 02, HTML, wt-05 |
| **O1** | **OpenAI Codex Docs：Git worktrees（Codex アプリ）**<br/>https://learn.chatgpt.com/docs/environments/git-worktrees | ・Codex アプリは Worktree スレッドで Git worktree を使い、同じプロジェクトで複数の独立したチャットを互いに干渉させずに進められる。 | 00 |
| **AG1** | **Google Antigravity Docs：Custom subagents**<br/>https://antigravity.google/docs/subagents/ | ・サブエージェントの作業空間は `inherit`（親と同じ）／`branch`（独立した Git worktree）／`share`（ディレクトリ共有）から選べる。 | 00 |

---

## 3. 本ガイドの「目安・設計提案」

次の項目は Git の必須仕様ではなく、混乱や事故を防ぐために本ガイドが提案する**運用の目安とルール**です。

- 手動で作成する場合は親リポジトリの「外（兄弟フォルダ `../repo-feat-a`）」に置くのが一番シンプルというおすすめ（中に置く場合は `.gitignore` で除外する）
- サブモジュールを使うリポジトリでは Worktree を避けるか十分に検証してから使う、という注意（公式マニュアル BUGS 節に基づく本ガイドの判断）
- ローカルでブランチ切替マージを試みず、「追加 Worktree から push → GitHub PR でマージ → `remove` ＋ `branch -d`」を標準サイクルにする設計
- 2026 年時点での優先順位提案（① クラウド隔離 → ② IDE / AI の自動 Worktree 管理 → ③ 手動 Worktree または別フォルダ Clone）
- 手動で状態がわからなくなった際に AI へ `git worktree list -v` と `git branch -vv` の診断だけを先に依頼する安全プロンプト
