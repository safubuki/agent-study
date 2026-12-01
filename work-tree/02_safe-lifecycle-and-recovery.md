# 02. もう迷わない！安全運用 5 コマンド ＆ 壊れた時の救急復旧レシピ

5 つの罠の正体さえわかってしまえば、Worktree の運用は驚くほどシンプルです。ここでは **「これだけ覚えればよい 5 コマンド」**、**「変な状態になったときの救急復旧 3 ステップ」**、そして **「AI に管理を任せるコツ」** をまとめます。

---

## 1. ごちゃごちゃにしない「Worktree の正しい一生（4 ステップ）」

![Git Worktreeの安全なライフサイクル5ステップ図](assets/wt-04-safe-lifecycle.svg)

手動で使う場合に覚えるコマンドは、次の **5 つだけ** です（[sources.md](sources.md) G1）。

| 目的 | コマンド | ポイント |
|---|---|---|
| **① 作る** | `git worktree add -b feat/a ../my-app-feat-a main` | 必ず **兄弟フォルダ（`../`）** に置き、新ブランチ `-b` とセットで作る |
| **② 見る** | `git worktree list -v` | 今どのフォルダがどのブランチを開いているか、幽霊（`prunable`）がないかを一発確認 |
| **③ 消す** | `git worktree remove ../my-app-feat-a` | フォルダと `.git` 台帳を同時に正規削除（未保存があると安全のため止めてくれる） |
| **④ 幽霊掃除** | `git worktree prune -n` → `git worktree prune` | 手でフォルダを消してしまった後の台帳ゴミを一掃（`-n` で事前確認） |
| **⑤ 移動修復** | `git worktree repair` | Worktree フォルダを手動で別パスへ動かしてしまった後にリンクを再接続 |

### 安全な 1 サイクル（コピペ手順）

```powershell
# 1. メインリポジトリ（例: C:\git_home\my-app）から兄弟フォルダに新 Worktree を作成
git worktree add -b feat/export-csv ../my-app-export-csv main

# 2. 新フォルダへ移動して作業（VS Code や AI セッションで別ウィンドウとして開く）
cd ../my-app-export-csv
# ... 編集・テスト・コミット ...
git push -u origin feat/export-csv
gh pr create --fill
# → GitHub 上で PR をレビュー＆マージ！

# 3. メインフォルダに戻り、Worktree と不要ブランチをセットで片付ける
cd ../my-app
git pull origin main
git worktree remove ../my-app-export-csv
git branch -d feat/export-csv

# 4. 最後に一覧を確認（メイン 1 行だけになっていれば完璧！）
git worktree list -v
```

> [!TIP]
> **ローカルで直接マージしようとしないのが最大のコツ**  
> 追加 Worktree から `git push` → **GitHub 上で PR をマージ** すれば、「`main` が他でチェックアウトされていてマージできない！」という罠②に一切出会わずに済みます。

---

## 2. すでに変な状態になってしまった時の「救急復旧 3 ステップ」

![今どきのWorktreeとの付き合い方判断チャートと救急復旧3ステップ](assets/wt-05-decision-and-recovery.svg)

「昔作った Worktree が残っていて怖い」「よくわからないエラーが出る」ときは、次の 3 ステップを上から順に実行するだけで安全に元へ戻せます。

### STEP 1：現状を丸裸にする（見るだけで何も壊さない）
```powershell
git worktree list -v
```
出力に次のような印が付いていないか確認します。
- `prunable`：フォルダがすでに消えていて、`.git` 内の幽霊台帳だけ残っている状態
- `locked`：`git worktree lock` で削除保護されている状態（外すには `git worktree unlock <パス>`）

### STEP 2：幽霊台帳を事前確認してから掃除する
```powershell
# まず -n（ドライラン）で何が消えるか確認
git worktree prune -n -v

# 問題なければ実行して幽霊台帳を掃除
git worktree prune -v
```
※もしフォルダを消したのではなく「別の場所へ移動しただけ」なら、代わりに `git worktree repair <移動先のパス>` を実行するとリンクが修復されます。

### STEP 3：残っている不要フォルダとブランチを正規削除する
- まだフォルダが残っている Worktree は、念のため中に入って `git status` で必要な未コミット変更がないか確認します（必要ならコミット＆push）。
- 不要と確認できたら、メインフォルダに戻って正規コマンドで片付けます。
```powershell
git worktree remove <不要なWorktreeのパス>
# もし不要な一時ファイルが残っていて削除を拒否されたら、中身を確認したうえで -f
# git worktree remove -f <不要なWorktreeのパス>

# マージ済みの不要ブランチを削除（未マージなら安全のため止めてくれる）
git branch -d <不要なブランチ名>
```

---

## 3. AI 時代の結論：管理そのものを AI・ツールに任せる

### ① 最初から「自動管理ツール」を使う（一番ラク）
- **第 1 選択（クラウド隔離）**：GitHub Copilot Coding Agent を使えば、そもそもローカルに Worktree を作らず並列開発できる。
- **第 2 選択（IDE / AI の自動 Worktree）**：VS Code の **Worktree Isolation** や Claude Code の **`--worktree`** を使えば、作成・命名・後片付けまでツール側が面倒を見てくれる（[parallel-ai-dev ガイド](../parallel-ai-dev/README.md) 参照）。

### ② 手動で管理に迷ったら、AI に「現状診断＆掃除コマンド作成」を頼む
AI は `git worktree list -v` や `git status` の出力を正確に読み解けます。自分で闇雲に消す前に、Copilot Chat 等に次のプロンプトを投げるだけで安全に片付けられます。

```text
このリポジトリで `git worktree list -v` と `git branch -vv` を実行して現状を診断してください。
以下の観点で、今どうなっているかを日本語でわかりやすく表にまとめてください（まだ削除コマンドは実行しないでください）。

1. 生きている Worktree と対応ブランチ、未コミット変更の有無
2. prunable（幽霊台帳）や不要な残骸の有無
3. 安全にクリーンアップするための推奨コマンド手順
```

---

▶ 出典の確認：[sources.md — Git 公式マニュアル等の出典一覧と運用目安の区別](sources.md)  
▶ あわせて読む：[parallel-ai-dev ガイド（GitHub Copilot 主体のパラレル AI 開発）](../parallel-ai-dev/README.md)
