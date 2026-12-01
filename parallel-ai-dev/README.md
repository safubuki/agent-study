# パラレル AI 開発（Parallel AI Dev）実践ガイド — GitHub Copilot 主体で機能 A・B・C を安全に同時開発する

**「AI セッションを複数開いても、結局 1 つのフォルダを触るので直列でしか進められない…」を卒業しよう。**  
会社で主体的に使っている **GitHub Copilot（Copilot cloud agent ＋ VS Code 自動 Worktree 隔離 ＋ Codespaces）** を軸に、複数の機能開発を **互いに衝突させず同時並行で進め、PR 経由で安全にマージする** ための設計・手順・コンフリクト対策をまとめた実践ガイドです。  
※ **Copilot cloud agent** は、旧称「Copilot coding agent」と同じものです（2026 年春に改称）。2026 年 10 月 28 日からは、Copilot のクラウド実行が「**Copilot in the cloud**」に統合されています（[01 章](01_github-copilot-parallel-playbook.md)）。

![1フォルダでの衝突と、隔離環境によるパラレルAI開発の対比図](assets/pd-01-serial-vs-parallel.svg)

> [!TIP]
> **まず触ってわかる！ブラウザで開く動的ガイド（ビルド・外部通信不要）**
> - **[パラレル AI 開発 わかる動的ガイド（interactive-guide.html）](interactive-guide.html)**（図も表示する場合はこのフォルダごと利用してください）
>   - 4 つの隔離方式比較、**あなたの現場に合う方式診断（具体的な手順図＆最初のプロンプト付き）**、**並列タスク指示書＆競合チェック自動ジェネレーター**、4 大 AI ツール仕組み図＆Swarm との違い、AI へ貼るだけ汎用プロンプト 4 選を収録！
>
> **30 秒でわかる要点（4 つの設計原則）**
> 1. **大原則は「1 タスク＝1 隔離環境＝1 ブランチ＝1 PR」**：AI セッションだけを増やしても同じフォルダでは上書き衝突が起きる。作業場所そのものを分けるのが並列化の鍵。
> 2. **GitHub Copilot の本命は「クラウド自律実行 ＋ VS Code 自動隔離」の二刀流**：仕様が明確なタスクはクラウド（**Copilot cloud agent**）へ 2〜3 本同時投入し、手元で動作確認したいタスクは VS Code の **Worktree Isolation** で隔離実行する。
> 3. **コンフリクトは「分割の順番」で 8 割防げる**：共通の型・設定・土台は先に直列で 1 本マージし、個別機能は編集対象ファイルを分けてから並列化する。
> 4. **万が一コンフリクトしても AI に「両方の意図」を渡して解消する**：マージはできた順に 1 本ずつ行い、競合が出たら両方の Issue の目的を AI に伝えて統合＋テスト実行させ、最後に人が差分を承認する。

---

## 今週やること（最短ルート）

1. **クラウド並列の土台を用意する**（[01 章](01_github-copilot-parallel-playbook.md)）：リポジトリに `.github/workflows/copilot-setup-steps.yml` を置き、依存インストールを自動化しておく（この YAML が使われるのは GitHub Actions 環境で動くセッション）。
2. **独立した 2 つの Issue を用意する**（[02 章](02_conflict-free-split-and-merge.md)）：編集ファイルが被らない小さなタスク A・B を選び、完了条件と対象範囲を明記する。
3. **2 並列で着工し、1 本ずつマージする**：Copilot cloud agent に Issue A・B を同時アサイン（または VS Code の Worktree Isolation で 2 セッション起動）し、届いた PR を 1 本ずつレビュー＆マージする。
4. **並列数はまず 2〜3 本に抑える**：人間のレビューが詰まらない範囲で回す（[github-prj](../github-prj/README.md) の WIP 上限と連動）。

---

## どこから読むか（目的別マップ）

| 知りたいこと | 読むファイル | 主な内容 |
|---|---|---|
| **まず触って方式診断・並列＆コンフリクト解消を体験したい** | [interactive-guide.html](interactive-guide.html) | 4 方式比較、現場診断、機能 A・B・C 並列＆競合解消デモ、雛形コピー |
| **なぜ 1 フォルダ並列は失敗するのか、どんな隔離方式があるか知りたい** | [00. 全体像：直列の壁と 4 つの隔離方式](00_why-serial-fails-and-isolation.md) | 衝突の原因、1 タスク 1 環境の原則、クラウド／Worktree／Codespaces／別クローン比較 |
| **GitHub Copilot を使って具体的にどう並列開発するか知りたい** | [01. GitHub Copilot パラレル開発実践ガイド](01_github-copilot-parallel-playbook.md) | cloud agent（クラウド実行環境・`copilot-setup-steps.yml`・ファイアウォール）、VS Code Worktree Isolation、Codespaces |
| **コンフリクトを起こさない分割と、起きたときの AI 解消法を知りたい** | [02. コンフリクトを防ぐ分割設計と安全マージ](02_conflict-free-split-and-merge.md) | 土台先行パターン、所有ファイル分離、順次マージ手順、AI 競合解消のコツ、並列数の目安 |
| **Antigravity や Claude Code・Codex との違いや雛形がほしい** | [03. 他 AI ツール比較＆コピペ雛形集](03_cross-tool-comparison-and-templates.md) | Copilot / Antigravity / Claude Code / Codex の並列機能比較、`copilot-setup-steps.yml`・プロンプト雛形 |
| **公式ドキュメントの出典を確認したい** | [sources.md](sources.md) | GitHub Docs・VS Code・Anthropic・Google・OpenAI 公式資料の確認済み一覧と本ガイドの運用目安 |

---

## 収録ベクター図解（SVG 全 7 枚）

| 図 | テーマ | 主な収録章 |
|---|---|---|
| [pd-01](assets/pd-01-serial-vs-parallel.svg) | **直列の壁 vs 隔離並列**：なぜ 1 フォルダでは衝突するか、「1 タスク＝1 環境＝1 PR」の原則 | README / 00 |
| [pd-02](assets/pd-02-four-isolation-modes.svg) | **4 つの隔離方式**：Copilot クラウド / VS Code Worktree / Codespaces / 別クローン比較 | 00 / 01 |
| [pd-06](assets/pd-06-how-to-start-steps.svg) | **方式別・最初の行動 4 ステップ**：選んだ方式で「今日何をすればいいか」を 2×2 で図解 | 01 / HTML |
| [pd-03](assets/pd-03-copilot-cloud-flow.svg) | **Copilot クラウド並列フロー**：Issue A・B・C → Actions 一時環境 × 3 → Draft PR × 3 → 順次マージ | 01 |
| [pd-04](assets/pd-04-conflict-prevention-merge.svg) | **競合ゼロ分割＆AI 解消**：共通土台を先に 1 本 → ファイル分離で並列 → 1 本ずつマージ＆AI 競合解消 | 02 / HTML |
| [pd-07](assets/pd-07-four-tools-architecture.svg) | **4 大 AI ツール仕組み図＆Swarm との違い**：Copilot / Codex / Claude Code / Antigravity の隔離と合流 | 03 / HTML |
| [pd-05](assets/pd-05-agent-landscape.svg) | **主要 AI ツール一覧マップ**：クラウド・ローカル機能と強みの早見表 | 03 |

---

## 関連ガイド（このリポジトリ内）

- [work-tree/README.md](../work-tree/README.md) — ローカル隔離の土台となる **Git Worktree** の仕組み・過去にごちゃごちゃした原因・今どきの安全な付き合い方
- [github-prj/README.md](../github-prj/README.md) — 並列開発の入口となる Issue 設計・Projects カンバン・WIP 上限・PR 自動クローズ連動
- [copilot-fusion/README.md](../copilot-fusion/README.md) — VS Code の Copilot ハーネスと複数モデル協調の基礎

---

## フォルダ構成

```text
parallel-ai-dev/
├─ README.md                                  ← この全体案内
├─ 00_why-serial-fails-and-isolation.md       ← 直列の壁と「隔離」4 方式の全体像
├─ 01_github-copilot-parallel-playbook.md     ← GitHub Copilot 主体のクラウド＆VS Code 並列手順
├─ 02_conflict-free-split-and-merge.md        ← コンフリクト防止の分割術と AI 競合解消マージ
├─ 03_cross-tool-comparison-and-templates.md  ← Antigravity / Claude Code / Codex 比較＆雛形 3 種
├─ sources.md                                 ← 公式ドキュメント出典一覧と運用目安の区別
├─ interactive-guide.html                     ← 4 方式比較・現場診断・並列＆競合解消デモ付き動的ガイド
└─ assets/                                    ← 説明用ベクター図解（SVG 全 7 枚）
```
