# agent-study — サブエージェント・フック・MCP を「図解・パターン・実験」で学ぶ

AI コーディングエージェント（Claude Code や GitHub Copilot）を使いこなす3つの拡張機能――**サブエージェント**、**フック**、**MCP**――を、ベクター図解・定番パターン・サンプル集・実験環境で学ぶための作業場です。

![3つの仕組みの全体像](assets/three-pillars-overview.svg)

> [!TIP]
> **まずはここから！絵でわかる学習ポータル（全 17 ガイドへ簡単ジャンプ）**
> - **[🏠 学習ポータル（index.html）](index.html)**（ブラウザで開くだけ・外部依存なし。各テーマで何が学べるかを優しいベクターイラストで紹介し、動的ガイド・Markdown資料へ 1 クリックで移動できます）
>
> **動かしてすぐ分かる！ブラウザで開く動的インタラクティブガイド（全 17 本・HTML 単一ファイル・外部依存なし）**
> - [1. エージェント](agent-guide/interactive-guide.html) ／ [2. Copilot Fusion](copilot-fusion/interactive-guide.html) ／ [3. フック](hook-guide/interactive-guide.html) ／ [4. MCP](mcp-guide/interactive-guide.html) ／ [5. UML・要求図](uml-guide/interactive-guide.html) ／ [6. エージェントスキル](agent-skill/interactive-guide.html) ／ [7. AI・UI設計](ui-guide/interactive-guide.html) ／ [8. リアルライトモック](real-lite-mock/interactive-guide.html) ／ [9. ナレッジシェア](knowledge-share/interactive-guide.html) ／ [10. GitHub プロジェクト管理](github-prj/interactive-guide.html) ／ [11. パラレル AI 開発](parallel-ai-dev/interactive-guide.html) ／ [12. Git Worktree 解説](work-tree/interactive-guide.html) ／ [13. フィードバックループ](feedback-loop/interactive-guide.html) ／ [14. ナレッジインプット](knowledge-input/interactive-guide.html) ／ [15. 情報の可視化](info-visualize/interactive-guide.html) ／ [16. ペチャクチャ](pecha-kucha/interactive-guide.html) ／ [17. リライティング](relighting/interactive-guide.html)
>
> **AI の契約や外部パッケージなしでも、今すぐ手元で試せます（Node.js のみ・約1秒）**
> - **フックの動きを試す**：`node hook-guide/scripts/test-hooks-locally.js`（模擬入力で各イベントのブロック／自動整形／差し戻しを一括検証）
> - **MCP の通信を見る**：`node mcp-guide/scripts/test-mcp-server.js`（`initialize` → `tools/list` → `tools/call` の JSON-RPC 2.0 往復を表示）

---

## 1. 目的別の最短ルート（どこから始めるか）

| 目的 | おすすめの入口 | 分かること・できること |
|---|---|---|
| **① まず全体像と実測を見る** | [3つの仕組み（上の図）](assets/three-pillars-overview.svg) ／ [フックの動き（全体図・シーケンス図）](hook-guide/docs/03_hook-flow-examples.md) ／ [サブエージェント実測レポート](agent-guide/output/report_01-profile.md) | 「いつどれを使うか」、そして分担とスクリプト統合で時間・コストがどう変わるかの実測結果 |
| **② Copilot の最新仕様を押さえる** | [Copilot Fusion とハーネス](copilot-fusion/README.md) ／ [01 ハーネス移行ガイド](copilot-fusion/01_harness-local-vs-copilot.md) | 旧 Local から Copilot ハーネスへの移行、MCP が見えなくなる原因と復旧、Fusion の3方式（Single / Cascade / Critique） |
| **③ 1分で動く最小サンプルを試す** | [hook-guide/README.md](hook-guide/README.md#2-すぐ試せるclaude-code-なしでフックの動きを1秒で体験する) ／ [mcp-guide/README.md](mcp-guide/README.md#2-まずは1秒体験mcp-サーバーと直接会話してみるclaude-不要) | 外部パッケージ不要の Node.js スクリプトで、フックと MCP の仕組みを手元で即体験 |
| **④ 自分のリポジトリへコピーする** | [agent-guide/samples/](agent-guide/samples/README.md) ／ [hook-guide/samples/](hook-guide/samples/README.md) ／ [mcp-guide/samples/](mcp-guide/samples/README.md) | 定番5パターン別の定義・設定ファイルを Claude Code 用と GitHub Copilot 用で並べて収録 |
| **⑤ 自分の環境で比較実験する** | [agent-guide](agent-guide/README.md) ／ [hook-guide](hook-guide/README.md) ／ [mcp-guide](mcp-guide/README.md) の `run-experiment.ps1` | 「使う／使わない」の差を時間・ターン数・トークン・規約遵守スコア・計算精度で記録 |
| **⑥ スキルの運用と階層化を考える** | [agent-skill/](agent-skill/README.md) ／ [動的版](agent-skill/interactive-guide.html) ／ [強制力のはしご](agent-skill/assets/sk-16-enforcement-ladder.svg) | スキルの基本、増えたスキルの管理・改善・共有（公式事例と研究の精査）、「全社で絶対・部署だけ・個人だけ」をスキルとそれ以外の仕組みでどう分けるか |
| **⑦ AI アプリの UI と見やすい画面設計を学ぶ** | [ui-guide/](ui-guide/README.md) ／ [動的版（4パターン体験）](ui-guide/interactive-guide.html) | AI 活用アプリの 4 大 UI 型（チャット／並列／AI裏方／ハイブリッド）、UD フォント・WCAG 配色・親切なエラー表示のセオリーと操作サンプル |
| **⑧ 超高速な「動くモック」から本番化する手法を学ぶ** | [real-lite-mock/](real-lite-mock/README.md) ／ [動的版（3案比較＆自動デモ体験）](real-lite-mock/interactive-guide.html) | 単一 HTML＋AI CLI＋MCP で 3〜4 日で 3 パターン並行試作し、自動再生デモを経て「動く仕様書」として本番構成へ変換する手法 |
| **⑨ AI の実行記録を貯めてスキルを育てる** | [knowledge-share/](knowledge-share/README.md) ／ [動的版（共有の動き・1/2 リポ診断・DB/クラウドへの発展）](knowledge-share/interactive-guide.html) | 共有ボタン 1 つで結果と途中ログを GitHub に溜め、どこで・何回・なぜ失敗したかを数えてスキルを直す仕組みと、DB・クラウドへの育て方 |
| **⑩ GitHub だけでプロジェクト管理と AI 開発を完結させる** | [github-prj/](github-prj/README.md) ／ [動的版（3 軸分類・WIP 上限ボード・自動クローズ連動）](github-prj/interactive-guide.html) | Issue Type ×「誰の声か」ラベル × Projects 5 ビュー・WIP 制限・`Closes #番号` 自動連動・Insights（バーンアップ）・AI 連携 |
| **⑪ AI で複数機能を同時並行開発する** | [parallel-ai-dev/](parallel-ai-dev/README.md) ／ [動的版（4 方式比較・現場診断・並列＆競合解消デモ）](parallel-ai-dev/interactive-guide.html) | GitHub Copilot 主体（クラウド Coding Agent ＋ VS Code 自動隔離 ＋ Codespaces）で機能 A・B・C を安全に並列開発＆コンフリクト解消する手法 |
| **⑫ Git Worktree をスッキリ理解・復旧する** | [work-tree/](work-tree/README.md) ／ [動的版（一言まとめ・5 大トラブル図解・4 ステップ動作フロー・AI プロンプト）](work-tree/interactive-guide.html) | 人に一言で説明できる仕組み・AI 時代の現在地・以前ごちゃごちゃになった 5 原因の現場図解・AI への自然言語プロンプトと裏コマンド解説 |
| **⑬ 同じミスを二度と起こさない仕組みを回す** | [feedback-loop/](feedback-loop/README.md) ／ [動的版（同じミスのシミュレーター・はしご診断・レビュー指摘ループのコマ送り）](feedback-loop/interactive-guide.html) | 実行の失敗・レビューの指摘・不具合・利用者の声を、再発防止のはしごで AI と確かめる場所に戻し、GitHub Actions で意識せずに回す方法 |
| **⑭ ルール・顧客別ルール・ノウハウを AI アプリに入れる** | [knowledge-input/](knowledge-input/README.md) ／ [動的版（仕分けクイズ・1 束の組み立てと検査・入れ方のコマ送り）](knowledge-input/interactive-guide.html) | 4 種類に仕分け、カードにそろえ、アプリが選んで注入し、必ず守るものはコードで検査する仕組みと、DB・クラウドへの育て方 |
| **⑮ 情報の見せ方を選ぶ** | [info-visualize/](info-visualize/README.md) ／ [動的カタログ（13 分類・71 種・部品展開グラフ・連動ダッシュボード）](info-visualize/interactive-guide.html) | 何を見せたいかで選ぶ分類、読み取りやすさの順、木とグラフの使い分け、CAD の部品構成から発想した部品展開グラフ、監視画面とロボットの環境の見せ方 |
| **⑯ 20 枚 × 20 秒の短い発表をする** | [pecha-kucha/](pecha-kucha/README.md) ／ [動的版（自動送り体験・台本チェッカー・割り振りボード・遅れたときのコマ送り）](pecha-kucha/interactive-guide.html) | ペチャクチャのルールと生まれ、一言からの 20 枚の組み立て、1 枚 80〜100 字の台本と絵が主役のスライド、練習と遅れたときの立て直し |
| **⑰ 1 枚の写真の灯りをあとから変える** | [relighting/](relighting/README.md) ／ [動的版（灯りのオン・オフと色・引き算・AI のクセの掃除・光の玉・雨と霧）](relighting/interactive-guide.html) | 「その灯りだけ消した写真」との引き算で光を取り出し、明るさや色を変えて足し戻すリライティングのしくみ、リニアと HDR の使い分け、深度と法線での光の玉 |

> [!NOTE]
> **このリポジトリの設計方針**
> 1. **Claude Code と GitHub Copilot（VS Code / CLI）の両対応**：同じ題材で定義ファイル・設定ファイル・ハーネスの違いを並べて比較しています。
> 2. **「まず 1 人・標準機能」から始める**：一次情報の出典メモには**鮮度ラベル**を付け、「使わない方がよい場面」や「AI の進化で古くなる工夫」も整理しています。
> 3. **外部パッケージ不要**：付属のフック・MCP サーバー・図生成スクリプトはすべて Node.js 標準モジュールのみで動きます。

---

## 2. ガイド一覧

| フォルダ | テーマ | 基礎ガイド（図解） | Copilot 編 | 定番パターン5選 | サンプル集 | 実験手順 |
|---|---|---|---|---|---|---|
| **[agent-guide/](agent-guide/README.md)** | **サブエージェント**<br/>（AI の分担・親子構成） | [00 入門](agent-guide/docs/00_subagent-guide.md) | [01 Copilot編](agent-guide/docs/01_copilot-subagent-guide.md) | [02 パターン5選](agent-guide/docs/02_agent-patterns.md) | [samples/](agent-guide/samples/README.md) | [README](agent-guide/README.md) |
| **[hook-guide/](hook-guide/README.md)** | **フック（Hooks）**<br/>（関所・自動整形・完了ゲート） | [00 入門](hook-guide/docs/00_hook-guide.md) | [01 Copilot編](hook-guide/docs/01_copilot-hook-guide.md) | [02 パターン5選](hook-guide/docs/02_hook-patterns.md) | [samples/](hook-guide/samples/README.md) | [README](hook-guide/README.md) |
| **[mcp-guide/](mcp-guide/README.md)** | **MCP**<br/>（外部ツール・データ接続規格） | [00 入門](mcp-guide/docs/00_mcp-guide.md) | [01 Copilot編](mcp-guide/docs/01_copilot-mcp-guide.md) | [02 パターン5選](mcp-guide/docs/02_mcp-patterns.md) | [samples/](mcp-guide/samples/README.md) | [README](mcp-guide/README.md) |
| **[copilot-fusion/](copilot-fusion/README.md)** | **Copilot Fusion とハーネス**<br/>（実行管理・MCP移行・モデル協調） | [01 ハーネス移行](copilot-fusion/01_harness-local-vs-copilot.md) | [02 Fusion解説](copilot-fusion/02_copilot-fusion.md) | — | — | [README](copilot-fusion/README.md) |
| **[agent-skill/](agent-skill/README.md)** | **エージェントスキル**<br/>（基本・管理と改善ループ・階層化・制約と年表・大容量データ） | [00 基本](agent-skill/00_agent-skill-basics.md) ／ [01 管理と改善ループ](agent-skill/01_skill-management-loop.md) ／ [02 階層化と別の方法](agent-skill/02_layered-rules.md) ／ [04 制約と年表](agent-skill/04_instruction-limits-and-timeline.md) ／ [05 大容量データ](agent-skill/05_large-files-outside-git.md) | [Copilot 編](agent-skill/copilot/README.md) ／ [Claude Code 編](agent-skill/claude/README.md) | — | [copilot](agent-skill/copilot/samples/README.md) ／ [claude](agent-skill/claude/samples/README.md) ／ [shared](agent-skill/shared/README.md) | [03 依頼と結果](agent-skill/03_request-and-results.md) |
| **[uml-guide/req/](uml-guide/req/README.md)** | **UML・SysML と要求図**<br/>（要望 → 要求 → 要件 → 仕様 → 設計） | [00 言葉の定義](uml-guide/req/00_what-is-a-requirement.md) ／ [01 UML と SysML](uml-guide/req/01_uml-vs-sysml.md) ／ [02 要求図の書き方](uml-guide/req/02_requirement-diagram.md) | — | — | — | [03 要求から設計図まで](uml-guide/req/03_requirements-to-design.md) |
| **[ui-guide/](ui-guide/README.md)** | **AI アプリと普遍的な UI 設計**<br/>（4大AI UI型・UD文字・配色・エラー表示） | [00 AI UI セオリー](ui-guide/00_ai-ui-patterns.md) ／ [01 普遍 UI 基礎](ui-guide/01_universal-ui-basics.md) | — | [02 チェックリスト](ui-guide/02_design-checklist.md) | [4パターン操作体験](ui-guide/interactive-guide.html) | [README](ui-guide/README.md) |
| **[real-lite-mock/](real-lite-mock/README.md)** | **リアルライトモック開発手法**<br/>（単一HTML×3案・AI CLI＋MCP・自動デモ・本番資産化） | [00 全体像](real-lite-mock/00_concept-and-overview.md) ／ [01 ワークフロー](real-lite-mock/01_workflow-and-architecture.md) ／ [02 有効性と類似手法](real-lite-mock/02_validity-and-prior-art.md) | — | [03 プレイブック＆プロンプト](real-lite-mock/03_playbook-checklist.md) | [3案＆自動デモ体験](real-lite-mock/interactive-guide.html) | [README](real-lite-mock/README.md) |
| **[knowledge-share/](knowledge-share/README.md)** | **ナレッジシェア**<br/>（実行記録の自動蓄積・分析・スキル還元・DB/クラウドへの発展） | [00 全体像](knowledge-share/00_concept-and-landscape.md) ／ [01 蓄積方法 5 選](knowledge-share/01_lightweight-options.md) ／ [02 GitHub 実践構成](knowledge-share/02_github-architecture.md) ／ [04 この先の発展](knowledge-share/04_evolution-db-cloud.md) | — | [03 分析と雛形](knowledge-share/03_analyze-to-skills.md) | [共有の動き＆発展の切り替え](knowledge-share/interactive-guide.html) | [README](knowledge-share/README.md) |
| **[github-prj/](github-prj/README.md)** | **GitHub プロジェクト管理**<br/>（Issue Type・声ラベル・多面ビュー・WIP 制限・Insights・AI 連携） | [00 全体像](github-prj/00_why-github-projects.md) ／ [01 Issue 設計](github-prj/01_issue-design-and-taxonomy.md) ／ [02 可視化・自動化・Insights](github-prj/02_views-workflows-and-insights.md) | — | [03 AI 連携と雛形](github-prj/03_ai-driven-project-loop.md) | [ボード・WIP＆自動クローズ体験](github-prj/interactive-guide.html) | [README](github-prj/README.md) |
| **[parallel-ai-dev/](parallel-ai-dev/README.md)** | **パラレル AI 開発**<br/>（Copilot クラウド・VS Code 隔離・競合ゼロ分割・AI 解消・他ツール比較） | [00 隔離 4 方式](parallel-ai-dev/00_why-serial-fails-and-isolation.md) ／ [02 分割＆競合解消](parallel-ai-dev/02_conflict-free-split-and-merge.md) | [01 Copilot 実践](parallel-ai-dev/01_github-copilot-parallel-playbook.md) | [03 他ツール比較＆雛形](parallel-ai-dev/03_cross-tool-comparison-and-templates.md) | [現場診断＆並列マージ体験](parallel-ai-dev/interactive-guide.html) | [README](parallel-ai-dev/README.md) |
| **[work-tree/](work-tree/README.md)** | **Git Worktree 徹底解説**<br/>（一言まとめ・5 大トラブル現場図解・AI 自然言語プロンプト・救急復旧） | [00 仕組みと現在地](work-tree/00_what-is-worktree-and-status.md) ／ [01 5 大トラブル図解](work-tree/01_why-it-gets-messy-five-traps.md) | — | [02 AI プロンプト＆復旧](work-tree/02_safe-lifecycle-and-recovery.md) | [5 大トラブル図解＆動作フロー](work-tree/interactive-guide.html) | [README](work-tree/README.md) |
| **[feedback-loop/](feedback-loop/README.md)** | **フィードバックループ**<br/>（5 つの部品・再発防止のはしご・4 つのループ・GitHub での自動化・クラウド） | [00 全体像](feedback-loop/00_what-is-a-feedback-loop.md) ／ [01 再発防止のはしご](feedback-loop/01_recurrence-prevention.md) ／ [02 4 つのループ](feedback-loop/02_four-loops.md) ／ [04 クラウドへ](feedback-loop/04_grow-to-cloud.md) | — | [03 手元と GitHub の雛形](feedback-loop/03_github-automation.md) | [シミュレーター・コマ送り・雛形コピー](feedback-loop/interactive-guide.html) | [README](feedback-loop/README.md) |
| **[knowledge-input/](knowledge-input/README.md)** | **ナレッジインプット**<br/>（4 種類の情報・渡し方・カードと注入・検査・入れ方の流れ・DB へ） | [00 全体像](knowledge-input/00_four-kinds-of-knowledge.md) ／ [01 4 つの渡し方](knowledge-input/01_four-ways-to-deliver.md) ／ [04 DB・クラウドへ](knowledge-input/04_grow-to-db.md) | — | [02 構造とコード](knowledge-input/02_structure-the-knowledge.md) ／ [03 入れ方の流れ](knowledge-input/03_input-workflow.md) | [仕分け・1 束の組み立て・雛形コピー](knowledge-input/interactive-guide.html) | [README](knowledge-input/README.md) |
| **[info-visualize/](info-visualize/README.md)** | **情報の可視化カタログ**<br/>（13 分類・読み取りやすさ・木とグラフ・部品展開グラフ・ダッシュボード・状態と環境） | [00 選び方](info-visualize/00_how-to-choose.md) ／ [01 数](info-visualize/01_numbers.md) ／ [02 構造](info-visualize/02_structures.md) ／ [03 出来事と考え](info-visualize/03_events-and-ideas.md) | — | [04 応用](info-visualize/04_applied.md) ／ [05 状態と環境](info-visualize/05_status-and-environment.md) | [71 種の触れるカタログ](info-visualize/interactive-guide.html) | [README](info-visualize/README.md) |
| **[pecha-kucha/](pecha-kucha/README.md)** | **ペチャクチャ（PechaKucha 20×20）**<br/>（ルールと生まれ・20 枚の組み立て・台本とスライド・練習と本番） | [00 ペチャクチャとは](pecha-kucha/00_what-is-pechakucha.md) ／ [01 20 枚の組み立て](pecha-kucha/01_build-20-slides.md) ／ [02 台本とスライド](pecha-kucha/02_script-and-visuals.md) ／ [03 練習と本番](pecha-kucha/03_rehearse-and-present.md) | — | [04 構成例とよくある失敗](pecha-kucha/04_example-and-pitfalls.md) | [自動送り体験・台本チェッカー](pecha-kucha/interactive-guide.html) | [README](pecha-kucha/README.md) |
| **[relighting/](relighting/README.md)** | **リライティング（写真の照明を後から変える）**<br/>（光の取り出し・暗くする／明るくする計算・光の玉と雨・霧・カメラ） | [00 リライティングとは](relighting/00_what-is-relighting.md) ／ [01 光の取り出し方](relighting/01_extract-light-layers.md) ／ [02 暗くする・明るくする](relighting/02_dim-and-brighten.md) ／ [03 光の玉・雨・霧・カメラ](relighting/03_light-orb-rain-camera.md) | — | [04 自分で試すには](relighting/04_try-it-yourself.md) | [灯りのオン・オフと光の玉](relighting/interactive-guide.html) | [README](relighting/README.md) |

---

## 3. フォルダ構成

```text
agent-study/
├─ index.html                ← 🏠 学習ポータル（絵でわかる全体案内＆全 17 ガイドへジャンプ）
├─ README.md                 ← この全体案内
├─ assets/                   ← 全体像のベクター図＆ポータル用イラスト（assets/portal/）
├─ agent-guide/              ← ① サブエージェント（AI の分担・親子構成）
│   ├─ docs/                 … 読み物3本（00 / 01 / 02）＋ SVGベクター図解
│   ├─ info/                 … 一次情報の出典メモ（21件、鮮度ラベルつき）
│   ├─ samples/              … パターン別の定義ファイル見本（01〜05）
│   └─ scripts/ prompts/ output/ … 計測実験環境＆実測レポート
│
├─ hook-guide/               ← ② フック（関所・自動整形・完了ゲート）
│   ├─ docs/                 … 読み物4本（00 / 01 / 02 / 03）＋ SVGベクター図解
│   ├─ info/                 … 一次情報の出典メモ（10件、鮮度ラベルつき）
│   ├─ samples/              … パターン別の設定・スクリプト見本（01〜05）
│   └─ hooks/ scripts/ prompts/ output/ … 1秒ローカル検証＆計測実験環境
│
├─ mcp-guide/                ← ③ MCP（外部ツール・データ接続の共通規格）
│   ├─ docs/                 … 読み物3本（00 / 01 / 02）＋ SVGベクター図解
│   ├─ info/                 … 一次情報の出典メモ（10件、鮮度ラベルつき）
│   ├─ samples/              … パターン別のサーバー・設定見本（01〜05）
│   └─ servers/ data/ scripts/ prompts/ output/ … 1秒通信検証＆計測実験環境
│
├─ copilot-fusion/           ← ④ Copilot Fusion とハーネス（図解ガイド）
│   ├─ 01_harness-local-vs-copilot.md … Local / Copilot 比較と MCP 移行
│   ├─ 02_copilot-fusion.md           … Fusion の3方式・Auto 等との比較
│   ├─ assets/                        … SVGベクター図解（13枚）
│   └─ scripts/                       … 図の再生成スクリプト
│
├─ agent-skill/              ← エージェントスキル（基本・管理と改善ループ・階層化・制約と年表・大容量データ）
│   ├─ 00〜05 *.md                     … 共通の考え方（依頼と結果の記録を含む）
│   ├─ copilot/ claude/               … 製品ごとの組み方ガイド・図・動くサンプル（同じ形）
│   ├─ shared/                        … 共通の道具（利用ログ・棚卸し・大容量データの目録）
│   ├─ assets/ info/                  … SVGベクター図解（全59枚のうち共通25枚）／出典メモ
│   └─ scripts/                       … 図の再生成・サンプルの動作確認
│
├─ uml-guide/req/            ← ⑤ UML・SysML と要求図（図解ガイド＋動的版）
│   ├─ 00〜03 *.md                     … 言葉の定義・UML と SysML の比較・要求図の書き方・設計図への落とし込み
│   ├─ assets/                        … SVGベクター図解（19枚）
│   └─ scripts/                       … 図の再生成スクリプト
│
├─ ui-guide/                 ← ⑥ AI アプリと普遍的な UI 設計（セオリー＋操作サンプル付き動的版）
│   ├─ 00_ai-ui-patterns.md           … AI 活用アプリの 4 大 UI パターンと AI 特有 UX 原則
│   ├─ 01_universal-ui-basics.md      … 視線誘導・アフォーダンス・UD 文字・WCAG 配色・エラー表示
│   ├─ 02_design-checklist.md         … 実践チェックリスト＆アンチパターン集
│   └─ interactive-guide.html         … 4 パターン操作感ミニアプリ＋ビフォー/アフター体験
│
├─ real-lite-mock/           ← ⑦ リアルライトモック開発手法（超高速試作 → 本番資産化＋動的版）
│   ├─ 00〜03 *.md                    … コンセプト・ワークフロー・有効性と類似手法・実践プレイブック
│   ├─ assets/                        … SVG ベクター図解（9 枚）
│   └─ interactive-guide.html         … 3 パターン並行試作×▶自動再生デモ体験＆コピペ用プロンプト
│
├─ knowledge-share/          ← ⑨ ナレッジシェア（実行記録を GitHub に溜めて AI を育てる＋動的版）
│   ├─ 00〜04 *.md                    … 全体像・蓄積方法・GitHub 実践構成（大きなファイルの置き場を含む）・分析と雛形・DB/クラウドへの発展
│   ├─ assets/                        … SVG ベクター図解（16 枚）
│   └─ interactive-guide.html         … 5 案比較・共有の動き・1/2 リポ＆大きなファイルの置き場の診断・雛形コピー・発展の切り替え
│
├─ github-prj/               ← ⑩ GitHub プロジェクト管理（Issues × Projects × Insights × AI＋動的版）
│   ├─ 00〜03 *.md / sources.md       … 全体像・3 軸分類・多面ビュー＆WIP制限・自動クローズ・AI 連携＆認証解説
│   ├─ assets/                        … SVG ベクター図解（10 枚）
│   └─ interactive-guide.html         … 3 軸分類・WIP 上限体験ボード・PR 自動クローズ連動デモ
│
├─ parallel-ai-dev/          ← ⑪ パラレル AI 開発（GitHub Copilot 主体の並列機能開発＋動的版）
│   ├─ 00〜03 *.md / sources.md       … 隔離 4 方式・Copilot クラウド＆VS Code・競合ゼロ分割＆AI 解消・他ツール比較
│   ├─ assets/                        … SVG ベクター図解（7 枚）
│   └─ interactive-guide.html         … 方式診断（具体手順付き）・並列指示書ジェネレーター・汎用プロンプト 4 選
│
├─ work-tree/                ← ⑫ Git Worktree 徹底解説（一言まとめ・5 大トラブル図解・AI プロンプト＋動的版）
│   ├─ 00〜02 *.md / sources.md       … 一言まとめと現在地・5 大トラブル現場図解・AI 指示プロンプト＆裏コマンド解説
│   ├─ assets/                        … SVG ベクター図解（9 枚）
│   └─ interactive-guide.html         … 一言まとめ・5 大トラブル図解・4 ステップ動作フロー・AI プロンプト 4 選
│
├─ feedback-loop/            ← ⑬ フィードバックループ（同じミスを二度と起こさない自己改善＋動的版）
│   ├─ 00〜04 *.md / sources.md       … 5 つの部品・再発防止のはしご・4 つのループ・手元と GitHub の自動化・クラウドへ
│   ├─ assets/                        … SVG ベクター図解（10 枚）
│   └─ interactive-guide.html         … 同じミスのシミュレーター・はしご診断・コマ送り・段階の切り替え・雛形 11 種
│
├─ knowledge-input/          ← ⑭ ナレッジインプット（ルール・顧客別ルール・ノウハウの入れ方＋動的版）
│   ├─ 00〜04 *.md / sources.md       … 4 種類の情報・4 つの渡し方・構造とコード・入れ方の流れ・DB/クラウドへ
│   ├─ assets/                        … SVG ベクター図解（10 枚）
│   └─ interactive-guide.html         … 仕分けクイズ・1 束の組み立てと検査・優先順・コマ送り・雛形 14 種
│
├─ info-visualize/           ← ⑮ 情報の可視化カタログ（13 分類・71 種を触って選ぶ＋動的版）
│   ├─ 00〜05 *.md / sources.md       … 選び方・数・構造・出来事と考え・応用（部品展開グラフ・ダッシュボード）・状態と環境
│   ├─ assets/                        … SVG ベクター図解（14 枚・すべて静止画）
│   └─ interactive-guide.html         … 71 種の触れるカタログ・部品展開グラフ・連動ダッシュボード・失敗と代わり・Mermaid
│
├─ pecha-kucha/              ← ⑯ ペチャクチャ（20 枚 × 20 秒の発表の作り方＋動的版）
│   ├─ 00〜04 *.md / sources.md       … ルールと生まれ・20 枚の組み立て・台本とスライド・練習と本番・構成例とよくある失敗
│   ├─ assets/                        … SVG ベクター図解（9 枚）
│   └─ interactive-guide.html         … 自動送り体験・台本チェッカー・割り振りボード・遅れたときのコマ送り・チェックリスト
│
├─ relighting/               ← ⑰ リライティング（写真の灯りをあとから消す・点ける＋動的版）
│   ├─ 00〜04 *.md / sources.md       … 光は足し算・光の取り出し方と掃除・暗くする／明るくする計算・光の玉と雨・霧・自分で試す
│   ├─ assets/                        … SVG ベクター図解（14 枚）
│   └─ interactive-guide.html         … 路地をブラウザで描き、灯りのオン・オフと色・引き算・光の玉・雨と霧を実際に計算
│
└─ scripts/                  ← 一括検証（npm test）と SVG 図の共通描画キット
```
