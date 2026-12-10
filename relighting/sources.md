# sources.md — 出典一覧（relighting）

`relighting/` のガイド（`README.md`、`00`〜`04` 章、`interactive-guide.html`、SVG 図 13 枚）で根拠にした資料の一覧です。

- **作成日**：2026-12-10
- **方針**：ガイドなので、本文では「何が分かったか」を一言で書き、細部はここにまとめます。
- **注意**：元のデモの手順と数値（解像度、K=0.97、粗さ 0.09、18 歩、8 層など）は、すべて下の投稿の記述によります。デモの作者が実際に書いたコードは公開されていないため、このガイドの式や動的ガイドの実装は、投稿の記述をもとにした再現です。下の技術資料のリンクは、作成時にはリンク先を開き直して確かめていません。使う前に、最新の版を確かめてください。

---

## 1. 元の投稿

| # | 資料 | 確認した内容 | 主な使用箇所 |
|---|---|---|---|
| **S1** | **X（旧 Twitter）の投稿「Nano Banana 3、凄すぎない」**（動画の透かしは KanaWorks_AI。本文は、このガイドの作成時に受け取った文面による） | ・AI で作った 1 枚の雨の路地の写真の灯りを、1 つずつ消す・点ける・光の玉で照らし直す。雨・霧・防犯カメラ風の映像も、three.js（WebGPU）でリアルタイムに描画。<br/>・環境：three.js r181（WebGPURenderer ＋ TSL）、Vite、TypeScript。前処理は Python（numpy・OpenCV・scikit-image）。企画から動画の書き出しまで Claude Code が担当。<br/>・素材：Gemini（Nano Banana 3）で 2720×1530 の写真を生成。最初の返答から毎回新しいチャットに分岐し、灯りを 1 つずつ消した画像（6 枚）と、法線マップ・メートル単位の深度マップを作る。<br/>・灯りの分解：リニア空間で差分をとる。位置合わせは `phase_cross_correlation(upsample_factor=50)`（`cv2.phaseCorrelate` は小さなずれを約 1.7 倍に見積もった）。編集のたびに 3〜5% 暗くなるのを、灯りが当たらない範囲の画素ごとの比の中央値で補正。点状のノイズは連結成分ごとのエネルギー比で除去。<br/>・表示の式：`D = max(P + Σmin(k−1, 0)·L, 0)`。明るくするときだけ可逆な Reinhard（K=0.97）で HDR に戻してから差分を足す。全部 k=1 で元画像と 0/255、全部消すとオフラインで作った「灯りなし」画像と ±1/255 以内。消灯の差分を HDR 側で足すと、重なる所で黒くつぶれる。<br/>・光の玉：深度から 3D 位置を復元（35mm 相当、カメラの高さ 0.86 m）。拡散反射＋GGX（粗さ 0.09）＋深度マップを 18 ステップたどるコンタクトシャドウ。路面に縦にのびる映り込み。<br/>・雨・霧：8 層の雨筋、1/50 秒相当で 11〜19 cm、ピント 6 m から外れるほど太く淡く。Henyey-Greenstein で逆光の雨だけ光る。波紋で UV をゆがませる。霧は距離に応じて濃く、灯りごとのグロー。<br/>・カメラ：写真モード（ショットノイズ＋読み出しノイズ、周辺減光、しきい値つきブルーム）、防犯カメラモード（640×360、樽型歪み、低彩度、走査線）。<br/>・点き方：白熱電球は暗くすると赤み、ナトリウム灯は約 3 秒で赤から橙、蛍光灯と看板は点灯時にチラつく。<br/>・動画：固定タイムステップで 30fps・1080p をキャプチャし ffmpeg で動画に。UI は本物、カーソルの動きだけ台本。<br/>・ハマった所：遠くの白い LED 街灯の発光部が消えず、にじみだけ消えた画像を使い、発光部をスクリプトで暗くした。 | 全章、HTML |

---

## 2. 使われていた道具

| # | 資料名・URL | 内容 | 主な使用箇所 |
|---|---|---|---|
| **T1** | **Gemini API「Image generation」**<br/>https://ai.google.dev/gemini-api/docs/image-generation | Gemini の画像生成・画像編集。Nano Banana は Gemini の画像モデルの通称。 | 00, 01 |
| **T2** | **three.js 公式ドキュメント**<br/>https://threejs.org/docs/ | WebGPURenderer と、シェーダーを JavaScript で書く TSL（Three.js Shading Language）。 | 00, 03 |
| **T3** | **scikit-image `skimage.registration.phase_cross_correlation`**<br/>https://scikit-image.org/docs/stable/api/skimage.registration.html | 位相相関で 2 枚の画像のずれを求める。`upsample_factor` で 1 画素より細かいずれを求められる。 | 01, 04 |
| **T4** | **OpenCV `cv2.phaseCorrelate`**<br/>https://docs.opencv.org/4.x/d7/df3/group__imgproc__motion.html | OpenCV の位相相関。投稿では小さなずれを大きく見積もったと報告されている。 | 01 |
| **T5** | **scikit-image `skimage.measure.label`**<br/>https://scikit-image.org/docs/stable/api/skimage.measure.html | つながった画素の塊（連結成分）に番号を付ける。点々のノイズの除去に使う。 | 01, 04 |
| **T6** | **FFmpeg**<br/>https://ffmpeg.org/ | 連番の画像から動画を作る。 | 03 |

## 3. 計算の考え方

| # | 資料 | 内容 | 主な使用箇所 |
|---|---|---|---|
| **M1** | **sRGB の規格（IEC 61966-2-1）**<br/>解説：https://en.wikipedia.org/wiki/SRGB | sRGB とリニアの変換式（しきい値 0.04045、指数 2.4）。128 はリニアで約 0.22。 | 01, 04, HTML |
| **M2** | **E. Reinhard ほか「Photographic Tone Reproduction for Digital Images」（SIGGRAPH 2002）** | 明るさ L を L ÷ (1 ＋ L) で 0〜1 に縮める、Reinhard のトーンマッピング。K=0.97 の形は、このガイドが投稿から読み取ったもの。 | 02, HTML |
| **M3** | **B. Walter ほか「Microfacet Models for Refraction through Rough Surfaces」（EGSR 2007）** | GGX の微小面分布（表面の凹凸の向きのばらつきから、テカリの形を決める）。 | 03, HTML |
| **M4** | **L. G. Henyey, J. L. Greenstein「Diffuse radiation in the Galaxy」（Astrophysical Journal, 1941）** | 光が散る向きの偏りを 1 つの数 g で表す位相関数。 | 03, HTML |
| **M5** | **ショットノイズ**<br/>https://en.wikipedia.org/wiki/Shot_noise | 光の粒の数のばらつき。ばらつきの大きさは、信号の平方根に比例する。 | 03 |

## 4. 灯りのふるまい

| # | 資料名・URL | 内容 | 主な使用箇所 |
|---|---|---|---|
| **L1** | **Wikipedia「Sodium-vapor lamp」**<br/>https://en.wikipedia.org/wiki/Sodium-vapor_lamp | ナトリウム灯は、点けた直後は赤っぽく暗く、温まるにつれて明るくなる。明るくなりきるまで数分かかる。 | 02, 図 rl-10 |
| **L2** | **Wikipedia「Incandescent light bulb」**<br/>https://en.wikipedia.org/wiki/Incandescent_light_bulb | 白熱電球は、電圧を下げるとフィラメントの温度が下がり、光の色が赤っぽくなる。 | 02, 図 rl-10 |
| **L3** | **Wikipedia「Fluorescent lamp」**<br/>https://en.wikipedia.org/wiki/Fluorescent_lamp | 点灯管（グロー球）を使う蛍光灯は、点灯するまでに数回ちらつく。 | 02, 図 rl-10 |

---

## 5. このガイドで作ったもの・決めたこと

- **路地の絵**：図と動的ガイドの路地は、このガイドのために作った作例です。箱を並べた簡単な 3D の配置を、ブラウザで光の計算をして描いています（SVG 図は同じ配置を多角形にしたもの）。元のデモの画像や実在の場所ではありません。
- **動的ガイドの「写真」**：灯りごとの光をブラウザで計算し、足し合わせたものを「元の写真」、1 つ引いたものを「AI が描いた、灯りを消した写真」の代わりにしています。8 ビットだと 6 回の引き算で丸め誤差が目に見えるため、12 ビット相当の細かさで持っています（STEP 3 の「AI のクセ」だけは 8 ビット）。
- **STEP 3 のずれ探し**：0.05 画素きざみ → 0.01 画素きざみの総当たりで、形の重なり具合（正規化相互相関）が最大の所を探しています。本番の `phase_cross_correlation` とは方法が違いますが、目的は同じです。
- **明るくするときの式**：`D = 縮める( 広げる(暗くした結果) ＋ Σ(k − 1)·L )` は、投稿の「HDR 側に戻してから差分を足す」から、このガイドが組み立てたものです。
- **ナトリウム灯の約 3 秒**：投稿のデモの演出に合わせています。実物は数分かかります（L1）。
- **チャットを分岐する理由**：投稿には理由が書かれていません。「どの画像も元の写真に 1 回だけ手を入れたものにそろえるため」は、このガイドの解釈です。
