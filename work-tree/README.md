# Git Worktree（ワークツリー）徹底解説ガイド — 正しい仕組み・以前ごちゃごちゃした原因・AI 時代の賢い付き合い方

**「以前ワークツリーを使ったら、状態がよくわからずごちゃごちゃになってしまった…」そのモヤモヤを今日スッキリ解消しよう。**  
Git Worktree は 2015 年（Git 2.5）からある由緒正しい標準機能であり、**AI エージェント並列開発の時代に「ローカル隔離の標準基盤」として再注目**されています。一方で、人間が手打ちで管理すると誰もが踏む **5 つの構造的な罠** があります。本ガイドでは、仕組み・歴史と現在地・失敗の原因・安全な使い方＆復旧手順・AI に任せる方法までを図解でわかりやすく整理します。

![1つの.git倉庫を共有し複数の作業フォルダを持つGit Worktreeの内部構造図](assets/wt-01-internal-architecture.svg)

> [!TIP]
> **まず触ってわかる！ブラウザで開く動的ガイド（ビルド・外部通信不要）**
> - **[Git Worktree わかる動的ガイド（interactive-guide.html）](interactive-guide.html)**（図も表示する場合はこのフォルダごと利用してください）
>   - `stash` / `clone` / `worktree` 比較、**「なぜごちゃごちゃしたのか？」5 大トラブル診断**、**`add`→`remove`・幽霊 `prunable` 発生→`prune` 復旧をリアルタイム体験できるシミュレーター**、安全コマンド＆AI 掃除プロンプト集を収録！
>
> **30 秒でわかる要点（4 つの結論）**
> 1. **正体は「1 つの `.git` 倉庫＋複数の作業机（フォルダ）」**：履歴データを二重コピーせず一瞬で別ブランチ用のフォルダを増やせる仕組み。
> 2. **今は推奨されているの？ → 「仕組みは超推奨、ただし手動管理よりツール任せがトレンド」**：AI 並列開発の裏方基盤として大復権しているが、人間が手打ちすると管理疲れしやすい。今は **Copilot クラウド実行** や **VS Code / Claude Code の自動 Worktree 機能** に任せるのが王道。
> 3. **以前ごちゃごちゃした原因はあなたのせいではない**：フォルダの手動削除による「幽霊台帳（`prunable`）」や「同じブランチの重複禁止」「削除してもブランチが残る」など、誰でも踏む 5 つの罠がある。
> 4. **手動で触るなら 5 コマンド＋「兄弟フォルダに置く」だけ守れば安全**：万が一変な状態になっても `git worktree list -v` と `prune` / `repair`（または AI への整理依頼）でいつでもきれいに復旧できる。

---

## 今週やること（最短ルート）

1. **まず仕組みと 5 つの罠を 3 分で理解する**（[00 章](00_what-is-worktree-and-status.md)／[01 章](01_why-it-gets-messy-five-traps.md)）：以前の混乱の正体がスッと腑に落ちます。
2. **手元のリポジトリに過去の残骸がないか確認する**（[02 章](02_safe-lifecycle-and-recovery.md)）：`git worktree list -v` を叩いてスッキリしているか確認し、`prunable` があれば `git worktree prune` で掃除する。
3. **今後は「手動」ではなく「ツール自動管理」を第一候補にする**：VS Code の **Worktree Isolation** や **GitHub Copilot Coding Agent（クラウド）** を使えば、作成も後片付けも人間が意識せずに済みます。

---

## どこから読むか（目的別マップ）

| 知りたいこと | 読むファイル | 主な内容 |
|---|---|---|
| **まず触って動き・トラブル診断・幽霊復旧を体験したい** | [interactive-guide.html](interactive-guide.html) | 3 方式比較、5 大トラブル診断、リアルタイム Worktree シミュレーター、コマンドコピー |
| **Worktree とは何か、古いのか今推奨されているのか知りたい** | [00. 全体像：仕組み・歴史と AI 時代の現在地](00_what-is-worktree-and-status.md) | 内部構造（`.git` 共有）、Git 2.5 からの歴史、なぜ今再評価されているか、`stash`・`clone` との比較 |
| **以前ごちゃごちゃになった原因と注意点をはっきり知りたい** | [01. なぜごちゃごちゃになるのか？ 5 大ハマりポイント](01_why-it-gets-messy-five-traps.md) | 幽霊台帳・重複禁止・ブランチ残存・入れ子配置・未追跡＆ポート衝突の原因と対策 |
| **安全な使い方・壊れた時の復旧手順・AI に任せる方法を知りたい** | [02. 安全運用 5 コマンド・救急復旧・AI 任せのコツ](02_safe-lifecycle-and-recovery.md) | 正しい一生 4 ステップ、救急復旧 3 ステップ、AI 整理プロンプト、今どきの使い分け判断 |
| **Git 公式ドキュメントの出典を確認したい** | [sources.md](sources.md) | `git-worktree` 公式マニュアル・VS Code / Claude Code 公式資料一覧と本ガイドの運用目安 |

---

## 収録ベクター図解（SVG 全 5 枚）

| 図 | テーマ | 主な収録章 |
|---|---|---|
| [wt-01](assets/wt-01-internal-architecture.svg) | **内部構造**：1 つの `.git` 倉庫を共有し、複数の作業机（フォルダ）を持つ仕組み | README / 00 |
| [wt-02](assets/wt-02-stash-clone-worktree.svg) | **3 方式比較**：`git stash` vs. `git worktree` vs. 別フォルダ `git clone` | 00 |
| [wt-03](assets/wt-03-five-traps.svg) | **5 大ハマりポイント**：以前ごちゃごちゃになった構造的な原因と一発対策 | 01 |
| [wt-04](assets/wt-04-safe-lifecycle.svg) | **正しい一生 4 ステップ**：兄弟フォルダに `add` → PR マージ → `remove` → `branch -d` | 02 |
| [wt-05](assets/wt-05-decision-and-recovery.svg) | **今どきの判断 ＆ 救急復旧**：クラウド／自動管理／手動の優先順と 3 ステップ復旧 | 02 |

---

## 関連ガイド（このリポジトリ内）

- [parallel-ai-dev/README.md](../parallel-ai-dev/README.md) — Git Worktree を含む 4 つの隔離方式を使って、GitHub Copilot 主体で複数機能を並列開発する実践ガイド
- [github-prj/README.md](../github-prj/README.md) — 並列に作った PR を Issue・Projects・Insights と連動させて自動管理する方法

---

## フォルダ構成

```text
work-tree/
├─ README.md                            ← この全体案内
├─ 00_what-is-worktree-and-status.md    ← 仕組み・歴史・AI時代の現在地・3方式比較
├─ 01_why-it-gets-messy-five-traps.md   ← なぜごちゃごちゃになるのか？ 5大ハマりポイント
├─ 02_safe-lifecycle-and-recovery.md    ← 安全運用5コマンド・救急復旧3ステップ・AIに任せるコツ
├─ sources.md                           ← Git公式マニュアル等の出典一覧と運用目安の区別
├─ interactive-guide.html               ← トラブル診断・ライフサイクル＆幽霊復旧シミュレーター付き動的ガイド
└─ assets/                              ← 説明用ベクター図解（SVG 全 5 枚）
```
