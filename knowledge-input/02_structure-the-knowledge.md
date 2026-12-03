# 02. 構造にする — knowledge フォルダ・カード・選んで渡すコード

この章では、フェーズ 2 の形を具体的に作ります。**手元の Git リポジトリだけ**で動き、追加のサーバーもライブラリも要りません（Node.js だけ）。

---

## 1. フォルダの形：4 つの引き出しと、手順だけのスキル

```text
my-cad-ai-app/
├─ knowledge/                     ← AI に渡す知識（1 ルール 1 カード）
│  ├─ rules/                      ← 絶対ルール        例：R-002-min-wall.md
│  ├─ workplace/                  ← 職場のルール      例：W-004-tolerance.md
│  ├─ customers/
│  │  ├─ a-corp/                  ← A 社のルール      例：C-A-003-hole-pitch.md
│  │  └─ b-corp/                  ← B 社のルール
│  └─ knowhow/                    ← ノウハウ・知識    例：K-012-faces-after-chamfer.md
├─ .claude/skills/（.github/skills/）  ← 作業の手順だけ。数値やルールは書かない
├─ src/knowledge/
│  ├─ build-context.mjs           ← 選んで 1 束にする（3 節）
│  └─ checks.mjs                  ← must のルールを検査する（4 節）
├─ scripts/lint-knowledge.mjs     ← カードの書き方を確かめる（03 章）
└─ tests/knowledge.test.mjs       ← 選び方と検査のテスト（03 章）
```

- **1 ルール 1 カード（1 ファイル）**にします。同時に何人が書いても衝突しにくく、PR で「何を足したか」が一目で分かります。
- 顧客ごとにフォルダを分けると、`CODEOWNERS` で**その顧客の担当者だけが承認できる**ようにできます（[03 章](03_input-workflow.md)）。

---

## 2. カードの形：書く欄と、それを使う仕組み

![1枚のカードの欄（id・kind・strength・applies_to・check・source・owner）と、それを使う仕組み（選ぶ・検査・根拠・担当）](assets/ki-06-card-anatomy.svg)

`knowledge/customers/a-corp/C-A-003-hole-pitch.md`

```markdown
---
id: C-A-003
kind: customer          # absolute / workplace / customer / knowhow
customer: a-corp        # kind: customer のときだけ
title: 穴の中心どうしの間隔は 25 mm 以上
strength: must          # must（必ず）／ should（基本）／ tip（参考）
tasks: [hole]           # 効く作業。書かない・空なら全部の作業
check: min_hole_pitch   # 機械で確かめる検査の名前（must のとき）
limit: 25               # 検査に使う数値
source: L-012           # 根拠（教訓カード・記録・顧客の資料）
owner: sales-a          # 見直す担当
updated: 2026-11-30
---
A 社の部品では、穴の中心どうしの間隔を 25 mm 以上にする。

## なぜ
A 社の組み立て治具の都合。間隔が狭いと工具が入らない（2026-10 の打ち合わせ）。

## 例
- 良い：φ10 の穴を 30 mm 間隔で 3 つ
- 悪い：φ10 の穴を 20 mm 間隔で 3 つ
```

| 欄 | 何に使うか |
|---|---|
| `kind`・`customer`・`tasks` | **選ぶ鍵**。アプリが依頼の顧客と作業を見て、渡すカードを選ぶ |
| `strength`・`check`・`limit` | **守る強さ**。`must` で `check` があれば、コードが必ず検査する。数値はカードに 1 回だけ書く |
| `source` | **根拠**。どの失敗・教訓・資料から来たか（[フィードバックループ](../feedback-loop/README.md)の教訓カードの ID など） |
| `owner`・`updated` | **見直す人と日付**。古いカードの棚卸しに使う |
| 本文 | ルール（1 文）・なぜ・良い例と悪い例。**AI が読むのはここ**なので、短く具体的に |

ほかの 3 種類も同じ形です（雛形は[動的ガイド](interactive-guide.html)からコピーできます）。

| 種類 | 例 | ポイント |
|---|---|---|
| 絶対ルール `R-002` | 肉厚は 1.5 mm 以上（`strength: must`・`check: min_wall`・`limit: 1.5`） | `tasks` を書かず、いつも渡す。必ず `check` を付ける |
| 職場のルール `W-004` | 公差の既定は普通公差の中級（m）（`strength: should`） | 「顧客の指定があればそちらに従う」と本文にも書く |
| ノウハウ `K-012` | 面取りのあとは面の番号を取り直す（`strength: tip`・`tasks: [hole, chamfer]`） | 効く作業を `tasks` で絞る |

---

## 3. ぶつかったときの優先順

![優先順：絶対ルール＞顧客別ルール＞職場のルール＞ノウハウ。顧客は職場を上書きできるが、絶対は誰も上書きできない](assets/ki-05-priority.svg)

- **絶対 ＞ 顧客別 ＞ 職場 ＞ ノウハウ**の順に強い。
- **顧客別ルールは、職場のルール（既定値）を上書きしてよい**（例：職場は公差 m、A 社は f → f）。
- **絶対ルールは、顧客の指定でも上書きしない**。顧客が「肉厚 1.2 mm」と言っても AI は従わず、作業を止めて人に確認します。絶対ルールを変えるかどうかは、AI ではなく品質の担当者が決めます。
- この順番は、次の節のコードが**束の並び順と見出し**で AI に伝え、`must` のものは検査で確かめます。

---

## 4. 選んで渡すコード（注入）

`src/knowledge/build-context.mjs`（Node.js 18 以降、追加ライブラリ不要）

```js
// build-context.mjs — 依頼（顧客・作業）に合うカードだけを選び、強い順に 1 束のテキストにする
// 使い方：const { text, ids } = buildContext({ customer: "a-corp", task: "hole" });
import { readFileSync, readdirSync } from "node:fs";
import path from "node:path";

const ORDER = ["absolute", "customer", "workplace", "knowhow"];   // 強い順
const HEAD = {
  absolute: "## 絶対ルール（必ず守る。ほかのどれと食い違っても、こちらに従う）",
  customer: "## この顧客のルール（職場のルールと違うときは、こちらに従う）",
  workplace: "## 職場のルール（既定）",
  knowhow: "## ノウハウ（参考）",
};

// knowledge/ の下の .md を全部集める（README.md は除く）
function walk(dir) {
  return readdirSync(dir, { withFileTypes: true }).flatMap((e) =>
    e.isDirectory() ? walk(path.join(dir, e.name))
      : e.name.endsWith(".md") && e.name !== "README.md" ? [path.join(dir, e.name)] : []);
}

// カードを読む（雛形の形「key: value」「key: [a, b]」だけを読む小さな読み取り）
export function readCard(file) {
  const text = readFileSync(file, "utf8").replace(/\r\n/g, "\n");
  const m = text.match(/^---\n([\s\S]*?)\n---\n?([\s\S]*)$/);
  if (!m) throw new Error(`先頭の --- で囲んだ欄がありません: ${file}`);
  const card = { file, body: m[2].trim() };
  for (const line of m[1].split("\n")) {
    const kv = line.replace(/\s+#.*$/, "").match(/^([a-z_]+):\s*(.*)$/);
    if (!kv) continue;
    const v = kv[2].trim();
    card[kv[1]] = v.startsWith("[") ? v.slice(1, -1).split(",").map((s) => s.trim()).filter(Boolean) : v;
  }
  return card;
}

export function loadCards(dir = "knowledge") {
  return walk(dir).map(readCard).filter((c) => c.status !== "retired");
}

export function buildContext({ customer, task }, cards = loadCards()) {
  const picked = cards.filter((c) =>
    (c.kind !== "customer" || c.customer === customer) &&                      // ほかの顧客のカードは入れない
    (!Array.isArray(c.tasks) || c.tasks.length === 0 || c.tasks.includes(task)));  // 作業で絞る（tasks が無い・空なら全部）
  picked.sort((a, b) => ORDER.indexOf(a.kind) - ORDER.indexOf(b.kind) || a.id.localeCompare(b.id));
  const parts = [];
  for (const kind of ORDER) {
    const group = picked.filter((c) => c.kind === kind);
    if (group.length) parts.push(HEAD[kind], ...group.map((c) => `### [${c.id}] ${c.title}\n${c.body.replace(/^#/gm, "###")}`));   // 本文の見出しは 2 段下げる
  }
  return { text: parts.join("\n\n"), ids: picked.map((c) => c.id), cards: picked };
}
```

**A 社の穴あけ**（`{ customer: "a-corp", task: "hole" }`）で動かすと、次の 5 枚が、この順で 1 束になります。B 社のルールと、曲げのノウハウは入りません。

```text
## 絶対ルール（必ず守る。ほかのどれと食い違っても、こちらに従う）
### [R-002] 肉厚は 1.5 mm 以上にする
## この顧客のルール（職場のルールと違うときは、こちらに従う）
### [C-A-001] 公差は普通公差の精級（f）
### [C-A-003] 穴の中心どうしの間隔は 25 mm 以上
## 職場のルール（既定）
### [W-004] 公差の既定は普通公差の中級（m）
## ノウハウ（参考）
### [K-012] 面取りのあとは、面の番号を取り直す
（見出しだけを抜き出したもの。実際は各カードの本文も入る）
```

**AI への渡し方の例**（Claude Agent SDK で、Claude Code の既定の指示の末尾に 1 束を足す）

```js
import { query } from "@anthropic-ai/claude-agent-sdk";
import { buildContext } from "./knowledge/build-context.mjs";

const ctx = buildContext({ customer: "a-corp", task: "hole" });   // 顧客と作業は、アプリの画面で決まっている
for await (const message of query({
  prompt: "L 字ブラケットの中央に φ20 の貫通穴をあけて",
  options: { systemPrompt: { type: "preset", preset: "claude_code", append: ctx.text } },
})) {
  // …（結果を表示する）
}
// 実行記録（run.json）に ctx.ids を残す：何を渡したかが、あとで分かる
```

ほかの SDK や API でも、**指示（システムプロンプト）の欄に足す**か、**依頼の前に置く**かで、同じことができます。

---

## 5. 守る：must のルールをコードで検査する

AI への指示は、どれだけ強く書いても「お願い」です。`must` のルールは、**AI が出した作業計画を、CAD を動かす前にコードで確かめます**。

`src/knowledge/checks.mjs`

```js
// checks.mjs — strength: must で check: のあるカードを、AI が出した作業計画に対して必ず確かめる
// 数値（limit）はカードに書き、コードには「どう確かめるか」だけを書く
const CHECKS = {
  // 穴の中心どうしの間隔が limit mm 以上か
  min_hole_pitch(plan, limit) {
    const holes = plan.steps.filter((s) => s.tool === "cad.create_hole").map((s) => s.args);
    for (let i = 0; i < holes.length; i++) {
      for (let j = i + 1; j < holes.length; j++) {
        const d = Math.hypot(holes[i].x_mm - holes[j].x_mm, holes[i].y_mm - holes[j].y_mm);
        if (d < limit) return `穴 ${i + 1} と ${j + 1} の間隔が ${d.toFixed(1)} mm（${limit} mm 以上が必要）`;
      }
    }
    return null;
  },
  // 肉厚が limit mm 以上か
  min_wall(plan, limit) {
    return plan.wall_mm < limit ? `肉厚が ${plan.wall_mm} mm（${limit} mm 以上が必要）` : null;
  },
};

export function runChecks(plan, cards) {
  const problems = [];
  for (const c of cards.filter((c) => c.strength === "must" && c.check)) {
    const msg = CHECKS[c.check] ? CHECKS[c.check](plan, Number(c.limit)) : `検査 ${c.check} がまだ作られていません`;
    if (msg) problems.push({ id: c.id, title: c.title, problem: msg });
  }
  return problems;   // 1 件でもあれば、CAD を動かさずに AI へ差し戻す
}

export const CHECK_NAMES = Object.keys(CHECKS);
```

使い方の流れ：

1. AI に、CAD を動かす前に**作業計画**（どのツールを、どの値で呼ぶか）を JSON で出させる
2. `runChecks(plan, ctx.cards)` で確かめる
3. 違反があれば、**カードの ID と理由を付けて AI に差し戻す**（例：「C-A-003 に違反：穴 1 と 2 の間隔が 20.0 mm（25 mm 以上が必要）。直した計画を出して」）
4. 2 回直しても違反が残るなら、**止めて人に確認する**

> [!TIP]
> AI が CAD のツールを直接呼ぶ作り（計画を出さない作り）なら、同じ検査を**ツールの入口**（呼ばれる直前）に置きます。考え方は[フィードバックループ 01 章](../feedback-loop/01_recurrence-prevention.md)の「はしご 4 段目：機械で止める」と同じです。

---

## 6. スキルとの役割分担：スキルには数値を書かない

スキルは**手順**の置き場に戻します。顧客ごとに変わる数値やルールは書かず、「渡されたルールに従う」とだけ書きます。

```markdown
---
name: cad-bracket-generator
description: L 字ブラケットの部品を CAD で作る手順（形を作る・穴をあける・面取り・図面を出す）。
---

# L 字ブラケットを作る

1. 依頼から、板厚・幅・高さ・穴の数と径を読み取る
2. …（手順）

## 数値とルールについて
- 公差・穴の間隔・肉厚などの数値は、このスキルには書かない。アプリが渡す
  「絶対ルール」「この顧客のルール」「職場のルール」に従う。
- ルールどうしが食い違うときは、上に書かれたもの（強いもの）に従う。
  絶対ルールと顧客の指定が食い違うときは、作業を止めて人に確認する。
```

こうしておくと、A 社と B 社で同じスキルを使えます。顧客が増えても、スキルは増えません。

---

## 7. フェーズ 1 からの移し方

![混ざったスキルのフォルダから、カードを仕分けて、skills（手順だけ）と knowledge（4つの引き出し）に分ける](assets/ki-07-migration.svg)

| 手順 | すること |
|---|---|
| **① 棚卸し** | 今のスキルを全部読み、1 文ずつ「絶対・職場・顧客・ノウハウ・手順」に仕分けた表を作る（下のプロンプトで AI に下書きさせる） |
| **② 仕分け** | 人が表を見て決める。重なっている文は 1 つにまとめる。顧客名が入っている文は顧客別へ |
| **③ カード化** | 1 ルール 1 カードにして `knowledge/` へ。`must` のものは、機械で判定できる形（`check`・`limit`）にできないか考える |
| **④ 選んで渡す** | `build-context.mjs` をアプリに入れ、スキルから移した文を消す。テスト（03 章）で「A 社の仕事に A 社のルールが入る」ことを確かめる |

**棚卸しのプロンプト**（AI に下書きさせ、決めるのは人）

```text
.claude/skills/ の下のスキルをすべて読み、本文を 1 文ずつ次の 5 つに仕分けて、表にしてください。
- 絶対ルール（破ったら事故・損害）／職場のルール（既定値）／顧客別ルール（特定の顧客だけ）／ノウハウ（コツ・知識）／手順（段取り）
表の列：スキル名／文（原文のまま）／種類／顧客／効く作業／機械で判定できそうか／重なっている文
ファイルの書き換えはしないでください。人が表を見て決めます。
```

一度に全部を移す必要はありません。**混ざって困っている顧客別ルールと、効かずに困っている絶対ルールから**移すと、効果がすぐに分かります。

---

◀ 前の章：[01. 4 つの渡し方](01_four-ways-to-deliver.md) ／ ▶ 次の章：[03. 入れ方の流れ — 誰が、どこから入れ、どう確かめるか](03_input-workflow.md)
