# sources.md — 出典一覧（knowledge-input）

`knowledge-input/` のガイド（`README.md`、`00`〜`04` 章、`interactive-guide.html`、SVG 図 10 枚）で根拠にした資料の一覧です。

- **確認日**：2026-12-03
- **方針**：公式ドキュメント・技術記事は、URL の本文で該当箇所を確かめてから使っています。ガイドなので、本文では「何が分かったか」を一言で書き、細部はここにまとめます。
- **注意**：製品の機能・名前・提供状況は変わることがあります。使う前に公式ページで最新の情報を確認してください。

---

## 1. AI への文脈（コンテキスト）の渡し方

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **C1** | **Anthropic Engineering「Effective context engineering for AI agents」（2025-09-29）**<br/>https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents | ・文脈は「限られた資源で、増やすほど効き目が落ちる」ものとして扱う（context rot、attention budget）。<br/>・**just in time**：AI は軽い手がかり（ファイルのパス、保存した検索条件、リンクなど）を持ち、実行中にツールで必要なデータを読み込む。<br/>・**組み合わせ**：一部を先に渡して速くし、残りは AI が自分で探す。Claude Code では `CLAUDE.md` を最初から文脈に入れ、glob や grep でファイルを必要なときに読む。 | 01, 04 |
| **C2** | **Anthropic「Introducing Contextual Retrieval」（2024-09-19）**<br/>https://www.anthropic.com/news/contextual-retrieval | ・知識全体が 20 万トークン（約 500 ページ）より小さければ、検索を作らずに全部をプロンプトに入れてよい。<br/>・プロンプトキャッシュで、この方法は大幅に速く安くなる。 | 01, 04 |

## 2. スキル・MCP・SDK

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **S1** | **Claude Docs「Agent Skills — Overview」**<br/>https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview | ・段階的な読み込み：名前と説明文は起動時に毎回（1 つ約 100 トークン）、`SKILL.md` の本文は使われると判断されたとき（5,000 トークン未満）、同梱のファイルやスクリプトは必要なときだけ（読まれるまでトークンを使わない）。<br/>・スクリプトは実行され、コード自体は文脈に入らず、出力だけが入る。 | 00, 01 |
| **S2** | **本リポジトリ [agent-skill/02](../agent-skill/02_layered-rules.md) と [agent-skill/info/README.md](../agent-skill/info/README.md) で確認済みの資料** | ・常時の指示（`CLAUDE.md`・`AGENTS.md` など）は「強制される設定ではなく文脈」。必ず守らせることはフック・権限・必須チェックで止める。<br/>・スキルは説明文から確率的に選ばれ、説明文が曖昧・重なると違うスキルを読むことがある。<br/>・`CODEOWNERS` とブランチの保護で、担当の承認を必須にできる。 | 00, 01, 03 |
| **P1** | **Model Context Protocol 仕様（2025-06-18 版）Resources / Tools / Prompts**<br/>https://modelcontextprotocol.io/specification/2025-06-18/server/resources<br/>https://modelcontextprotocol.io/specification/2025-06-18/server/tools<br/>https://modelcontextprotocol.io/specification/2025-06-18/server/prompts | ・**リソース**は application-driven（文脈をどう取り込むかはホストのアプリが決める）。<br/>・**ツール**は model-controlled（モデルが見つけて自動で呼べる）。<br/>・**プロンプト**は user-controlled。<br/>※ 2025-06-18 版で確認。より新しい版が出ている場合は、そちらも確認してください。 | 01, 04 |
| **A1** | **Claude Agent SDK「Modifying system prompts」**<br/>https://code.claude.com/docs/en/agent-sdk/modifying-system-prompts | ・`systemPrompt` に文字列を渡すと、既定の指示を丸ごと置き換える。<br/>・`{ type: "preset", preset: "claude_code", append: "..." }` で、Claude Code の既定の指示を保ったまま、末尾に指示を足せる。<br/>・`settingSources` の `"project"` で `CLAUDE.md` が読まれる。既定の `query()` では両方の設定元が有効なので、`CLAUDE.md` は自動で読まれる（明示的に `"project"` を外したときだけ読まれない）。 | 02 |

## 3. 検索と DB

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **D1** | **SQLite「FTS5 Extension」**<br/>https://www.sqlite.org/fts5.html | ・FTS5 は、データベースのアプリに全文検索の機能を提供する SQLite の仮想テーブルのモジュール。 | 04 |
| **D2** | **pgvector（GitHub）**<br/>https://github.com/pgvector/pgvector | ・PostgreSQL 用のオープンソースのベクトル類似検索。厳密な最近傍検索と、近似の最近傍検索に対応。 | 04 |

## 4. GitHub の機能

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **G1** | **本リポジトリ [knowledge-share/sources.md](../knowledge-share/sources.md) の G6・G7 で確認済み**（GitHub Docs：Creating an issue from a URL query ／ Syntax for GitHub's form schema） | ・URL のクエリ（`template`・`title` など）で Issue 作成画面を事前入力でき、Issue Form の自由記述欄も `id` の名前で埋められる。<br/>・Issue Form は `.github/ISSUE_TEMPLATE/` に YAML で置き、`dropdown`・`input`・`textarea`・`markdown` などの欄を持てる。 | 03 |
| **G2** | **本リポジトリ [feedback-loop/sources.md](../feedback-loop/sources.md) の G4 で確認済み**（Troubleshooting required status checks） | ・パスなどの絞り込みでスキップされたワークフローのチェックは「待機中」のまま残り、マージを止める。必須にするワークフローは絞り込まない。 | 03 |

## 5. 本リポジトリで動かして確かめたこと

- `build-context.mjs`・`checks.mjs`・`lint-knowledge.mjs`・`knowledge.test.mjs` は、Node.js 22 で、本文と同じサンプルのカード（`R-002`・`W-004`・`C-A-001`・`C-A-003`・`C-B-001`・`K-012`・`K-020`）を使って動かし、テストが合格すること、わざと誤ったカード（ID の重なり・置き場所の違い・ない検査・鍵のような文字列）でエラーになることを確かめました。
- Node.js 22 では、`node --test tests/` のようにフォルダ名を渡すとフォルダをモジュールとして読もうとして失敗し、`node --test tests/*.test.mjs` のようにファイル名のパターンを渡すと動くことを確かめました。

---

## 6. 本ガイドの「目安・設計提案」

次の項目は外部の統計や研究の結論ではなく、本ガイドが小規模チーム向けに提案する**運用の目安と設計**です。

- 情報を 4 種類（絶対・職場・顧客別・ノウハウ）に分け、強さと「選ぶ鍵」で渡し方を決める考え方
- 渡し方の 4 分類（スキル・参照の指示・ツール・注入）と、守る仕組み（検査）
- カードの欄（`id`・`kind`・`customer`・`tasks`・`strength`・`check`・`limit`・`source`・`owner`・`updated`）と、1 ルール 1 カード
- 優先順（絶対 ＞ 顧客別 ＞ 職場 ＞ ノウハウ）と、「絶対は顧客の指定でも上書きしない」
- 「ルールは鍵で選び、ノウハウは検索で探す」という分け方
- Git の Markdown → 手元の索引 → 共有 DB → クラウドの段階と、それぞれの「進む合図」
- 図や例に出てくる顧客名・数値（A 社の穴の間隔 25 mm など）は説明用の架空の例
