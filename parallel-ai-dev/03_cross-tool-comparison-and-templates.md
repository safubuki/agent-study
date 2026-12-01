# 03. 他 AI エージェント比較 ＆ コピペ雛形集

会社では **GitHub Copilot** を主体に使いながら、世の中の他の AI コーディング環境（**Google Antigravity / Gemini**、**Claude Code**、**OpenAI Codex**）がどうパラレル開発を実現しているかも知っておくと、ツールの進化や将来の選択肢が見渡せます。

![主要AIコーディングツール4種のパラレル開発アプローチ比較](assets/pd-05-agent-landscape.svg)

---

## 1. 主要 AI エージェント 4 種のパラレル開発アプローチ比較

どの製品も根底の設計は共通しており、**「クラウド上に独立環境を作る」** か **「ローカルで Git Worktree 等の隔離作業空間を自動生成する」** かのどちらか（または両方）を採用しています（[sources.md](sources.md) G1, V1, A1, O1, G5）。

| AI ツール | クラウド並列の仕組み | ローカル並列の仕組み | 強み・特徴 |
|---|---|---|---|
| **GitHub Copilot**<br/>（★会社導入の本命） | **Copilot Coding Agent**（GitHub Actions 一時環境で並列実装→ドラフト PR）＋ **Codespaces** | **VS Code Worktree Isolation**（バックグラウンドセッションごとに自動 Worktree 作成） | Issue・PR・Actions・ファイアウォール・組織権限とネイティブ統合。会社環境で最も導入しやすい |
| **Google Antigravity**<br/>（Gemini ベース） | エージェント群の統合管理 | **Manager View（ミッションコントロール）**・`/swarm`・サブエージェントの **`workspace: "share"` / `"branch"`** 自動隔離 | 複数エージェントを 1 画面から並列統括する設計が最初から組み込まれている。ブラウザ検証等も含めた協調が強み |
| **Claude Code**<br/>（Anthropic） | リモート／CI 実行連携 | **`claude --worktree <名前>`**（`.claude/worktrees/` 自動管理）、サブエージェントの **`isolation: worktree`**、`/batch` | CLI での精緻な隔離と自動クリーンアップ、`.worktreeinclude` による未追跡ファイル引き継ぎなど実務配慮が細かい |
| **OpenAI Codex** | **Codex Cloud**（タスクごとに独立したクラウドサンドボックスで並列実行・PR 提案） | **Codex CLI / アプリ**の並列タスク管理 | Web 上から複数タスクを一括投入し、差分・テスト結果を見ながら PR 化できる |

### 会社での現実的な結論
すでに GitHub と GitHub Copilot の契約・セキュリティ統制が整っている企業であれば、**まずは GitHub Copilot の「Coding Agent（クラウド並列）＋ VS Code Worktree Isolation（手元並列）」を使い倒すのが最もコスト・セキュリティ・学習曲線のバランスに優れています**。

---

## 2. コピペですぐ使える実践雛形 3 種

### 雛形①：Copilot Coding Agent 用セットアップ（`.github/workflows/copilot-setup-steps.yml`）

クラウド上で Copilot がテストやビルドを確実に通せるようにするための公式セットアップ定義です（Node.js プロジェクトの例。Python 等に合わせて書き換えてください）（[sources.md](sources.md) G2）。

```yaml
name: "Copilot Setup Steps"

on:
  workflow_dispatch:

jobs:
  # ジョブ名は必ず copilot-setup-steps に固定する（公式仕様）
  copilot-setup-steps:
    runs-on: ubuntu-latest
    steps:
      - name: リポジトリをチェックアウト
        uses: actions/checkout@v4

      - name: Node.js 環境をセットアップ
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: 依存パッケージをインストール
        run: npm ci
```

---

### 雛形②：並列着工前のタスク依頼ブリーフ（Issue 本文テンプレート）

機能 A・B・C を並列投入する前に、各 Issue にこの 4 項目を書いておくとコンフリクトと手戻りが激減します。

```markdown
## 1. 目的（なぜやるか）
（例）出力画面に CSV エクスポートボタンを追加する（お客様の声 #101）。

## 2. 完了条件（Acceptance Criteria）
- [ ] エクスポートボタン押下で UTF-8（BOM 付き）CSV がダウンロードされる
- [ ] 単体テスト（`npm test`）がすべて通る

## 3. 編集してよい範囲（このタスクの所有ファイル）
- `src/features/export/*`（新規作成・変更 OK）
- `tests/export.test.ts`（新規作成 OK）

## 4. 今回触らない範囲（他タスクとの競合防止）
- `package.json` / `src/shared/*` / 他機能の画面ファイルは変更しない
- 既存コードの無関係なフォーマット整形は行わない
```

---

### 雛形③：コンフリクト発生時に AI へ渡す安全解消プロンプト

PR を順次マージする途中で競合が発生したときに、Copilot Chat や PR コメントへそのまま貼って使えます。

```text
最新 main を取り込んだ結果、マージコンフリクトが発生しました。
以下の「両方の変更意図」をどちらも損なわないようにコンフリクトを解消してください。

- main 側の変更意図（先にマージ済みの PR #A）：〇〇機能の追加
- このブランチの変更意図（今回の PR #B）：△△機能の追加

手順：
1. 競合しているファイルを確認し、両方の意図が両立するように統合する。
2. 競合マーカー（<<<<<<< / ======= / >>>>>>>）が残っていないことを確認する。
3. テスト・ビルドコマンドを実行して全件パスすることを確かめる。
4. どのように統合したか、影響箇所を日本語で 3 行で要約する。
```

---

▶ 出典の確認：[sources.md — 公式ドキュメント出典一覧と運用目安の区別](sources.md)  
▶ 続けて読む：[work-tree ガイド（Git Worktree の仕組み・過去の混乱原因・今どきの付き合い方）](../work-tree/README.md)
