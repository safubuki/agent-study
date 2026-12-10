# sources.md — 出典一覧（feedback-loop）

`feedback-loop/` のガイド（`README.md`、`00`〜`04` 章、`interactive-guide.html`、SVG 図 13 枚）で根拠にした資料の一覧です。

- **確認日**：2026-12-03
- **方針**：公式ドキュメント・本人の記事は、URL の本文で該当箇所を確かめてから使っています。ガイドなので、本文では「何が分かったか」を一言で書き、細部はここにまとめます。
- **注意**：製品の機能・名前・提供状況は変わることがあります。使う前に公式ページで最新の情報を確認してください。

---

## 1. 失敗から学ぶ・再発を防ぐ考え方

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **P1** | **Google SRE Book, Chapter 15「Postmortem Culture: Learning from Failure」**<br/>https://sre.google/sre-book/postmortem-culture/ | ・ポストモーテムは、障害・影響・対応・根本原因と、**再発を防ぐためのフォローアップ**を書いた記録。<br/>・**人やチームを責めずに**、寄与した原因を探す（blameless）。<br/>・効果のある予防策を実行して、再発の可能性や影響を減らすことが主な目的。 | 00, 01 |
| **P2** | **トヨタ自動車「トヨタ生産方式」**<br/>https://global.toyota/jp/company/vision-and-philosophy/production-system/ | ・「ニンベンのついた自働化」：異常がわかる、異常で止まる、異常で止める。機械が自ら異常を検知して止まり、異常を見える化する。<br/>・なお「ポカヨケ」（間違えようのない仕組み）はこのページには出てこないが、ものづくりの現場で広く使われる言葉として本ガイドで用いている。 | 00, 01（はしご 4・5 段の発想） |

## 2. AI の評価とエラー分析

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **A1** | **Anthropic Engineering「Demystifying evals for AI agents」（2026-01-09）**<br/>https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents | ・能力を測る評価（capability evals）は低い合格率から始まり、**回帰評価（regression evals）はほぼ 100% の合格率を保ち、後戻りを防ぐ**。<br/>・**利用者が報告した失敗をテストケースにする**と、実際の使われ方を反映できる。<br/>・**実際の失敗から集めた 20〜50 件**の簡単なタスクで始めればよい。<br/>・自動の評価は、エージェントの変更やモデルの更新のたびに **CI/CD で回す**と特に役立つ。<br/>・採点が正しく働いているかは、**やり取りの記録と採点を実際に読まないと分からない**。 | 00, 02, 03, 04, HTML |
| **A2** | **Hamel Husain「A Field Guide to Rapidly Improving AI Products」（2025-03-24）**<br/>https://hamel.dev/blog/posts/field-guide/ | ・まず実際の記録を読み、失敗ごとにメモを書き、種類ごとに件数を数える（エラー分析）。 | 00, 02 |
| **A3** | **本リポジトリ [agent-skill/01](../agent-skill/01_skill-management-loop.md) と [info/README.md](../agent-skill/info/README.md) で確認済みの資料**<br/>（SkillsBench 2026、ACE 2025、Anthropic「How we use skills」、agentskills.io） | ・実データなしに AI が自分で書いたスキルは平均で効果がなかった（SkillsBench）。<br/>・全文の書き直しをくり返すと細部が失われる。項目ごとに差分で足すほうがよい（ACE）。<br/>・強いスキルの多くは、数行と 1 つの落とし穴から育った。 | 00, 01, 03 |

## 3. AI ツールの記憶と指示ファイル

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **M1** | **Claude Code Docs「How Claude remembers your project」**<br/>https://code.claude.com/docs/en/memory | ・`CLAUDE.md`（人が書く。バージョン管理でチームと共有できる）と、自動メモリ（Claude が自分で書く）の 2 つでセッションをまたいで知識を持ち越す。<br/>・自動メモリはリポジトリごとで、手元の PC に保存される（Git では共有されない）。<br/>・どちらも**強制される設定ではなく文脈**として扱われる。 | 00 |
| **M2** | **GitHub Docs「About Copilot Memory」**<br/>https://docs.github.com/en/copilot/concepts/agents/copilot-memory | ・リポジトリについての事実（協力者と共有）と、個人の好みを覚える。<br/>・使われないと既定で 90 日で消える（組織は 7〜180 日に設定できる）。<br/>・Copilot のコードレビュー、cloud agent、CLI などで使われる。有料の Copilot プランで使える。 | 00 |
| **M3** | **本リポジトリ [agent-skill/info/README.md](../agent-skill/info/README.md) で確認済みの資料**（GitHub Docs・GitHub Changelog） | ・Copilot のコードレビューは `copilot-instructions.md`（2025-08 正式版）、パス別の指示ファイル（2025-09）、`AGENTS.md`（2026-06）に対応。パス別の指示は VS Code のコードレビューでは使われない。<br/>・スキルの `disable-model-invocation: true` で、人が `/名前` で呼んだときだけ使う手動専用にできる。 | 02, 03 |

## 4. GitHub の機能

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **G1** | **GitHub Docs：REST API endpoints for pull request review comments — List review comments in a repository**<br/>https://docs.github.com/en/rest/pulls/comments | ・`GET /repos/{owner}/{repo}/pulls/comments` で、リポジトリの全 PR のレビューコメントを一覧できる。<br/>・`since`（この日時以降に更新されたもの）、`per_page`（最大 100）などで絞れる。 | 02, 03, HTML |
| **G2** | **GitHub Docs：Events that trigger workflows**<br/>https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows | ・`schedule`：cron で定期実行。デフォルトブランチだけで動き、時刻は UTC が既定。最短 5 分ごと。混雑時は遅れることがある。<br/>・`pull_request_review`（submitted・edited・dismissed）、`pull_request_review_comment`（created・edited・deleted）、`issues`（closed など）でも起動できる。<br/>・フォークからの PR では `GITHUB_TOKEN` が読み取り専用になり、シークレットは渡らない。 | 03 |
| **G3** | **GitHub Docs：Triggering a workflow from a workflow**<br/>https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/trigger-a-workflow | ・`GITHUB_TOKEN` で行った操作は、原則として新しいワークフローを起動しない（`workflow_dispatch`・`repository_dispatch` は例外）。 | 03 |
| **G4** | **GitHub Docs：Troubleshooting required status checks**（Handling skipped but required checks）<br/>https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/collaborating-on-repositories-with-code-quality-features/troubleshooting-required-status-checks | ・パス・ブランチの絞り込みやコミットメッセージでスキップされたワークフローのチェックは「Pending（待機中）」のまま残り、マージを止める。対策は「スキップされうるワークフローを必須にしない」。 | 03 |
| **G5** | **GitHub Docs：Start Copilot sessions（GitHub Copilot cloud agent）**<br/>https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions | ・Copilot cloud agent は、Issue などからセッションを始め、変更を作って PR を開く。 | 03 |
| **G6** | **GitHub CLI 公式マニュアル：`gh issue create`**（本環境の `gh` 2.98 のヘルプで確認） | ・`--assignee "@copilot"` で Copilot を担当者にできる（GitHub Enterprise Server では使えない）。 | 03 |

## 5. Claude Code の GitHub Actions

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **C1** | **anthropics/claude-code-action（README・docs/usage.md）**<br/>https://github.com/anthropics/claude-code-action | ・例では `anthropics/claude-code-action@v1` を使う。入力は `prompt`・`claude_args`・`anthropic_api_key` など。<br/>・`@claude` の呼びかけだけでなく、`prompt` を明示した自動化の実行にも対応。<br/>・Claude Code で `/install-github-app` を実行すると設定できる（リポジトリ管理者が必要）。 | 03 |

## 6. 観測・評価ツール

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **O1** | **Langfuse Docs**<br/>https://langfuse.com/docs<br/>https://langfuse.com/docs/observability/features/user-feedback | ・オープンソースで、自分のサーバーで動かせる。<br/>・利用者のフィードバックは「スコア」としてトレースに紐づけて記録する。<br/>・AI による採点（LLM-as-a-judge）、コードでの評価、データセットでの評価・実験、注釈キューがある。 | 04 |

---

## 7. 本ガイドの「目安・設計提案」

次の項目は外部の統計や研究の結論ではなく、本ガイドが小規模チーム向けに提案する**運用の目安と設計**です。

- 5 つの部品（気づく・記録する・直す・確かめる・仕組みにする）という分け方
- 6 段の「再発防止のはしご」と、段の決め方（初回は 2＋3 段、くり返したら 1 段上げる、被害が大きいものは 4〜5 段）
- 教訓カード（1 教訓 1 ファイル、`level`・`sources`・`applied_to`）の形
- 週 1 回 30 分、レビュー指摘のトップ 3 を直す、という目安
- 自動にするのは「集める・まとめる・案を出す・確かめる」まで、採用は人が PR で決めるという分担
- 手 → 手元 → GitHub → 社内 → クラウドの段階と、それぞれの「進む合図」
- 図 fl-04 の「同じミスの回数」はイメージで、実測値ではない
- 図の中の件数・点数・合格数（fl-05 の「23 件」「5 件 → 1 件」、fl-09 の「0.2」「41 / 50」「48 / 50」など）は、流れを説明するための例で、実測値ではない
- 図の題材（CAD AI アプリ、教訓 L-012・L-013、PR #41 など）は、本ガイドの説明用の架空の例
