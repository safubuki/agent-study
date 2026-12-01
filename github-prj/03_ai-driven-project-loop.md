# 03. AI 連携による超高速プロジェクト運用＆コピペ雛形集

GitHub に課題・コード・ボードを集約した真価は、**AI と直結させた瞬間** に発揮されます。人間が「優先度と完了条件」を決め、AI が「分解・実装・PR 作成・状態更新」を担うことで、少人数でも驚くほど速く、しかも進捗が常に最新に保たれた開発サイクルが回ります。

![人間とAIが連携してGitHub Projectsと開発を回す3つの連携ルート](assets/gp-06-ai-workflow.svg)

---

## 1. AI と GitHub をつなぐ 3 つの公式ルート

開発スタイルや会社のセキュリティポリシーに合わせて、次の 3 つを使い分け（または併用）します（[sources.md](sources.md) G11, G12）。

| ルート | 仕組み | 向いている場面 | メリット・注意点 |
|---|---|---|---|
| **① Copilot Coding Agent**<br/>（クラウド非同期） | Issue の Assignee（担当者）に `copilot` を割り当てるだけで、クラウド環境で実装・テスト・ドラフト PR 作成まで自律実行 | 定型的なバグ修正、UI 微調整、テスト追加、複数 Issue の同時並行処理 | PC を占有しない。PR コメントで `@copilot` に修正依頼して反復できる。利用には対応プラン・組織での有効化が必要 |
| **② GitHub MCP Server**<br/>（IDE からの直接操作） | **MCP（Model Context Protocol：AI と外部ツールをつなぐ共通規格）** 経由で、VS Code 等の AI チャットから Issue・PR・リポジトリを直接読み書き | 手元で対話しながら Issue を整理・子課題分解し、そのまま実装→PR 作成まで行いたいとき | ブラウザを行き来せず IDE 内で完結。読み取り・書き込みの権限範囲（スコープ）を最小限に絞って使う |
| **③ GitHub CLI（`gh`）＋ ルール** | AI がターミナルから `gh issue` / `gh pr` / `gh project item-edit` を実行。`.github/copilot-instructions.md` に手順を明記 | 細かいプロジェクト項目（カスタム Status や Priority）まで自動で確実に更新したいとき | 既存環境で最も導入しやすい。Projects 操作には `gh auth refresh -s project` 権限が必要 |

---

## 2. 超高速開発の 1 サイクル（標準フロー）

1. **起票＆整理（人＋AI）**：顧客や社内の声を Issue Form で起票。大きな要望は AI に「この親 Issue を 1〜2 時間で終わる Sub-issues に分解し、完了条件と対象ファイルの案を作って」と依頼する。
2. **優先度決定（人）**：`Priority board` で「誰からの声か（`voice:customer` 等）」と `Issue Type` を見ながら優先順位を決め、着手する分だけ `Ready` 列へ動かす。
3. **着工＆実装（AI）**：
   - 独立した小粒な Issue は `copilot` にアサイン（クラウド並列）、複雑な設計を伴う Issue はローカルの Copilot / MCP で対話しながら実装する。
   - 着手時に Status を `In progress` へ更新。
4. **PR 作成＆レビュー依頼（AI）**：
   - AI がテストを通したうえで PR を作成し、本文に必ず **`Closes #番号`** を記載する。
   - Status を `In review` へ移動（WIP 上限によりレビュー待ちの滞留もすぐわかる）。
5. **レビュー＆マージ（人）**：
   - 人が差分と動作確認をチェックし、問題なければマージ（修正が必要なら PR にコメント）。
   - **マージした瞬間に Issue 自動クローズ → Projects 自動で `Done` → Insights に即反映**！

---

## 3. コピペですぐ使える実践雛形 4 種

### 雛形①：Issue Form（`.github/ISSUE_TEMPLATE/work-item.yml`）

「誰からの声か」「完了条件」「やらないこと」を漏れなく集めるフォームです。リポジトリの `.github/ISSUE_TEMPLATE/work-item.yml` に置くだけで有効になります（[sources.md](sources.md) G3）。

```yaml
name: 課題・要望の起票（共通フォーム）
description: バグ報告・機能要望・開発タスクを分かりやすく登録します
body:
  - type: dropdown
    id: voice
    attributes:
      label: 誰からの声か（要望の出所）
      description: 優先度判断の根拠になります
      options:
        - お客様・外部ユーザー（voice:customer）
        - 社内メンバー・営業・サポート（voice:internal）
        - 開発チーム改善・技術的負債（voice:dev）
    validations:
      required: true

  - type: textarea
    id: background
    attributes:
      label: 背景・困っていること
      placeholder: 誰がどの場面で何に困っているかを 2〜3 行で書いてください
    validations:
      required: true

  - type: textarea
    id: acceptance
    attributes:
      label: 完了条件（Acceptance Criteria）
      description: 何が確認できたら Done かをチェックリストで書きます（AI への指示書にもなります）
      value: |
        - [ ] （例）〇〇画面で△△ボタンを押すと□□が表示される
        - [ ] （例）既存テストがすべて成功する
    validations:
      required: true

  - type: textarea
    id: out_of_scope
    attributes:
      label: 今回やらないこと（スコープ外）
      placeholder: 関連するが別 Issue に分ける内容があれば記載してください
```

---

### 雛形②：迷わないラベル設計表（声・領域・状態）

Issue の種別（`Bug` / `Feature` / `Task`）は **Issue Types** に任せ、ラベルは次の 3 グループ・計 10 個前後に絞ります。

| グループ | ラベル名 | 推奨色 | 用途 |
|---|---|---|---|
| **誰の声か** | `voice:customer` | `#d97706`（琥珀） | お客様・外部ユーザーからの声 |
| **誰の声か** | `voice:internal` | `#0f766e`（青緑） | 社内ユーザー・営業・サポートの声 |
| **誰の声か** | `voice:dev` | `#475569`（灰青） | 開発チーム発信の改善・リファクタ |
| **対象領域** | `area:ui` | `#2563eb`（青） | 画面・フロントエンド関連 |
| **対象領域** | `area:backend` | `#7c3aed`（紫） | API・サーバー・データ処理関連 |
| **対象領域** | `area:docs` | `#059669`（緑） | ドキュメント・ヘルプ・ガイド関連 |
| **運用状態** | `future-backlog` | `#64748b`（灰） | 今すぐはやらない将来対応 |
| **運用状態** | `needs-triage` | `#dc2626`（赤） | 優先度・種別の振り分け待ち |
| **運用状態** | `ai-ready` | `#4f46e5`（藍） | 完了条件が明確で AI へ任せられる状態 |

---

### 雛形③：AI 向け運用ルール（`.github/copilot-instructions.md` 追記例）

リポジトリの `.github/copilot-instructions.md` に次の一節を入れておくと、AI が PR を作るときに必ず Issue と連動させてくれます。

```markdown
## Issue・PR・Projects 運用の必須ルール

1. 作業は原則として対象 Issue（`#番号`）を確認し、「完了条件」と「今回やらないこと」を守って進めること。
2. 変更範囲が大きくなりそうな場合は、実装前に親 Issue を Sub-issues へ分割する提案を行うこと。
3. PR を作成する際は、本文の先頭付近に必ず `Closes #<Issue番号>` を記載し、マージと同時に Issue が自動クローズされるようにすること。
4. PR 本文には「変更内容の要約」「完了条件の達成チェック」「テスト結果」を日本語で簡潔に記すこと。
5. `gh` CLI でプロジェクト状態を更新する指示があった場合は、PR 作成時に Status を `In review` へ更新すること（本番ブランチへの直接 push や無断マージは行わない）。
```

---

### 雛形④：GitHub Projects 初期セットアップ・チェックリスト

新しいプロジェクトを立ち上げるときに、上から順に 15 分で設定を完了させるチェックリストです。

- [ ] **Issue Types を確認**：`Bug`・`Feature`・`Task`（必要なら `Idea`）が揃っているか確認
- [ ] **声ラベルを作成**：`voice:customer`・`voice:internal`・`voice:dev`・`future-backlog`・`ai-ready` を登録
- [ ] **Projects を新規作成し、カスタム項目を追加**：
  - `Status`：`Backlog` / `Ready` / `In progress` / `In review` / `Done`
  - `Priority`：`P0 (最優先)` / `P1 (高)` / `P2 (中)` / `P3 (低)`
  - `Start date`・`Target date`（Roadmap 用）
  - `Estimate`（数値、必要な場合のみ）
- [ ] **5 つのビューを保存**：`Backlog（看板）` / `Priority board` / `Team items（表）` / `Roadmap` / `My items`
- [ ] **WIP 上限を設定**：`Backlog` ビューの `In progress` に `3`、`In review` に `5`（チーム人数に合わせて調整）
- [ ] **組み込みワークフローをオン**：`Auto-add`、`Item added → Backlog`、`Item closed → Done`、`Pull request merged → Done`
- [ ] **Insights チャートを 2 枚作成**：デフォルトのバーンアップチャート ＋「担当者別 × Status」現在グラフ
- [ ] **Project README に列の定義を 5 行で書く**（「完了条件が書かれたものだけ `Ready` に入れる」など）

---

▶ 出典の確認：[sources.md — 公式ドキュメント出典一覧と運用目安の区別](sources.md)
