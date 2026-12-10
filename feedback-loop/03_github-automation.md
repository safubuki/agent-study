# 03. 手元と GitHub で「意識せずに回す」— 段階的な自動化とコピペ雛形

ループは、最初から自動にしなくてかまいません。**まず手で 1 周回し、手順が決まったところから自動にしていく**のが、いちばん失敗しにくい進め方です。

![自動化の 4 段階ごとに、始める・集める・まとめる・案を作る・確かめる・採用するを誰が担当するか。1 手で回すは全部を人が週 30 分ほど、2 手元で自動は人が呼んで採用、3 GitHub で自動は人はマージだけ、4 クラウドで常時は人が選別と採用。どの段階でも採用はいつも人](assets/fl-07-automation-levels.svg)

図は、段階が進むと「人」のマスが減っていく様子です。右端の **「採用する」の列だけは、どの段階でも人** のままです。ここを自動にしないのが、このガイドのいちばん大事な決まりです（理由は [00 章 5 節](00_what-is-a-feedback-loop.md#5-自動にしてよいところ人が決めるところ)）。

| 段階 | どう回すか | 向いている時期 |
|---|---|---|
| **① 手で回す** | 週 1 回、コマンド 1 行で指摘を集め、AI に聞く | 最初の 1 か月。手順を決める時期 |
| **② 手元で自動** | 手順をスキル（`/weekly-lessons`）にして、AI に任せる | 手順が 2〜3 回同じになったら |
| **③ GitHub で自動** | Actions が毎週まとめ Issue を作り、AI が教訓の PR を下書きする | チームで回すとき |
| **④ クラウドで常時** | 本番の記録を毎日自動で採点・評価する | 利用者が増え、サービスにするとき（[04 章](04_grow-to-cloud.md)） |

**いきなり ③ から始めない**のがコツです。手で 1〜2 周回すと、「どの指摘を数えるか」「どこに書けば効くか」が自分たちのリポジトリで分かります。それが分かる前に自動にすると、役に立たないまとめ Issue が毎週届き、誰も読まなくなります。

この章の雛形は ②〜⑨ です（雛形① の教訓カードは [01 章 4 節](01_recurrence-prevention.md#4-教訓カードなぜとどこに効かせたかを-1-枚に)）。[動的ガイド](interactive-guide.html) からワンクリックでコピーもできます。

---

## 1. 段階 ①：手で回す（週 1 回 30 分）

**雛形②：先週のレビュー指摘を集めるコマンド**（`gh` にログイン済みの PC で実行）

```bash
# Git Bash / macOS / Linux：7 日前からのレビュー指摘を 1 行 1 件で保存
SINCE=$(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%SZ)    # macOS は: date -u -v-7d +%Y-%m-%dT%H:%M:%SZ
gh api "repos/my-org/my-cad-ai-app/pulls/comments?since=${SINCE}&per_page=100" --paginate \
  --jq '.[] | {pr: (.pull_request_url | split("/") | last), path, line, user: .user.login, body, url: .html_url}' \
  > review-comments.jsonl
```

```powershell
# PowerShell
$since = (Get-Date).ToUniversalTime().AddDays(-7).ToString("yyyy-MM-ddTHH:mm:ssZ")
gh api "repos/my-org/my-cad-ai-app/pulls/comments?since=$since&per_page=100" --paginate `
  --jq '.[] | {pr: (.pull_request_url | split("/") | last), path, line, user: .user.login, body, url: .html_url}' `
  > review-comments.jsonl
```

- `pulls/comments` は、リポジトリの全 PR のレビューコメント（コードの行に付いたもの）を返します。`since` で「この日時以降に更新されたもの」に絞れます。
- 出てきた `review-comments.jsonl` を AI に渡し、次の **雛形③** で聞きます。

**雛形③：くり返している指摘をまとめるプロンプト**

```text
review-comments.jsonl は、先週の PR のレビュー指摘です（1 行 1 件）。
1. 同じ趣旨の指摘をまとめ、「くり返している指摘」を件数の多い順に最大 3 つ挙げてください。1 回だけのものは除きます。
2. それぞれ表で答えてください：指摘の要約／件数／PR 番号／原因の仮説／
   再発防止のはしごの段（2 AI に伝える・3 毎回試す・4 機械で止める）／反映先のファイル／足す 1 行の案。
3. 機械で判定できるもの（単位の有無、禁止の書き方など）は、4 段（lint・テスト・必須チェック）の案も出してください。
4. 既存の指示ファイル（AGENTS.md、.github/copilot-instructions.md、.github/instructions/、スキル）を読み、
   すでに書いてある内容と重ならないようにしてください。
5. 全文の書き直しはせず、足す行・消す行だけを差分で示してください。
```

人がやること：表を見て採用するものを決め、教訓カード（[01 章 4 節](01_recurrence-prevention.md#4-教訓カードなぜとどこに効かせたかを-1-枚に)）を書き、反映先を 1 行ずつ直す PR を出します。

---

## 2. 段階 ②：手元で自動（手順をスキルにする）

①の手順が 2〜3 回同じになったら、スキルにして AI に任せます。**人が呼んだときだけ動く手動専用**にしておくと、勝手に動きません。

**雛形④：手動専用スキル `weekly-lessons`**（Copilot は `.github/skills/weekly-lessons/SKILL.md`、Claude Code は `.claude/skills/weekly-lessons/SKILL.md`）

```markdown
---
name: weekly-lessons
description: 先週のレビュー指摘を集め、くり返している指摘を教訓カードと反映先の差分にまとめる。人が /weekly-lessons で呼んだときだけ使う。
disable-model-invocation: true
---

# 週 1 回の教訓まとめ

1. 先週（7 日前から）のレビュー指摘を、次のコマンドで review-comments.jsonl に集める。
   gh api "repos/{owner}/{repo}/pulls/comments?since=<7日前のUTC>&per_page=100" --paginate --jq '.[] | {pr: (.pull_request_url | split("/") | last), path, line, user: .user.login, body, url: .html_url}' > review-comments.jsonl
2. くり返している指摘を最大 3 つ選び、はしごの段と反映先の案を表にして、人に見せる。
3. 人が「採用」と言ったものだけ、feedback/lessons/ に教訓カードを作り、反映先に 1 行ずつ足す。
4. lessons/weekly-<日付> ブランチで PR を作る。マージはしない。

## 落とし穴
- 1 回だけの指摘は教訓にしない（様子見）。
- 既存の指示と同じ内容を足さない。重なるなら、既存の行を直す差分にする。
- 全文を書き直さない。足す行・消す行だけにする。
```

---

## 3. 段階 ③：GitHub で自動（人はマージだけ）

![GitHub の 3 本のワークフロー。毎週月曜 9:00 に weekly-lessons.yml がまとめ Issue を作り、Copilot・Claude が PR を下書きし、人がマージを決める。PR を出すと eval-gate.yml が回帰テストを必須チェックとして回し、落ちたら人が直す。不具合 Issue を閉じると bug-followup.yml が再発防止の宿題を書き込み、人が確かめる](assets/fl-08-github-wiring.svg)

3 つのワークフローで、ループの「集める・まとめる・確かめる・宿題を出す」を自動にします。図の左から右へ、**きっかけ → ワークフロー → 出てくるもの → 人がすること**の順に読みます。どの行も、最後は人で終わります。

- **weekly-lessons**（雛形⑤⑥）：ループの「集める・まとめる」。毎週のまとめ Issue が、そのまま AI への依頼書になります。
- **eval-gate**（雛形⑦）：ループの「確かめる」。教訓ごとのテストを必須チェックにして、効き目が消えないよう見張ります。
- **bug-followup**（雛形⑧）：不具合ループの「仕組みにする」。直して終わりにせず、テストを足す宿題を必ず残します。

### 雛形⑤：まとめスクリプト `review-digest.mjs`

置き場所：`.github/scripts/review-digest.mjs`（Node.js 18 以降、追加ライブラリ不要）

```js
// review-digest.mjs — 先週のレビュー指摘（1 行 1 件の JSONL）を、まとめ Issue の本文（Markdown）にする
// 使い方：node review-digest.mjs review-comments.jsonl > digest.md
import { readFileSync } from "node:fs";

const file = process.argv[2] ?? "review-comments.jsonl";
const skip = (process.env.SKIP_USERS ?? "github-actions[bot]").split(",");   // 集計から外すアカウント
const rows = readFileSync(file, "utf8").split("\n").filter((l) => l.trim())
  .map((l) => JSON.parse(l))
  .filter((c) => !skip.includes(c.user));

// 場所ごとの件数（src/cad のように、上から 2 階層でまとめる）
const area = (p) => (p ?? "").split("/").slice(0, 2).join("/") || "(場所なし)";
const count = new Map();
for (const c of rows) count.set(area(c.path), (count.get(area(c.path)) ?? 0) + 1);

const out = [`## 先週のレビュー指摘（${rows.length} 件）`, "", "| 場所 | 件数 |", "|---|---|"];
for (const [k, n] of [...count].sort((a, b) => b[1] - a[1])) out.push(`| \`${k}\` | ${n} |`);
out.push("", "## 指摘の一覧", "");
for (const c of rows) {
  const body = c.body.replace(/\s+/g, " ").slice(0, 140);
  out.push(`- PR #${c.pr} \`${c.path}\`：${body}（[原文](${c.url})）`);
}
out.push("", "## お願い（この Issue を担当する AI・人へ）", "",
  "1. 同じ趣旨の指摘をまとめ、**くり返している指摘**を多い順に最大 3 つ挙げてください（1 回だけのものは除く）。",
  "2. それぞれに、再発防止のはしごの段（2 AI に伝える／3 毎回試す／4 機械で止める）と、反映先のファイルの案を書いてください。",
  "3. 既存の指示ファイル（AGENTS.md・.github/copilot-instructions.md・.github/instructions/・スキル）と重ならないようにし、全文の書き直しはせず、足す行だけを PR にしてください。",
  "4. 教訓カードを feedback/lessons/ に 1 教訓 1 ファイルで作ってください。採用は人がレビューで決めます。");
console.log(out.join("\n"));
```

まとめ Issue の最後に「お願い」を入れてあるので、**この Issue をそのまま AI への依頼として使えます**。

### 雛形⑥：毎週のまとめ `weekly-lessons.yml`

置き場所：`.github/workflows/weekly-lessons.yml`（先に `lessons` ラベルを作っておく）

```yaml
# 毎週月曜、先週のレビュー指摘を集めて「まとめ Issue」を作る
name: weekly-lessons
on:
  schedule:
    - cron: "0 0 * * 1"        # 毎週月曜 0:00 UTC（日本時間 9:00）
  workflow_dispatch:            # 画面から手動でも動かせる
permissions:
  contents: read
  pull-requests: read
  issues: write
jobs:
  digest:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - name: 先週のレビュー指摘を集めてまとめる
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          SINCE=$(date -u -d '7 days ago' +%Y-%m-%dT%H:%M:%SZ)
          gh api "repos/${{ github.repository }}/pulls/comments?since=${SINCE}&per_page=100" --paginate \
            --jq '.[] | {pr: (.pull_request_url | split("/") | last), path, line, user: .user.login, body, url: .html_url}' \
            > review-comments.jsonl
          node .github/scripts/review-digest.mjs review-comments.jsonl > digest.md
      - name: まとめ Issue を作る
        env:
          GH_TOKEN: ${{ github.token }}
        run: gh issue create --title "先週のレビュー指摘まとめ（$(date -u +%Y-%m-%d)）" --label lessons --body-file digest.md
```

**AI に教訓の PR を下書きさせる 2 つの方法**（どちらも、採用は人がマージで決めます）

| 方法 | やり方 | 必要なもの |
|---|---|---|
| **GitHub Copilot** | できたまとめ Issue の担当者（Assignees）に **Copilot** を選ぶ。Copilot が作業して PR を開く。手元からなら `gh issue create --assignee "@copilot"` でも割り当てられる | Copilot の cloud agent が使えるプラン |
| **Claude Code** | 上のワークフローに `anthropics/claude-code-action@v1` の手順を足し、`prompt` に「digest.md の『お願い』に沿って PR を作る」と書く | `ANTHROPIC_API_KEY` のシークレット。リポジトリ管理者なら、Claude Code で `/install-github-app` を実行すると設定できる |

```yaml
      # （Claude Code を使う場合）上の jobs.digest.steps の最後に足す。
      # PR を作るので書き込みの権限が要る。permissions は公式 README（anthropics/claude-code-action）の例に合わせる
      - uses: anthropics/claude-code-action@v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          prompt: |
            digest.md を読み、末尾の「お願い」に沿って教訓カードと反映先の差分を作り、
            lessons/weekly-<今日の日付> ブランチで PR を開いてください。マージはしないでください。
```

### 雛形⑦：回帰テストを必須チェックにする `eval-gate.yml`

```yaml
# PR のたびに回帰テスト・評価ケースを回す。ルールセットで「必須のステータスチェック」にする
name: eval-gate
on:
  pull_request:
permissions:
  contents: read
jobs:
  regression:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - name: 回帰テスト（ほぼ 100% 合格を保つ）
        run: node --test evals/regression/*.test.mjs    # 1 件でも落ちたら PR は止まる
```

- `evals/regression/` には、**直した不具合や教訓ごとに 1 つずつ**テスト（`〜.test.mjs`）を置きます（Node.js 標準の `node:test` で書けます。`node --test` にはフォルダ名ではなく、ファイル名のパターンを渡します）。AI を呼ばずに確かめられるもの（ツールの入力チェック、単位の有無など）は、ふつうのテストにします。
- AI を呼んで確かめる評価（スキルの評価ケース）は、API キーをシークレットに入れ、件数を絞って回します。評価ファイルの形は [agent-skill/01 の 3 章](../agent-skill/01_skill-management-loop.md#3-測る評価ループ) を参照してください。

> [!WARNING]
> **必須チェックに `paths` の絞り込みを付けない**：`on.pull_request.paths` で対象外になった PR では、必須のチェックが「待機中」のまま残り、マージできなくなります。必須にするワークフローは、すべての PR で動かします。

### 雛形⑧：不具合を閉じたら宿題を出す `bug-followup.yml`

```yaml
# bug ラベルの Issue を「完了」で閉じたら、再発防止のチェックリストを書き込む
name: bug-followup
on:
  issues:
    types: [closed]
permissions:
  issues: write
jobs:
  remind:
    if: contains(github.event.issue.labels.*.name, 'bug') && github.event.issue.state_reason == 'completed'
    runs-on: ubuntu-latest
    steps:
      - name: 再発防止の宿題を書き込む
        env:
          GH_TOKEN: ${{ github.token }}
        run: |
          gh issue comment ${{ github.event.issue.number }} --repo ${{ github.repository }} --body "再発防止の確認（自動）
          - [ ] この不具合が起きたら落ちるテスト・評価ケースを足した（はしご 3 段）
          - [ ] くり返す種類なら、機械で止める・起こらない形にする案を考えた（4・5 段）
          - [ ] 教訓カード（feedback/lessons/）を書いた、または不要と判断した"
```

### 雛形⑨：PR テンプレート

置き場所：`.github/pull_request_template.md`

```markdown
## 変更内容

## 再発防止（不具合や指摘を直すときだけ）
- 関係する教訓：L-___（新規・既存）
- はしごの段：[ ] 2 AI に伝える　[ ] 3 毎回試す　[ ] 4 機械で止める　[ ] 5 起こらない形に
- 足したテスト・評価ケース：
```

### GitHub で自動にするときの注意

- **定期実行（`schedule`）**：デフォルトブランチにあるワークフローだけが動きます。時刻は UTC で、混んでいると遅れることがあります。
- **`GITHUB_TOKEN` で作った PR では、別のワークフローが起動しません**。Actions が作った PR に `eval-gate` を走らせたいときは、人がコミットを足すか、別のトークン（GitHub App など）を使います。
- **フォークからの PR**では、トークンは読み取り専用になり、シークレットも渡りません。
- **AI が作るのは下書きまで**。教訓の PR には `CODEOWNERS` で担当者を付け、人のレビューを必須にしておくと、勝手に書き換わりません。

---

## 4. 「意識せずに回る」とは、人の仕事がマージだけになること

![段階 3（GitHub で自動）の 1 週間の流れ。月曜 9:00 に Actions がまとめ Issue を作り、AI が教訓の PR を差分だけで下書きする。人は火曜に PR を見て、残す・直す・見送るを決める。ほかの日は何もしなくてよい。PR のたびに eval-gate が回帰テストを回す。次の月曜のまとめには、先週の効き目も出てくる](assets/fl-12-weekly-rhythm.svg)

段階 ③ まで来ると、人の動きは次の 2 つだけになります。

1. 月曜にまとめ Issue が届く → Copilot を使うなら、担当に Copilot を選ぶだけ（Claude Code の Action を足した設定なら、PR まで自動で届く）
2. 教訓の PR が届く → 見て、残す・直す・見送るを決める（図の火曜。判断はこの 1 回）

集める・数える・まとめる・案を作る・確かめるは、全部自動で回ります。**人は「何を残すか」だけを決める**。これが、このガイドの考える「意識せずに回るループ」です。

「意識せずに回る」ことは、「人が見なくてよい」という意味ではありません。週 1 回の判断を人がやめると、AI が下書きした教訓がそのまま積み重なり、指示がだんだん長く、ぶれていきます（[00 章 5 節](00_what-is-a-feedback-loop.md#5-自動にしてよいところ人が決めるところ)）。**人の判断を週 1 回の短い時間に集めて、それ以外を自動にする**、と考えるのが正確です。

---

◀ 前の章：[02. 4 つの代表的なループ](02_four-loops.md) ／ ▶ 次の章：[04. 大きくなったら：クラウドで常時回す](04_grow-to-cloud.md)
