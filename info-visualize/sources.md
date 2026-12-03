# sources.md — 出典一覧（info-visualize）

`info-visualize/` のガイド（`README.md`、`00`〜`04` 章、`interactive-guide.html`、SVG 図 10 枚）で根拠にした資料の一覧です。

- **確認日**：2026-12-03
- **方針**：公式ドキュメント・研究・カタログは、URL の本文で該当箇所を確かめてから使っています（確かめ方が二次資料の場合は、そう書いています）。ガイドなので、本文では「何が分かったか」を一言で書き、細部はここにまとめます。
- **注意**：ツールの機能・図の種類・版は変わることがあります。使う前に公式ページで最新の情報を確認してください。

---

## 1. 選び方の土台（研究）

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **R1** | **Cleveland, W. S. & McGill, R.（1984）「Graphical Perception: Theory, Experimentation, and Application to the Development of Graphical Methods」Journal of the American Statistical Association 79(387)**<br/>確認に使った二次資料：University of Washington CSE442「Perception」講義資料 https://courses.cs.washington.edu/courses/cse442/25au/lectures/CSE442-Perception.pdf ／ UBC（T. Munzner）講義資料 https://www.cs.ubc.ca/~tmm/courses/533-09/slides/percep.pdf | ・グラフから量を読み取る見た目の正確さの順：そろった目盛りの上の位置 → そろっていない目盛りの上の位置 → 長さ・向き・角度 → 面積 → 体積・曲がり具合 → 色の濃さ・彩度（講義資料による要約）。<br/>※ 原論文の本文は今回の確認では閲覧できなかったため、順序は講義資料の要約で確かめています。 | 00, iv-02, HTML |
| **R2** | **Cleveland, W. S. & McGill, R.（1985）「Graphical Perception and Graphical Methods for Analyzing Scientific Data」Science**<br/>https://vis.arc.vt.edu/%7Enpolys/projects/safas/science.pdf | ・位置の判断が最も正確で、長さが 2 番目、角度・傾きが 3 番目、面積が最後（6 種類の判断の実験）。 | 00 |
| **R3** | **Shneiderman, B.（1996）「The Eyes Have It: A Task by Data Type Taxonomy for Information Visualizations」IEEE Symposium on Visual Languages（UMD HCIL TR 96-13）**<br/>https://drum.lib.umd.edu/items/155a868e-fb83-4115-9899-9187ea8c0498 ／ https://webspace.science.uu.nl/~telea001/uploads/VACourse/Shneiderman96.pdf | ・Visual Information-Seeking Mantra：「Overview first, zoom and filter, then details-on-demand」。<br/>・7 つの作業（overview, zoom, filter, details-on-demand, relate, history, extract）。 | 00, 04, iv-05 |

## 2. 分類とカタログ

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **K1** | **Financial Times「Visual Vocabulary」（chart-doctor）**<br/>https://github.com/Financial-Times/chart-doctor/tree/main/visual-vocabulary | ・データの見せ方を選ぶための分類。Deviation・Correlation・Ranking・Distribution・Change over Time・Magnitude・Part-to-whole・Spatial・Flow の 9 分類。 | 00 |
| **K2** | **From Data to Viz**<br/>https://www.data-to-viz.com/ | ・データに合ったグラフへ導く。入力データの形にもとづく分類を、決定木の形で示している。 | 00（参考） |
| **K3** | **The Data Visualisation Catalogue**<br/>https://datavizcatalogue.com/about.html | ・コードによらない、情報の可視化の種類のライブラリ（カタログ）。 | 00（参考） |

## 3. ツール・書き方

| # | 資料名・URL | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **T1** | **Obsidian Help「Graph view」**<br/>https://obsidian.md/help/plugins/graph | ・丸がメモ（ノード）、線がメモどうしの内部リンク。<br/>・開いているメモにつながるメモを出すローカルグラフがあり、深さを変えられる。<br/>・フィルター、グループ（色で分ける）、力（Center force・Repel force・Link force・Link distance）の設定がある。 | 02, 04, HTML |
| **T2** | **D3「d3-force」（v7.9）**<br/>https://d3js.org/d3-force | ・粒子にかかる物理的な力を、速度ベルレ法で数値的に計算する。<br/>・ネットワークや階層の可視化に使える。力の種類：Center・Collide・Link・Many-body・Position。 | 02, 04 |
| **T3** | **Mermaid ドキュメント（v12.4 の時点の目次）**<br/>https://mermaid.js.org/intro/ ／ https://mermaid.js.org/syntax/mindmap.html | ・図の種類：Flowchart、Sequence、Class、State、Entity Relationship、User Journey、Gantt、Pie Chart、Quadrant Chart、Requirement、GitGraph、C4、Mindmaps、Timeline、ZenUML、Sankey、XY Chart、Block、Packet、Kanban、Treemap、Ishikawa ほか。<br/>・beta と書かれているもの：Swimlanes、Use Case、Architecture、Radar、Venn、Wardley、Cynefin、TreeView。<br/>・マインドマップは「情報を階層に整理して見せる図」（Wikipedia の定義を引用）。アイコンの書き方などは実験的。 | 01〜04, HTML |
| **T4** | **GitHub Docs「Creating diagrams」**<br/>https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams | ・Markdown で mermaid・geoJSON・topoJSON・ASCII STL の 4 種類の書き方で図を作れる。<br/>・Mermaid の書き方が使えるかは、GitHub が使っている Mermaid の版を確認する。 | 01〜04, HTML |
| **T5** | **Git ドキュメント「git-log」**<br/>https://git-scm.com/docs/git-log | ・`--graph`：コミットの履歴を、出力の左側に文字で描いた図として表示する（`--topo-order` を伴う）。<br/>※ 文言は要約ツール経由で確認。 | 03, iv-07 |
| **T6** | **Apache ECharts「Features」**<br/>https://echarts.apache.org/en/feature.html | ・折れ線・棒・散布・円・ヒートマップ・関係図（graph）・ツリーマップ・サンバーストなどの系列に対応。20 種類以上のグラフを標準で使える。 | 04 |

## 4. 色と図のきまり（本リポジトリでの確認）

- 系列を見分ける色・量の濃淡・強調・凡例・ツールチップ・「表で見る」の扱いは、Claude Code の可視化スキル（dataviz）の手順に沿っています。系列の 2 色（青・橙）は同スキルの検証スクリプトで、明るい背景・暗い背景のどちらでも色覚の多様性に配慮した見分けやすさの基準を満たすことを確かめました（明るい背景では橙の背景とのコントラストが 3:1 を下回るため、値のラベルや「表で見る」で補っています）。

---

## 5. 本ガイドの「目安・設計提案」

次の項目は外部の統計や研究の結論ではなく、本ガイドが提案する**分け方と運用の目安**です。

- 見せたいものを 12 種類（比べる〜組み合わせ）に分ける分類と、各分類に入れた見せ方の選び方
- 「迷ったら、この順に問う」の 5 つの問い（数は 1 つ？ → 時間？ → 内訳？ → 構造（共有の有無）？ → 比べる）
- 各見せ方の「向く場面」「気をつけること」の目安（項目数・系列数の上限など）
- 部品展開グラフの画面の作り（最初は 1 つ、クリックで 1 段、共通部品の強調、逆展開、深さ）
- 図・動的カタログのデータ（失敗の件数・顧客・部品構成など）は、説明用の架空の例
