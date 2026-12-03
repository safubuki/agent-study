# ナレッジシェア（Knowledge Share）実践ガイド — ボタン 1 つで GitHub に実行記録を溜めて AI を育てる

**「いきなり高価なクラウド DB や監視基盤を立てる前に、今ある GitHub で小さく始めよう。」**  
2〜3 人の立ち上げ初期プロジェクトで、ローカルの AI アプリ（例：AI による CAD 操作ツール）を動かしたときの **結果と途中経過のログ** を、**共有ボタン 1 つで GitHub に溜めていき**、**どこで・何回・なぜ失敗しているか** を数えて AI のスキル・ルールを直すための実践ガイドです。

![小規模チーム向け AI ナレッジ蓄積→分析→スキル還元ループの全体像](assets/ks-01-knowledge-flywheel.svg)

> [!TIP]
> **まず触ってわかる！ブラウザで開く動的ガイド（ビルド・外部通信不要）**
> - **[ナレッジシェア わかる動的ガイド（interactive-guide.html）](interactive-guide.html)**（図も表示する場合はこのフォルダごと利用してください）
>   - 5 つの蓄積方法の比較、共有ボタン → GitHub の動きのシミュレーション、1 リポ／2 リポ診断、雛形のワンクリックコピー、**ボタンで切り替える「DB・クラウドへの発展」**を収録！
>
> **30 秒でわかる要点（4 つの設計原則）**
> 1. **ボタン 1 つで溜まる仕組みにする**：アプリが毎回の実行（結果・途中ログ）を自動で記録し、共有ボタンで GitHub API からナレッジ専用リポへ直接書き込む（利用者の PC に clone は不要）。ブラウザにトークンは書かない。
> 2. **生ログが主役、AI の解釈は控えめに**：集計に使うのは事実（止まった手順・エラーの原文・回数）だけ。AI の判断メモは 1 手順 1 行くらいにし、失敗の分類は後から付ける。
> 3. **20〜50 件で「どこで・何回・なぜ」を数える**：集計スクリプトで表にし、上位の失敗は生ログを読んで原因をつかむ。
> 4. **直すのは人が 1 項目ずつ**：AI に改善案を出させ、採用は人が PR で決める。スキルの「落とし穴」に 1 項目ずつ足す。
>
> **大きなファイルは GitHub に入れない**：CAD の実体・画像・動画は、社員なら誰でも使えるストレージ（Box など）に置き、`run.json` には参照（場所とハッシュ）だけを書く。Git LFS は費用と全員の PC への導入が要るので、社内ストレージがないときの選択肢にとどめる。

---

## 今週やること（最短ルート）

1. **ナレッジ専用の Private リポを作る**（例：`my-cad-ai-knowledge`）。送る人に Write 権限を付け、各自がトークンを用意する（clone は不要）。
2. **アプリに記録＆共有モジュールを入れる**（[03 章の雛形②](03_analyze-to-skills.md)。数十行）。
3. **成功も失敗も「共有」を押す**。開発メンバーは毎回自動で送る設定にしてもよい。
4. **20 件くらいたまったら集計する**（雛形③）→ 表を AI に渡して改善案を出させる（雛形④）→ 人が PR で 1 項目ずつ直す。

---

## どこから読むか（目的別マップ）

| 知りたいこと | 読むファイル | 主な内容 |
|---|---|---|
| **まず触って比較・動きのシミュレーション・雛形コピーを試したい** | [interactive-guide.html](interactive-guide.html) | 5 方式比較、共有ボタンの動き、1 リポ／2 リポ＆大きなファイルの置き場の診断、雛形コピー |
| **なぜ GitHub から始めるのか、世の中の例を知りたい** | [00. 全体像と世の中の取り組み](00_concept-and-landscape.md) | クラウド DB との違い、GitHub を保存先にする実例、エラー分析の考え方 |
| **開発初期にライトに始められる選択肢を比べたい** | [01. 開発初期のライトな蓄積方法 5 選](01_lightweight-options.md) | Issue・リポジトリ自動保存・PR・共有フォルダ・クラウド DB の比較と成長ステップ |
| **何を残し、どう送り、どこに置くかを決めたい** | [02. GitHub 実践構成（記録の形・送り方・置き場所）](02_github-architecture.md) | 1 実行 1 フォルダの記録、共有ボタンからの 4 経路、1 リポ vs 2 リポの構成と流れ・権限、壊さない工夫、**大きなファイルの置き場（Box＋参照／Git LFS／Releases）**、機密の扱い |
| **貯めた記録から改善点を見つける手順と雛形がほしい** | [03. 貯めた記録から改善点を見つける＆コピペ雛形集](03_analyze-to-skills.md) | 4 ステップ、記録の形・記録＆共有モジュール・集計スクリプト・分析プロンプト・Issue Form・Actions |
| **この先 DB やクラウドへどう育てるかを知りたい** | [04. この先の発展（DB・クラウドへ）](04_evolution-db-cloud.md) | GitHub → 集計用 DB → 社内 DB → クラウドの 4 段階、進む合図、変わらないもの |
| **出典を確認したい** | [sources.md](sources.md) | GitHub 公式ドキュメント・実例・研究の一覧 |

---

## 収録ベクター図解（SVG 全 16 枚）

| 図 | テーマ | 主な収録章 |
|---|---|---|
| [ks-01](assets/ks-01-knowledge-flywheel.svg) | **全体ループ**：自動で記録 → GitHub に蓄積 → 数えて読む → スキルへ還元 | README / 00 |
| [ks-02](assets/ks-02-storage-options-matrix.svg) | **5 案比較**：開発初期の蓄積方法 5 選と成長ステップ | 01 |
| [ks-07](assets/ks-07-run-record-shape.svg) | **記録の形**：1 実行 1 フォルダ、事実（生ログ）と解釈（メモ）を分ける | 02 |
| [ks-03](assets/ks-03-github-intake-patterns.svg) | **4 つの経路**：共有ボタンから GitHub へ送る方法と認証のちがい | 02 |
| [ks-04](assets/ks-04-one-vs-two-repos.svg) | **リポ構成比較**：1 リポジトリ（同居）vs. 2 リポジトリ（分離） | 02 |
| [ks-08](assets/ks-08-two-repo-flow.svg) | **2 リポの流れ**：アプリを取得 → 実行 → 出力 → API で記録を書き込み → 分析 → スキル修正 → 反映（だれがどの権限か） | 02 |
| [ks-09](assets/ks-09-one-repo-flow.svg) | **1 リポの流れ**：同じ流れを 1 リポで行う場合と、その注意点 | 02 |
| [ks-05](assets/ks-05-safe-auto-save.svg) | **壊さない工夫**：1 実行 1 フォルダ・先を越されたら作り直して再送・テキストだけ送る | 02 |
| [ks-14](assets/ks-14-big-files-split.svg) | **大きなファイルの分け方**：軽い記録は GitHub、重い実体は Box、参照（パス＋ハッシュ）でつなぐ（動く図） | 02 |
| [ks-15](assets/ks-15-file-size-meter.svg) | **重さメーター**：どこまで GitHub に置けるか（50 MiB 警告・100 MiB 拒否）と、履歴に積み上がる様子 | 02 |
| [ks-16](assets/ks-16-big-file-decision.svg) | **置き場の選び方**：GitHub だけ／Box など＋参照／Git LFS・Releases・クラウド | 02 |
| [ks-06](assets/ks-06-error-analysis-to-skill.svg) | **分析 → 改善**：自動で貯める → 数えて読む → 人が 1 項目ずつ直す → 確かめる | 03 |
| [ks-10](assets/ks-10-evolution-roadmap.svg) | **発展のロードマップ**：GitHub → 集計用 DB → 社内 DB → クラウドの 4 段階と進む合図 | 04 |
| [ks-11](assets/ks-11-stage2-analysis-db.svg) | **段階 2**：GitHub のまま、集計を DB で（アプリは変えない） | 04 |
| [ks-12](assets/ks-12-stage3-own-db.svg) | **段階 3**：記録の受け口を社内 API ＋ DB に置き換える | 04 |
| [ks-13](assets/ks-13-stage4-cloud.svg) | **段階 4**：API・DB・ストレージ・ログインをクラウドのサービスに | 04 |

---

## 関連ガイド（このリポジトリ内）

- [agent-skill/01_skill-management-loop.md](../agent-skill/01_skill-management-loop.md) — スキルのライフサイクル、評価ファイル（`evals.json`）、自動改善ループの研究
- [agent-skill/05_large-files-outside-git.md](../agent-skill/05_large-files-outside-git.md) — 3D CAD など大容量ファイルを Box に置き、目録だけを GitHub で管理する方法
- [real-lite-mock/README.md](../real-lite-mock/README.md) — 開発初期に単一 HTML＋AI CLI＋MCP で素早く動く試作品を作る手法

---

## フォルダ構成

```text
knowledge-share/
├─ README.md                        ← この全体案内
├─ 00_concept-and-landscape.md      ← 全体像・世の中の事例
├─ 01_lightweight-options.md        ← 開発初期のライトな蓄積方法 5 選と成長ステップ
├─ 02_github-architecture.md        ← 記録の形・送り方（4 経路）・1 リポ vs 2 リポの構成と流れ・壊さない工夫・大きなファイルの置き場
├─ 03_analyze-to-skills.md          ← 分析の 4 ステップ・コピペ雛形 6 種
├─ 04_evolution-db-cloud.md        ← この先の発展：GitHub → DB → クラウドの 4 段階
├─ sources.md                       ← 出典一覧
├─ interactive-guide.html           ← 5 案比較・共有の動き・1/2 リポ＆大きなファイルの置き場の診断・雛形コピー・発展の切り替え
└─ assets/                          ← 説明用ベクター図解（SVG 全 16 枚）
```
