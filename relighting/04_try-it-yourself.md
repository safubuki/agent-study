# 04. 自分で試すには — 画像 2 枚から始める

## 1. 5 段のはしご

![自分で試す 5 段のはしご：Lv1 灯り 1 つのオン・オフ（元の写真と灯りを消した写真の 2 枚）、Lv2 明るさのスライダー（暗く＝リニアで引く、明るく＝HDR で足す）、Lv3 灯りを増やして掃除（位置・明るさ合わせ、ノイズ除去）、Lv4 光の玉で照らす（深度マップと法線マップ）、Lv5 雨・霧・カメラ・動画（three.js、ffmpeg）](assets/rl-12-try-ladder.svg)

投稿のデモは、5 段目まで全部入りです。最初からそこを目指すと、うまくいかなかったときに、どこが悪いのか分からなくなります。**1 段ずつ、動くことを確かめてから上がる**のがおすすめです。

- **Lv1〜2** は、画像 2 枚と 40 行ほどの HTML で作れます（2 節）。まずここで「引き算で光が取り出せる」ことを自分の目で確かめましょう。
- **Lv3** で灯りを増やすと、AI のクセ（ずれ・暗くなる・点々）が目立ってきます。Python の前処理を足します（4 節）。
- **Lv4〜5** は、three.js などで本格的に作る段階です。ここから先は、コーディング AI に任せると早く進みます（5 節）。

---

## 2. Lv1〜2：画像 2 枚で、1 つの灯りのスライダーを作る

用意するのは、**元の写真**と、**その灯りだけ消した写真**の 2 枚です（同じ大きさにします）。次の HTML をファイルに保存してブラウザで開き、2 枚の画像を選ぶと、スライダーで灯りの明るさを変えられます。

```html
<!DOCTYPE html>
<meta charset="utf-8">
<p>元の写真：<input type="file" id="fa" accept="image/*">
   灯りを消した写真：<input type="file" id="fb" accept="image/*"></p>
<p>明るさ k：<input type="range" id="k" min="0" max="2" step="0.01" value="1"> <span id="kv">1.00</span></p>
<canvas id="c" style="max-width:100%"></canvas>
<script>
const toLin = (v) => { v /= 255; return v <= 0.04045 ? v / 12.92 : ((v + 0.055) / 1.055) ** 2.4; };
const toSrgb = (x) => { x = Math.min(1, Math.max(0, x)); return 255 * (x <= 0.0031308 ? 12.92 * x : 1.055 * x ** (1 / 2.4) - 0.055); };
const K = 0.97, toHDR = (d) => d / (1 - K * d), toDisp = (h) => h / (1 + K * h);
const c = document.getElementById("c"), g = c.getContext("2d");
let P = null, L = null, w = 0, h = 0;

async function read(file) {               // 画像を読み込んで、画素の配列にする
  const bmp = await createImageBitmap(file);
  w = c.width = bmp.width; h = c.height = bmp.height;
  g.drawImage(bmp, 0, 0);
  return g.getImageData(0, 0, w, h).data;
}
async function load() {
  const a = document.getElementById("fa").files[0], b = document.getElementById("fb").files[0];
  if (!a || !b) return;
  const A = await read(a), B = await read(b);
  P = new Float32Array(w * h * 3); L = new Float32Array(w * h * 3);
  for (let p = 0, i = 0; p < w * h; p++) for (let ch = 0; ch < 3; ch++, i++) {
    P[i] = toLin(A[p * 4 + ch]);                          // 元の写真（リニア）
    L[i] = Math.max(0, P[i] - toLin(B[p * 4 + ch]));       // 引き算 → ライトレイヤー
  }
  draw();
}
function draw() {
  if (!P) return;
  const k = +document.getElementById("k").value;
  document.getElementById("kv").textContent = k.toFixed(2);
  const img = g.createImageData(w, h);
  for (let p = 0, i = 0; p < w * h; p++) {
    for (let ch = 0; ch < 3; ch++, i++) {
      let D = Math.max(0, P[i] + Math.min(k - 1, 0) * L[i]);   // 暗くする：リニアのまま引く
      if (k > 1) D = toDisp(toHDR(D) + (k - 1) * L[i]);        // 明るくする：HDR で足して戻す
      img.data[p * 4 + ch] = toSrgb(D);
    }
    img.data[p * 4 + 3] = 255;
  }
  g.putImageData(img, 0, 0);
}
document.getElementById("fa").onchange = load;
document.getElementById("fb").onchange = load;
document.getElementById("k").oninput = draw;
</script>
```

試すときは、次の順に確かめます。

1. **k = 1 のとき**、元の写真とまったく同じに見えるか。
2. **k = 0 のとき**、灯りを消した写真とほぼ同じに見えるか。建物の輪郭が黒く縁取られたら位置のずれ、全体がわずかに暗くなったら明るさのずれです（6 節）。
3. **k = 2 のとき**、灯りのまわりが真っ白に張りつかず、なめらかに明るくなるか。

> [!NOTE]
> 画像はファイル選択で読み込んでいます。`<img src="all_on.png">` のようにパソコン上のファイルを直接読むと、ブラウザの安全のしくみで画素の値を読めないことがあるためです。

---

## 3. AI への頼み方

灯りを消した写真は、画像を編集できる AI に頼みます。**灯りごとに、元の写真を出した最初の返答から新しいチャットに分岐**して頼みます（[01 章 2 節](01_extract-light-layers.md#2-毎回最初の返答から分岐する)）。

```text
この画像の、右奥にある街灯（オレンジ色の灯り）だけを消してください。
街灯が消えたことで暗くなる路面・壁・映り込み・光のにじみも、自然に消してください。
それ以外（建物の形、路面の模様、雨、色合い、構図、画像の大きさ）は、何も変えないでください。
```

- **どの灯りか**を、位置と色で具体的に書きます（「右奥の」「オレンジ色の」）。
- **暗くなるべき所**も書きます。芯だけ消えて照り返しが残ると、ライトレイヤーが足りなくなります。
- 返ってきた画像の**大きさ（画素数）が元と同じか**を確かめます。違う大きさで返ってきたら、引き算の前にそろえる必要があります。
- 何度頼んでも消えない部分は、無理に AI に頼まず、**その部分だけスクリプトで暗くする**のも手です（投稿の LED 街灯の例）。

---

## 4. Lv3：Python で掃除してから引く

灯りが増えてきたら、[01 章 4 節](01_extract-light-layers.md#4-ai-のクセを掃除する-3-つの前処理)の 3 つの掃除を入れます。次は、1 つの灯りのライトレイヤーを作る最小の形です（`pip install scikit-image imageio` で必要なものが入ります）。

```python
import numpy as np, imageio.v3 as iio
from scipy.ndimage import shift as move
from skimage.registration import phase_cross_correlation
from skimage.measure import label

def to_linear(c):                      # sRGB(0〜1) → リニア
    return np.where(c <= 0.04045, c / 12.92, ((c + 0.055) / 1.055) ** 2.4)

P   = to_linear(iio.imread("all_on.png")[..., :3] / 255.0)
OFF = to_linear(iio.imread("off_1.png")[..., :3] / 255.0)

# ① 位置合わせ（1/50 画素まで探す）
(dy, dx), _, _ = phase_cross_correlation(P.mean(2), OFF.mean(2), upsample_factor=50)
OFF = move(OFF, (dy, dx, 0), order=1, mode="nearest")

# ② 明るさ合わせ（灯りが届かない範囲 far で、比の中央値）
far = np.zeros(P.shape[:2], bool); far[:, :400] = True   # 例：左側
gain = np.median(P[far] / np.maximum(OFF[far], 1e-4), axis=0)
OFF = OFF * gain

# 引き算 → ライトレイヤー（負の値は 0 に）
L = np.clip(P - OFF, 0, None)

# ③ 小さい点の塊を捨てる（塊ごとの光の量で判定）
lum = L.mean(2)
lab = label(lum > 0.004)
energy = np.bincount(lab.ravel(), weights=lum.ravel())
keep = energy >= energy[1:].max() * 0.02
keep[0] = True                          # しきい値より暗いすそ野は残す
L[~keep[lab]] = 0
np.save("light_1.npy", L.astype(np.float32))
```

- `far`（光が届かない範囲）は、写真を見て自分で決めます。灯りから遠い壁や空など、その灯りの光が当たっていない所を選びます。
- しきい値（0.004）と捨てる割合（2%）は目安です。ライトレイヤーを画像にして見ながら調整します。
- 灯りの数だけ、これを繰り返します。

---

## 5. コーディング AI（Claude Code など）に頼む文

Lv4 より先は、手順をまとめてコーディング AI に頼むと早く進みます。投稿者も「技術メモをそのまま AI エージェントに渡せば再現できるはず」と書いていました。手元で使うなら、たとえば次のように頼みます。

```text
all_on.png（全部点灯した写真）と、灯りを 1 つずつ消した off_1.png〜off_N.png があります。
次の手順で、ブラウザで灯りを消したり点けたりできるページを作ってください。
1. Python で前処理：sRGB をリニアに戻す → phase_cross_correlation（upsample_factor=50）で位置合わせ
   → 灯りの届かない範囲で画素ごとの比の中央値をとって明るさをそろえる → 引き算でライトレイヤーを作る
   → 小さい点の塊を消す。
2. 表示：D = max(P + Σ min(k−1, 0)·L, 0) をリニアで計算する。k が 1 を超える灯りは、
   可逆な Reinhard（K=0.97）で HDR に広げてから足して戻す。
3. 確認：全部 k=1 のとき元画像と完全に一致すること、全部 k=0 のとき Python で計算した
   「灯りなし」画像と ±1/255 以内で一致することをテストする。
```

深度マップと法線マップがあれば、「光の玉を置いて、拡散反射と GGX（粗さ 0.09）、深度マップを 18 歩たどるコンタクトシャドウで照らす」と続けて頼めます（[03 章](03_light-orb-rain-camera.md)）。**確認のテスト（3.）を必ず入れる**のがコツです。見た目だけでは、計算の小さな間違いに気づけません。

---

## 6. よくあるつまずき

| 見え方 | 原因 | 直し方 |
|---|---|---|
| 灯りを消すと、建物の輪郭が黒く縁取られる | 消した写真が 1 画素未満ずれている | 位置合わせ（Python ①） |
| 灯りを消すと、関係ない所まで少し暗くなる | AI の編集で全体が数 % 暗くなった | 明るさ合わせ（Python ②） |
| 灯りを消すと、点々の黒いしみが出る | 細部の描き直しのノイズ | 小さい塊を捨てる（Python ③） |
| 2 つの灯りが重なる所に、光が残る | sRGB の数字のまま引いている | リニアに直してから引く（[01 章 3 節](01_extract-light-layers.md#3-引き算はリニアの数字で行う)） |
| 2 つの灯りを消すと、重なった所が真っ黒 | 消すのまで HDR でやっている | 暗くするのはリニアで（[02 章 3 節](02_dim-and-brighten.md#3-落とし穴消すのまで-hdr-でやると黒くつぶれる)） |
| 明るくすると、灯りのまわりが真っ白に平らになる | 上限を超えた分が切り捨てられている | 明るくするのは HDR で（[02 章 2 節](02_dim-and-brighten.md#2-明るくするhdr-に広げてから足して戻す)） |
| 電球の芯のまわりだけ、色が変になる | 白飛びしていて、光を分けられない | 範囲が狭ければ気にしない。芯だけ手で塗る |
| AI が、どうしても灯りを消してくれない | AI が苦手な対象 | にじみだけ消えた画像を使い、芯はスクリプトで暗くする |

---

## 7. 自分の絵に使うときのヒント

- **向いている絵**：夜の街並み、部屋の中のランプ、窓明かりのある建物、計器やランプが光る乗り物の中など、**灯りがはっきりいくつかある 1 枚絵**です。灯りどうしが離れているほど、きれいに分けられます。
- **向いていない絵**：昼間の屋外のように、光が空全体から来ている絵。灯りを「1 つ消す」という分け方ができません。カメラを動かしたい作品にも向きません（[00 章 4 節](00_what-is-relighting.md#4-3dcg-とどう違うのか)）。
- **白飛びは少なめに**：元の写真の明るい所が真っ白に張りついていると、その範囲は光を分けられません。少し暗めの絵から始めると扱いやすくなります。
- **権利に気をつける**：他人が撮った写真や描いた絵を使うときは、使ってよいかを確かめましょう。画像 AI で作った絵も、各サービスの利用規約を確認してから公開します。

---

◀ 最初に戻る：[README（全体案内）](README.md)
