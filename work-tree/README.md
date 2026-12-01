# Git Worktree（ワークツリー）徹底解説ガイド — 一言でわかる仕組み・5 大トラブル図解・AI への頼み方

> [!IMPORTANT]
> **📌 他の人に「Git Worktree って何？」と聞かれたら、この一言！**
> - **一言でいうと**：**「1 つの Git リポジトリ（履歴の本棚）を共有したまま、別々のブランチを開ける作業フォルダ（机）をもう 1 つ増やす機能」**（Git 本体の標準機能）です。
> - **何ができるようになるの？**：いまの作業を途中で退避（`stash`）したり重たい `clone` をやり直したりせず、**「自分の作業」と「AI の別機能開発」を別々のフォルダで衝突させずに同時進行** できます。

![1つの.git倉庫を共有し複数の作業フォルダを持つGit Worktreeの内部構造図](assets/wt-01-internal-architecture.svg)

> [!TIP]
> **まず触ってわかる！ブラウザで開く動的ガイド（ビルド・外部通信不要）**
> - **[Git Worktree わかる動的ガイド（interactive-guide.html）](interactive-guide.html)**（図も表示する場合はこのフォルダごと利用してください）
>   - 人に説明できる一言まとめ、`stash` / `worktree` / `clone` 比較、**5 大トラブル現場図解**、**1 ステップずつ目で追える Worktree 動作フロー**、**AI へ自然言語で頼むプロンプト 4 選（裏で動くコマンド解説つき）** を収録！
>
> **30 秒でわかる要点（4 つの結論）**
> 1. **1 つの `.git` 倉庫＋複数の作業机**：履歴を二重コピーしないので 1 秒未満で別フォルダを増やせる。
> 2. **AI 時代に大復権、ただし「手動よりツール・AI 任せ」が正解**：仕組みは並列 AI 開発の標準基盤として再評価されている一方、人間が手打ちで管理するとごちゃごちゃしやすい。今は **Copilot クラウド実行** や **VS Code / Claude Code の自動管理**、あるいは **AI への自然言語指示** で扱うのが王道。
> 3. **以前ごちゃごちゃした原因は誰でも踏む 5 つの罠**：フォルダを手動削除して管理記録だけ残る・同じブランチの重複禁止・ブランチ残存・除外設定なしの入れ子配置・依存/ポート衝突の 5 つを図で見れば一発で腑に落ちる。
> 4. **コマンド暗記は不要**：実運用では AI に自然言語で「並列開発したい」「状態を診断して片付けて」と頼めば安全に進められる（裏で叩くコマンドも合わせて解説）。

---

## 今週やること（最短ルート）

1. **まず仕組みと 5 大トラブル図解を 3 分で眺める**（[00 章](00_what-is-worktree-and-status.md)／[01 章](01_why-it-gets-messy-five-traps.md)）：以前の混乱の原因がスッと晴れます。
2. **手元に昔の残骸がないか AI に診断させる**（[02 章のプロンプト③](02_safe-lifecycle-and-recovery.md)）：自然言語で頼むだけで現状の表と安全な片付け手順を出してくれます。
3. **今後の並列開発は「クラウド → 自動 Worktree → AI に頼む」の順で選ぶ**：手動で苦労せず安全に回せます。

---

## どこから読むか（目的別マップ）

| 知りたいこと | 読むファイル | 主な内容 |
|---|---|---|
| **まず絵とステップ解説で直感的に理解したい** | [interactive-guide.html](interactive-guide.html) | 一言まとめ、5 大トラブル現場図解、4 ステップ動作フロー、AI 指示プロンプト 4 選 |
| **一言で何か・古いのか今推奨されているのか知りたい** | [00. 全体像：一言まとめ・仕組みと AI 時代の現在地](00_what-is-worktree-and-status.md) | 10 秒で伝わる説明、内部構造、Git 2.5 からの歴史と現在地、`stash`・`clone` 比較 |
| **以前ごちゃごちゃになった原因を図で理解したい** | [01. なぜごちゃごちゃになるのか？ 5 大トラブル現場図解](01_why-it-gets-messy-five-traps.md) | 手動削除の残骸・重複禁止・ブランチ残存・除外なしの入れ子配置・依存/ポート衝突を図で徹底解説 |
| **AI にどう指示を出せばいいか・裏コマンドを知りたい** | [02. AI への頼み方プロンプト 4 選 ＆ 裏で動くコマンド解説](02_safe-lifecycle-and-recovery.md) | 自然言語プロンプト 4 種＋裏コマンド解説、安全な一生 4 ステップ、救急復旧 3 ステップ |
| **Git 公式ドキュメントの出典を確認したい** | [sources.md](sources.md) | `git-worktree` 公式マニュアル・Git リリースノート・VS Code / Claude Code 等の公式資料一覧と本ガイドの運用目安 |

---

## 収録ベクター図解（SVG 全 9 枚）

| 図 | テーマ | 主な収録章 |
|---|---|---|
| [wt-01](assets/wt-01-internal-architecture.svg) | **内部構造**：1 つの `.git` 倉庫を共有し、複数の作業机（フォルダ）を持つ樹形図 | README / 00 |
| [wt-02](assets/wt-02-stash-clone-worktree.svg) | **3 方式比較**：`git stash` vs. `git worktree` vs. 別フォルダ `git clone` | 00 |
| [wt-trap-01](assets/wt-trap-01-manual-delete.svg) | **罠① 構造図**：フォルダだけ手動削除し `.git` 管理記録が残る（`remove` / `prune` で解決） | 01 / HTML |
| [wt-trap-02](assets/wt-trap-02-same-branch.svg) | **罠② 構造図**：同じ `main` ブランチの重複禁止（PR マージで解決） | 01 / HTML |
| [wt-trap-03](assets/wt-trap-03-lingering-branch.svg) | **罠③ 構造図**：フォルダ削除後も `.git` 倉庫に古いブランチが残る（`branch -d` セット） | 01 / HTML |
| [wt-trap-04](assets/wt-trap-04-nested-folder.svg) | **罠④ 構造図**：除外設定なしの入れ子配置（要注意）vs. 兄弟フォルダ配置（おすすめ）・`.gitignore` による除外 | 01 / HTML |
| [wt-trap-05](assets/wt-trap-05-deps-and-port.svg) | **罠⑤ 構造図**：未追跡ファイル（`node_modules`/`.env`）欠落＆ポート 3000 衝突と解決 | 01 / HTML |
| [wt-04](assets/wt-04-safe-lifecycle.svg) | **正しい一生 4 ステップ**：兄弟フォルダに作成 → PR マージ → 正規削除 → ブランチ整理 | 02 |
| [wt-05](assets/wt-05-decision-and-recovery.svg) | **今どきの判断 ＆ 救急復旧**：クラウド／自動管理／手動の優先順と復旧 3 ステップ | 02 |

---

## 関連ガイド（このリポジトリ内）

- [parallel-ai-dev/README.md](../parallel-ai-dev/README.md) — Git Worktree を含む 4 つの隔離方式を使って、GitHub Copilot 主体で複数機能を並列開発する実践ガイド
- [github-prj/README.md](../github-prj/README.md) — 並列に作った PR を Issue・Projects・Insights と連動させて自動管理する方法

---

## フォルダ構成

```text
work-tree/
├─ README.md                            ← この全体案内（一言まとめ付き）
├─ 00_what-is-worktree-and-status.md    ← 一言まとめ・仕組み・AI時代の現在地・3方式比較
├─ 01_why-it-gets-messy-five-traps.md   ← なぜごちゃごちゃになるのか？ 5大トラブル現場図解
├─ 02_safe-lifecycle-and-recovery.md    ← AIへの自然言語プロンプト4選・裏コマンド解説・救急復旧
├─ sources.md                           ← Git公式マニュアル等の出典一覧と運用目安の区別
├─ interactive-guide.html               ← 5大トラブル図解・4ステップ動作フロー・AIプロンプト集付き動的ガイド
└─ assets/                              ← 説明用ベクター図解（SVG 全 9 枚）
```
