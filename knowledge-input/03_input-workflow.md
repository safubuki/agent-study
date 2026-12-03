# 03. 入れ方の流れ — 誰が、どこから入れ、どう確かめるか

知識を入れるのは開発者だけではありません。現場の設計者も、営業も、[フィードバックループ](../feedback-loop/README.md)から来る教訓もあります。この章では、**誰がどこから入れても、同じ関所（自動チェックと担当の承認）を通る**流れを作ります。

---

## 1. 入り口は 3 つ、関所は 1 つ

![設計者はアプリから、営業はIssueのフォームから、開発者はPRから入れる。どれもPRになり、自動チェックと担当の承認を通ってknowledgeに入る](assets/ki-08-input-flow.svg)

| 誰が | 入り口 | その先 |
|---|---|---|
| **現場の設計者** | アプリの「＋ ルールを提案」ボタン（Issue のフォームを、分かっている欄を埋めて開く） | Issue → カードの PR |
| **営業・顧客担当** | Issue のフォーム（Git を知らなくても書ける） | Issue → カードの PR |
| **開発者** | カードを直接書いて PR | PR |
| **フィードバックループ** | 教訓カードの反映先として、カードを足す PR | PR |

- Issue をカードの PR にするのは、担当者でも、AI でもかまいません（Issue の担当に Copilot を割り当てる方法は [フィードバックループ 03 章](../feedback-loop/03_github-automation.md)）。
- **どの入り口でも、最後は PR**。だから、自動チェック・承認・履歴が 1 か所にそろいます。

---

## 2. Issue のフォーム（Git を知らない人の入り口）

置き場所：`.github/ISSUE_TEMPLATE/knowledge.yml`

```yaml
name: 知識の追加・変更
description: AI に守ってほしいルールや、覚えてほしいノウハウを提案する
title: "[知識] "
labels: ["knowledge"]
body:
  - type: dropdown
    id: kind
    attributes:
      label: 種類
      options:
        - 絶対ルール（破ったら事故・損害）
        - 職場のルール（既定値）
        - 顧客別ルール
        - ノウハウ・知識（コツ）
    validations:
      required: true
  - type: input
    id: customer
    attributes:
      label: 顧客（顧客別ルールのときだけ）
      placeholder: "例：a-corp"
  - type: input
    id: tasks
    attributes:
      label: 効く作業（空なら全部）
      placeholder: "例：hole, chamfer"
  - type: textarea
    id: rule
    attributes:
      label: ルール（1 文で）
      placeholder: "例：A 社の部品では、穴の中心どうしの間隔を 25 mm 以上にする。"
    validations:
      required: true
  - type: textarea
    id: why
    attributes:
      label: なぜ（根拠・出どころ）
      placeholder: "例：A 社の組み立て治具の都合（2026-10 の打ち合わせ）"
    validations:
      required: true
  - type: textarea
    id: example
    attributes:
      label: 良い例と悪い例（任意）
  - type: markdown
    attributes:
      value: パスワード・顧客の価格・社外秘の図番など、AI に渡してはいけない情報は書かないでください。
```

**アプリの「＋ ルールを提案」ボタン**は、このフォームを、分かっている欄を埋めた状態で開くだけです。Issue の作成画面は URL のクエリで事前入力でき、フォームの自由記述欄も `id` の名前で埋められます（[ナレッジシェア](../knowledge-share/README.md)の共有ボタンと同じ仕組み）。

```js
// アプリの「＋ ルールを提案」ボタン：フォームを、分かっている欄だけ埋めて開く
export function proposeKnowledgeUrl({ customer = "", task = "", rule = "" }) {
  const url = new URL("https://github.com/my-org/my-cad-ai-app/issues/new");
  url.searchParams.set("template", "knowledge.yml");
  url.searchParams.set("customer", customer);   // フォームの id と同じ名前
  url.searchParams.set("tasks", task);
  url.searchParams.set("rule", rule);
  return url.toString();   // 既定のブラウザで開く（Electron なら shell.openExternal）
}
```

---

## 3. 関所 ①：自動チェック（PR ごと）

`scripts/lint-knowledge.mjs` で、カードの書き方を機械で確かめます。**エラーがあれば PR は止まり**、注意は止めずに知らせます。

| 確かめること | エラー／注意 |
|---|---|
| 必須の欄（`id`・`kind`・`title`・`strength`・`owner`・`updated`）がある | エラー |
| `id` が重なっていない | エラー |
| `kind` と置き場所（フォルダ）が合っている。顧客別は `customer` とフォルダ名が合っている | エラー |
| `check` の名前が `checks.mjs` にあり、`limit` が数値 | エラー |
| パスワードや鍵のような文字列がない | エラー |
| `must` なのに `check` がない（AI へのお願いだけになっている） | 注意 |
| ノウハウなのに `must` になっている | 注意 |
| 本文が長すぎる（1 枚 1 ルールに分けられないか） | 注意 |

```js
// lint-knowledge.mjs — knowledge/ のカードを PR ごとに確かめる（node scripts/lint-knowledge.mjs）
// 「エラー」が 1 件でもあれば終了コード 1（PR の必須チェックで止める）。「注意」は止めない
import { loadCards } from "../src/knowledge/build-context.mjs";
import { CHECK_NAMES } from "../src/knowledge/checks.mjs";

const FOLDER = { absolute: "rules", workplace: "workplace", customer: "customers", knowhow: "knowhow" };
const STRENGTHS = ["must", "should", "tip"];
const SECRET = /(password|passwd|api[_-]?key|secret|token)\s*[:=]\s*\S+|-----BEGIN [A-Z ]*PRIVATE KEY-----/i;

const errors = [], warns = [], seen = new Map();
for (const c of loadCards()) {
  const where = c.file.replace(/\\/g, "/");
  for (const key of ["id", "kind", "title", "strength", "owner", "updated"]) {
    if (!c[key]) errors.push(`${where}: ${key} がありません`);
  }
  if (seen.has(c.id)) errors.push(`${where}: id ${c.id} が ${seen.get(c.id)} と重なっています`);
  seen.set(c.id, where);
  if (c.kind && !FOLDER[c.kind]) errors.push(`${where}: kind は ${Object.keys(FOLDER).join(" / ")} のどれか`);
  else if (c.kind && !where.includes(`knowledge/${FOLDER[c.kind]}/`)) errors.push(`${where}: kind: ${c.kind} のカードは knowledge/${FOLDER[c.kind]}/ に置く`);
  if (c.strength && !STRENGTHS.includes(c.strength)) errors.push(`${where}: strength は must / should / tip のどれか`);
  if (c.kind === "customer" && !where.includes(`/customers/${c.customer}/`)) errors.push(`${where}: customer: ${c.customer} とフォルダ名が合いません`);
  if (c.check && !CHECK_NAMES.includes(c.check)) errors.push(`${where}: 検査 ${c.check} が checks.mjs にありません`);
  if (c.check && (c.limit === undefined || Number.isNaN(Number(c.limit)))) errors.push(`${where}: check を使うときは limit（数値）を書く`);
  if (SECRET.test(c.body)) errors.push(`${where}: パスワードや鍵のような文字列があります`);
  if (c.strength === "must" && !c.check) warns.push(`${where}: must なのに check がありません（AI へのお願いだけになっています）`);
  if (c.kind === "knowhow" && c.strength === "must") warns.push(`${where}: ノウハウが must です。絶対ルールか顧客別ルールではありませんか`);
  if (c.body.length > 1200) warns.push(`${where}: 本文が長めです（${c.body.length} 文字）。1 枚 1 ルールに分けられませんか`);
}
for (const w of warns) console.log("注意: " + w);
for (const e of errors) console.log("エラー: " + e);
console.log(`カード ${seen.size} 枚、エラー ${errors.length} 件、注意 ${warns.length} 件`);
process.exit(errors.length ? 1 : 0);
```

**選び方と検査のテスト**（`tests/knowledge.test.mjs`）も一緒に回します。「A 社の仕事に A 社のルールが入り、B 社のルールは入らない」ことを、カードが増えても毎回確かめられます。

```js
// knowledge.test.mjs — 「選び方」と「検査」が思ったとおりに動くかを確かめる（node --test tests/*.test.mjs）
import test from "node:test";
import assert from "node:assert/strict";
import { buildContext } from "../src/knowledge/build-context.mjs";
import { runChecks } from "../src/knowledge/checks.mjs";

test("A 社の穴あけ：A 社のルールが入り、B 社のルールは入らない", () => {
  const { ids } = buildContext({ customer: "a-corp", task: "hole" });
  assert.ok(ids.includes("R-002"));                          // 絶対ルールはいつも
  assert.ok(ids.includes("C-A-003"));                        // A 社・穴あけのルール
  assert.ok(!ids.some((id) => id.startsWith("C-B-")));       // B 社のルールは入らない
  assert.ok(!ids.includes("K-020"));                         // 曲げのノウハウは入らない
});

test("A 社の穴の間隔 20 mm は検査で止まる", () => {
  const { cards } = buildContext({ customer: "a-corp", task: "hole" });
  const plan = { wall_mm: 2, steps: [
    { tool: "cad.create_hole", args: { x_mm: 0, y_mm: 0, diameter_mm: 10 } },
    { tool: "cad.create_hole", args: { x_mm: 20, y_mm: 0, diameter_mm: 10 } },
  ] };
  const problems = runChecks(plan, cards);
  assert.equal(problems.length, 1);
  assert.equal(problems[0].id, "C-A-003");
});
```

**PR ごとに回すワークフロー**（`.github/workflows/knowledge-check.yml`。ルールセットで必須のチェックにする）

```yaml
name: knowledge-check
on:
  pull_request:
permissions:
  contents: read
jobs:
  check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: actions/setup-node@v4
        with:
          node-version: 22
      - name: カードの書き方を確かめる
        run: node scripts/lint-knowledge.mjs
      - name: 選び方と検査のテスト
        run: node --test tests/*.test.mjs
```

> [!WARNING]
> `node --test` には、フォルダ名（`tests/`）ではなく**ファイル名のパターン**（`tests/*.test.mjs`）を渡します。Node.js 22 でフォルダ名を渡すと、テストが見つからずに失敗します。また、必須にするワークフローには `paths` の絞り込みを付けません（[フィードバックループ 03 章](../feedback-loop/03_github-automation.md)の注意と同じ）。

---

## 4. 関所 ②：担当の承認（CODEOWNERS）

置き場所：`.github/CODEOWNERS`（下に書いた行ほど優先）

```text
/knowledge/                     @my-org/design-leads
/knowledge/rules/               @my-org/quality
/knowledge/customers/a-corp/    @my-org/sales-a
/knowledge/customers/b-corp/    @my-org/sales-b
/src/knowledge/checks.mjs       @my-org/quality
```

ブランチの保護（ルールセット）で「コードオーナーのレビューを必須」にすると、**A 社のルールは A 社の担当、絶対ルールと検査のコードは品質の担当**が承認しないとマージできなくなります。設定例は [agent-skill/02 の 2 章](../agent-skill/02_layered-rules.md#2-次に範囲で分ける3-つの層)を参照してください。

---

## 5. 書き方のコツ（AI が読み違えないカード）

| ✕ 避けたい書き方 | ◯ よい書き方 | 理由 |
|---|---|---|
| 穴はなるべく離す | 穴の中心どうしの間隔を 25 mm 以上にする | 「なるべく」「適切に」は AI も人も解釈が割れる |
| A 社は公差を厳しめに | 公差の指定がない寸法を、普通公差の精級（f）にする | 数値・等級・単位まで書く |
| 1 枚に 5 つのルール | 1 枚 1 ルール | 選ぶ・検査する・外すが、1 枚単位でできる |
| ルールだけ | ルール ＋ なぜ ＋ 良い例・悪い例 | 「なぜ」があると、想定外の場面でも AI が筋の通った判断をしやすい |
| 顧客名を本文に書く | `customer:` 欄に書き、`customers/<顧客>/` に置く | 本文に書くと、選ぶ鍵として使えない |

---

## 6. 減らすのも大事：月 1 回の棚卸し

カードは増え続けます。月に 1 回、次のものを見直し、不要なら `status: retired` にします（ファイルは消さずに残すと、なぜ外したかを追えます）。

- `updated` が半年以上前のカード → `owner` に確認
- 顧客との取引が終わった顧客のフォルダ
- 同じ内容のカード → 1 枚にまとめる
- 検査（`check`）で毎回止められているのに、AI が何度も破るカード → 指示の書き方を見直すか、[ツールの作りで起こらない形にする](../feedback-loop/01_recurrence-prevention.md)

---

◀ 前の章：[02. 構造にする](02_structure-the-knowledge.md) ／ ▶ 次の章：[04. 大きくなったら：手元の索引・DB・クラウドへ](04_grow-to-db.md)
