# 01. GitHub Copilot 主体のパラレル開発実践ガイド（クラウド＋VS Code）

会社で GitHub Copilot を導入している環境であれば、新しい外部ツールを増やさなくても、**GitHub 公式の仕組みだけで安全なパラレル AI 開発** を組み立てられます。  
「方式は分かったけれど、具体的に何を押して始めればいいの？」を解消するため、まずは **4 方式それぞれの最初の行動 4 ステップ** を全体図で押さえましょう。

![選んだ隔離方式ごとの今日から動かす具体的な行動4ステップ図解（2列×2行）](assets/pd-06-how-to-start-steps.svg)

---

## 1. 本命①：Copilot cloud agent（クラウド並列）の動かし方

**GitHub Copilot cloud agent** は、GitHub のクラウド上で非同期に動く自律型エージェントです。複数の Issue を同時にアサインするだけで、それぞれ独立した **クラウド上の隔離環境** が立ち上がり、並列に実装・テスト・ドラフト PR 作成まで進めてくれます（[sources.md](sources.md) G1, G2, G6）。

> [!NOTE]
> **名称と実行環境の最新状況（2026 年 12 月時点）**
>
> - 旧称「**Copilot coding agent**」は、2026 年春に「**Copilot cloud agent**」へ改称されました（[sources.md](sources.md) G1）。
> - 2026 年 10 月 28 日から（有料プラン向けに順次展開）、Copilot のクラウド実行は「**Copilot in the cloud**」として 1 つの体験に統合されました。実行環境は **Cloud（GitHub ホストの cloud sandbox）／GitHub Actions／Remote（独自環境への接続）** の 3 種類で、環境を選べる入口では cloud sandbox が既定です（[sources.md](sources.md) G6）。
> - 次の手順 1 の `copilot-setup-steps.yml` や、セルフホストランナーを使うセッションは **GitHub Actions 環境** で動かす必要があります。Actions 環境の 1 セッションの上限は 59 分です。

![GitHub Copilot cloud agentによるクラウド並列開発の実行フロー（図は GitHub Actions 環境の例）](assets/pd-03-copilot-cloud-flow.svg)

### ステップバイステップの手順

1. **初回準備（自分で YAML を書かない！AI に作らせる）**
   - クラウド環境はまっさらな状態で起動します。AI がテストやビルドを確実に通せるよう、依存インストール（`npm ci` や `pip install` 等）を事前実行する `.github/workflows/copilot-setup-steps.yml` をリポジトリに置いておくと精度が上がります（ジョブ名は `copilot-setup-steps` 固定、デフォルトブランチに置いたときだけ有効。[sources.md](sources.md) G2）。
   - この YAML が使われるのは **GitHub Actions 環境で動くセッションだけ** です。cloud sandbox では使われないため、依存の事前インストールが欠かせないタスクは、環境を選べる入口（Agents タブなど）で GitHub Actions を選びます（[sources.md](sources.md) G6）。
   - **重要**：この YAML を人間がゼロから手書きする必要はありません。手元の VS Code の Copilot Chat に **[03 章のプロンプト①（並列準備の丸投げ指示）](03_cross-tool-comparison-and-templates.md)** を貼れば、リポジトリの構成（Node / Python / .NET 等）を自動判定して数秒で作ってくれます。
2. **並列投入：独立した Issue A・B・C の担当者に `copilot` を割り当てる**
   - GitHub の Issue 画面（右サイドバーの `Assignees`）または VS Code の Copilot エージェントパネルから、複数タスクに `copilot` を割り当てます。
   - タスクごとに `copilot/` で始まる専用ブランチと独立した実行環境が自動で確保されるため、**機能 A・B・C の作業が互いに干渉することは一切ありません**（1 タスクにつき 1 ブランチ・1 PR）。
3. **進捗確認と修正反復（`@copilot` コメント）**
   - 着手と同時に各タスクの **Draft Pull Request（ドラフト PR）** が作られ、作業が終わるとレビュー依頼が届きます。
   - 差分や自動テスト結果を確認し、直してほしい点があれば PR に **`@copilot ここを〇〇に変えてテストも追加して`** とコメントするだけです。コメントごとに**新しいセッション**が起動し、同じ PR での前回までの文脈を引き継いだうえで、修正を同じ PR ブランチにプッシュしてくれます（[sources.md](sources.md) G1）。
4. **人間が 1 本ずつレビュー＆マージ**
   - 品質を確認したら「Ready for review」にしてマージ。PR に `Closes #番号` が入っていれば、Issue も GitHub Projects のボードも自動で `Done` になります。

### 企業導入で安心なセキュリティ仕様（ファイアウォール）

クラウド実行で社内のセキュリティ担当者が気にするのが「AI が勝手な外部サイトへ通信しないか？」という点です。GitHub 公式仕様では、Copilot cloud agent の環境は **デフォルトでファイアウォール（外部通信制限）が有効** になっています（[sources.md](sources.md) G3）。

- 初期状態では、依存パッケージの取得に必要な **推奨許可リスト**（OS・コンテナ・各言語のパッケージレジストリ等）だけが許可され、機密情報の外部持ち出しを防ぎます。cloud sandbox も同じファイアウォール設定に従います。
- ブロックされた通信が発生した場合は、PR の本文（新規 PR）またはコメント（既存 PR）に、ブロックされたアドレスと実行コマンドつきの警告が表示されます。
- 社内の専用パッケージレジストリ等へのアクセスが必要な場合のみ、必要なドメイン／URL だけを明示的に許可します。
  - **リポジトリ単位**：リポジトリの **Settings → Copilot → Internet access** を開き、「Copilot in the cloud」欄の **Custom allowlist** でルールを追加して保存します。
  - **組織単位**：組織の **Settings → Copilot → Internet access** にある **Organization custom allowlist** で追加します（リポジトリ独自のルールを許可するかどうかも組織側で制御できます）。
  - 以前の方式（`copilot` 環境の Actions 変数で許可リストを書く方式）で保存していた設定は、この画面に引き継がれます。新しく設定するときは上記の画面を使います。

---

## 2. 本命②：VS Code のエージェントセッション ＋ Worktree Isolation

「クラウドに上げる前に手元で素早く試したい」「ローカルのツールや実データを使って動作確認しながら 2〜3 本並行したい」という場合に最適なのが、**VS Code 組み込みの Worktree Isolation（自動ワークツリー隔離）** です（[sources.md](sources.md) V1）。

### 仕組みとメリット
- VS Code のエージェントセッション（Agents ウィンドウや Copilot CLI セッション）で新しいタスクを始めるとき、分離方法に **Worktree（新しいワークツリーで分離）** を選ぶと、VS Code が裏側で自動的に以下を完結させます。
  1. タスク用の新しい Git ブランチを切る
  2. メインフォルダとは別の独立フォルダ（Git Worktree）を作成する
  3. その隔離フォルダ内で AI にコード編集・テスト・コミットを実行させる
- **人間が手動で `git worktree` コマンドを打つ必要がない** ため、「以前ワークツリーを手動で使って状態がごちゃごちゃになった」という悩みも起きにくくなります。
- 作業が終わったら VS Code 上で差分レビュー → マージ（または PR 作成）し、不要なセッションを片付けます。片付けると、Git 管理下の変更はセッションのブランチにコミットされ、Worktree フォルダは削除されます（ブランチとセッション履歴は残ります）。`.gitignore` 対象のファイルはフォルダごと消える点に注意します（[sources.md](sources.md) V1）。

### ローカル並列で気をつけること 2 つ
1. **未コミットの変更は新しい Worktree に引き継がれない**：新しい Worktree は「ベースブランチのコミット済みの状態」から切られ、元フォルダの未コミット変更・未追跡ファイルは入りません。インストール済みの依存やローカル設定などの `.gitignore` 対象ファイルも、既定では入りません。土台となる修正は先にコミットしてから並列セッションを開始しましょう（[sources.md](sources.md) V1）。
2. **開発サーバーのポート番号の衝突**：ワークツリーでフォルダを分けても、ローカル PC の `localhost:3000` などは共通です。同時に 2 つのアプリを起動するときはポート番号をずらす（例：`3001`・`3002`）工夫が必要です。

---

## 3. 補完③：GitHub Codespaces をブランチ別に複数起動する

データベースや Docker、画面のブラウザプレビューを伴う重い機能を並列で対話開発したい場合は、**GitHub Codespaces** を同じリポジトリに対して複数同時に立ち上げる方法も有効です（[sources.md](sources.md) G4）。

- 同じリポジトリ・同じブランチに対しても複数の Codespace を作成でき、各 Codespace は独立したクラウド上の開発環境なので、ポート衝突もローカル PC の負荷もゼロです。
- 紛らわしくならないよう、`github.com/codespaces` の **Rename** や `gh codespace edit -c <Codespace名> -d '<表示名>'` で「機能A-ログイン改修」のように **わかりやすい表示名**（48 文字まで）を付けておきます。
- 使い終わったら必ず停止・削除して、計算時間とストレージ課金を抑えます。

---

▶ 次の章：[02. コンフリクトを起こさない分割設計 ＆ 起きても AI で安全にマージする運用](02_conflict-free-split-and-merge.md)
