# 02. Projects の可視化・自動化・インサイト徹底活用

Issue をきれいに整えたら、次は **GitHub Projects（プロジェクト機能）** で「流れ・優先度・日程・進捗データ」を見える化し、さらに **手作業の更新を自動化** します。

---

## 1. 1 つのデータを 5 つの視点（Views）で見る

GitHub Projects の最大の強みは、**裏側の Issue データは 1 つだけなのに、上部のタブ（View）を切り替えるだけでまったく違う見方ができる** 点です（[sources.md](sources.md) G4）。

![1つのGitHub Projectsデータを複数のビューとWIP制限で可視化する設計図](assets/gp-03-views-and-wip.svg)

### おすすめの 5 ビュー構成と具体的な設定値

| タブ名（例） | レイアウト | `⚙ View` で設定する軸 | フィルタ例 | いつ・誰が見るか |
|---|---|---|---|---|
| **① カンバン（開発フロー）** | **Board** | `Column by`：`Status`<br/>WIP 上限：`In progress 3` / `In review 5` | （なし、または `-label:future-backlog`） | 毎日の開発・朝会。進行状況と詰まりを一目で確認 |
| **② Priority board** | **Board** | `Column by`：**`Priority`** | `is:open is:issue` | 週次の優先度決定。完了済みを除き `P0〜P3` で並べ替え |
| **③ Milestones 一覧** | **Table** | `Group by`：**`Milestone`** | `is:issue` | リリース単位（`v0.1` / `v0.2` 等）の棚卸し（※進捗バーはリポジトリの `Milestones` タブも併用） |
| **④ Roadmap** | **Roadmap** | `Date fields`：**`Start date` 〜 `Target date`** | （なし） | 上長・関係者へのリリース計画共有、予定の重なり確認 |
| **⑤ 全アイテム（Table）** | **Table** | `Fields`：全項目を表示 | （なし、または個人用に `assignee:@me`） | 見積もり・担当者・親子進捗の一括入力・棚卸し |

> [!IMPORTANT]
> **AI・`gh` CLI でプロジェクトを自動構築した後の「ブラウザ 15 秒仕上げ」**  
> GitHub 公式の GraphQL API（`createProjectV2View` / `updateProjectV2View`）では、ビューの「レイアウト種別」「表示項目」「フィルタ」まで自動作成できます。一方、次の **4 つだけは GitHub UI（画面右上の `⚙ View` 等）から選んで `Save` を押す** 必要があります：
> 1. **`Priority board`**：`⚙ View` → **`Column by` → `Priority`** → `Save`（これを行わないと初期値の `Status` 列のままカンバンと同じ見た目になります）
> 2. **`Milestones 一覧`**：`⚙ View` → **`Group by` → `Milestone`** → `Save`（これを行わないとただの全 Issue 一覧になります）
> 3. **`カンバン` の WIP 上限**：各列の `...` → **`Set column limit`**（例：`In progress: 3`、`In review: 5`）→ `Save`
> 4. **`Roadmap` の期間項目**：`⚙ View` → **`Date fields` → `Start date` と `Target date`** → `Save`

> [!TIP]
> **レイアウトの選び方のコツ**  
> すべての情報を 1 つのカンバンに詰め込もうとすると見にくくなります。「優先度を決める会議では `Priority board`」「日程を説明するときは `Roadmap`」「日々の着工・レビューは `カンバン`」とタブを分けるだけで、管理画面が一気にすっきりします。

### 📸 実物サンプル画面（同じ 1 データから作る 4 ビュー実例）

実際に公開しているサンプルプロジェクト（[SnapLite Camera プロジェクトボード #3](https://github.com/users/safubuki/projects/3)）で、ラベルを **3 つの声（`voice:customer` / `voice:internal` / `voice:dev`）だけ** に絞り、上の 4 ビューを設定したリアル画面です。**同じ Issue 群が、タブを切り替えるだけで別物の管理画面に早変わりする**ことが分かります。

#### ① カンバン（開発フロー）— `Board` × `Column by: Status`
- **見どころ**：`Backlog` → `Ready` → `In progress` → `In review` → `Done` の流れが一目瞭然。カード上に **親子進捗バー（`0 / 2`）**・**紐づく PR（`#15`）**・**ブロック中マーク（`#9`）**・右上の **`On track`** まで集約されています。ラベルを声 3 種に絞ったことで視認性が抜群です。

![実物サンプル画面：カンバン（開発フロー）](assets/sample-view-01-kanban.jpg)

#### ② Priority board — `Board` × `Column by: Priority` × フィルタ `is:open is:issue`
- **見どころ**：完了済みと PR を除いた **未完了 Issue だけ** を `P0 最優先` / `P1 高` / `P2 中` / `P3 将来` の列に並べ替え。優先度会議では「今すぐやるべきお客様の声（`voice:customer`）が P0/P1 に揃っているか」を即座に確認できます。

![実物サンプル画面：Priority board（優先度ボード）](assets/sample-view-02-priority.png)

#### ③ Milestones 一覧 — `Table` × `Group by: Milestone` × フィルタ `is:issue`
- **見どころ**：`v0.1 基本撮影リリース`・`v0.2 撮影体験・UI強化`・`v0.3 将来機能` のリリース単位で自動グループ化。リリースごとの残タスク・ステータス・見積もり・声の内訳をそのまま進捗報告に使えます。

![実物サンプル画面：Milestones 一覧（マイルストーン別グループ表）](assets/sample-view-03-milestones.jpg)

#### ④ Roadmap — `Roadmap` × `Date fields: Start date 〜 Target date`
- **見どころ**：同じタスク群を横軸タイムライン（ガントチャート風）で自動描画。赤い縦線（今日）を基準に「いま何が進んでいて、次にどの機能が控えているか」を関係者へそのまま共有できます。

![実物サンプル画面：Roadmap（ロードマップ・タイムライン）](assets/sample-view-04-roadmap.jpg)

### フィールドの型を使い分ける（ビューの軸になる項目）

上の 5 ビューの「軸」は、プロジェクトに追加するカスタムフィールドです。GitHub 公式のベストプラクティスでも、**用途に合った型でフィールドを作る** ことが推奨されています（[sources.md](sources.md) G10）。

| フィールドの型 | 向いている用途 | 本ガイドでの例 |
|---|---|---|
| **単一選択（Single select）** | 決まった選択肢から 1 つ選ぶ状態・区分 | `Status`（Backlog〜Done）、`Priority`（P0〜P3） |
| **日付（Date）** | 開始日・目標日などの日程 | `Start date`・`Target date`（Roadmap の期間に使う） |
| **数値（Number）** | 見積もり・工数などの量 | `Estimate`（ビューでフィールド合計を表示できる） |
| **イテレーション（Iteration）** | 週・スプリント単位の計画（休み期間も設定できる） | `Iteration`（02 章 ④ の現在グラフで利用） |
| **テキスト（Text）** | 短い補足メモ | 調整メモ・外部チケット番号など |

> [!TIP]
> フィールドはシステム項目とカスタム項目を合わせて **1 プロジェクト最大 50 個** です（[sources.md](sources.md) G9）。まずは上の 5〜6 個から始め、使わない項目は増やさないようにします。

### プロジェクトをリポジトリ・チームにリンクする

プロジェクトは作っただけでは、リポジトリを開いた人から見つけにくい状態です。公式ベストプラクティスにあるとおり、**プロジェクトをリポジトリにリンク** しておくと、リポジトリの `Projects` タブから直接ボードを開けます（リンクできるのは、プロジェクトと同じユーザーまたは組織が所有するリポジトリ）。組織で運用している場合は **チームにもリンク** でき、チームの Projects ページに一覧表示されます（[sources.md](sources.md) G10）。

---

## 2. WIP 制限（Column limits）で「やりかけ地獄」を防ぐ

カンバンボードで非常に効く機能が、列ごとのカード上限を設定できる **Column limits（WIP 制限＝Work In Progress 制限）** です（[sources.md](sources.md) G5）。

### WIP 制限とは？（専門用語の補足）
**WIP（Work In Progress：仕掛かり作業）** とは、「着手したけれどまだ完了していない仕事」のことです。同時に 10 件も手を広げると、レビュー待ちが渋滞し、結局どれも完成しません。列ごとに「同時に進めてよい上限数」を決めるのが WIP 制限です。

- **設定例**：`In progress` の上限を **3**（表示：`0/3`）、`In review` の上限を **5**（表示：`0/5`）のように設定する。
- **設定手順**：ボード上で列名の横にある `...` → **Set column limit** → 上限数を入力して **Save**（ビューごとに個別設定が可能）。
- **公式の挙動（ソフトリミット）**：上限を超えてもカードの追加自体はブロックされませんが、**列の数字が強調表示（ハイライト）** されます。「あ、今レビュー待ちが溢れているから、新しい実装より先にレビューを片付けよう」とチーム全員が即座に気づける仕組みです。

---

## 3. 自動化の要：「PR マージ → Issue 自動閉鎖 → ボード自動 Done」

プロジェクト管理が形骸化する最大の原因は「ボードを動かすのが面倒で放置されること」です。GitHub には、開発の動きに合わせて状態を自動同期する仕組みが標準で備わっています（[sources.md](sources.md) G6, G7）。

![PRマージからIssue自動クローズ・Projects自動Done移動までの連動チェーン](assets/gp-04-auto-close-chain.svg)

### ① PR と Issue をリンクする「クローズ用キーワード」

プルリクエスト（PR）の説明欄（またはコミットメッセージ）に、次のキーワードと Issue 番号を書くだけで、**PR がデフォルトブランチへマージされた瞬間に該当 Issue が自動でクローズ** されます。

- `Closes #225`（`close` / `closes` / `closed`）
- `Fixes #225`（`fix` / `fixes` / `fixed`）
- `Resolves #225`（`resolve` / `resolves` / `resolved`）

別リポジトリの Issue なら `Closes owner/repo#225` と書けます。Issue の右サイドバー（Development 欄）にも PR が自動で紐づくため、「どのコード変更で解決したか」の追跡性（トレーサビリティ）も完璧になります。

### ② Projects の組み込みワークフロー（Built-in workflows）

Projects 右上メニューの `Workflows` から、コードを書かずに次の自動化をオンにできます。

| 組み込みワークフロー | 発火タイミング | おすすめの自動アクション |
|---|---|---|
| **Auto-add to project** | 指定リポジトリで条件に合う Issue / PR が作られたとき | プロジェクトへ自動追加（取りこぼし防止） |
| **Item added to project** | アイテムがプロジェクトに追加されたとき | Status を自動で `Backlog` に設定 |
| **Item reopened** | クローズ済み Issue が再開されたとき | Status を自動で `Ready`（または `Backlog`）に戻す |
| **Item closed** | Issue がクローズされたとき | Status を自動で **`Done`** へ移動 |
| **Pull request merged** | PR がマージされたとき | Status を自動で **`Done`** へ移動 |
| **Auto-archive items** | `Done` で一定条件を満たしたアイテム | 自動アーカイブ（※下記の Insights 注意点を参照） |

さらに細かい連動（例：「PR がオープンされたら自動で `In review` にする」「`voice:customer` ラベルが付いたら通知する」）を行いたい場合は、GitHub Actions と GraphQL API（または公式アクション `actions/add-to-project` 等）で拡張できます。

---

## 4. Insights（インサイト）と Status Update で進捗と停滞を見える化

「プロジェクト全体が順調なのか、遅延しているのか、誰に仕事が偏っているのか」を Excel 集計なしで可視化するのが **Insights（インサイト）** と **Status Updates（ステータス更新）** です（[sources.md](sources.md) G8, G4）。

![GitHub Projects Insightsのバーンアップチャート・現在グラフとStatus Updateの活用図](assets/gp-05-insights-and-status.svg)

### ① 履歴グラフ（Historical charts）：バーンアップチャート
- Insights 画面を開くとデフォルトで用意されているのが **Burn up chart（バーンアップチャート）** です。
- **バーンアップチャートとは**：横軸に時間、縦軸にタスク数（または見積もり合計）をとり、**「総タスク数の推移」** と **「完了数の推移」** を 2 本の線（面）で並べて描くグラフです。
- GitHub の履歴グラフでは `Open`（未完了）、`Completed`（完了）、`Closed pull requests`、`Not planned`（対応せず終了）の状態変化を時系列で追跡します。
- **読み取り方のコツ**：
  - 完了ラインが総タスクラインに近づいていれば順調。
  - 総タスクラインが右肩上がりに膨らみ続けているなら、**スコープ膨張（要件の追加しすぎ）** のサイン。優先度の見直しや `future-backlog` への退避を検討します。

### ② 現在のグラフ（Current charts）：いまの負荷と内訳
- 「現在のプロジェクト内アイテム」を任意の軸（X 軸・グループ分け）で棒グラフ・積み上げグラフ等に集計できます。
- **おすすめの定番チャート 3 選**：
  1. **担当者別（Assignee）× Status**：誰が `In progress` を抱えすぎているかを一目で把握。
  2. **ラベル別（誰の声か）× Status**：「お客様の声（`voice:customer`）」が何件残っているかを可視化。
  3. **イテレーション別（Iteration）× Issue Type**：今回のスプリントで「機能開発」と「バグ修正」の比率が適切かを確認。

### ③ 必ず知っておきたい公式仕様の注意点 2 つ
1. **アーカイブ・削除されたアイテムは Insights に集計されない**（[sources.md](sources.md) G8）：`Auto-archive` を短期間（例：完了翌日にアーカイブ）に設定すると、バーンアップチャートの完了実績が消えて見えます。**振り返りや月次報告が終わるまではアーカイブせず残す** 運用が安全です。
2. **プロジェクトのフィールド上限は最大 50 個**（[sources.md](sources.md) G9）：システム標準項目・カスタム項目・Issue 項目の合計で 50 個まで。使わないカスタム項目をむやみに増やさないようにします。

### ④ Status Updates（ステータス更新）で週次報告を 3 分で終わらせる
- プロジェクト画面右上の **Add status update** から、現在の健康度（`On track` 順調 ／ `At risk` 懸念あり ／ `Off track` 遅延 ／ `Complete` 完了）と短い要約メモ、開始日・目標日を投稿できます。
- 履歴が時系列で残るため、「先週と今週で何が進み、何がリスクか」を関係者・上長がいつでも 30 秒で把握できます。

---

▶ 次の章：[03. AI 連携による超高速プロジェクト運用＆コピペ雛形集](03_ai-driven-project-loop.md)
