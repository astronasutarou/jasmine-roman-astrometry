---
title: Roman GBTDS Commissioning Catalog
description: Roman GBTDS 領域の試験観測で得られた 8 帯域の点源カタログと WFI 画像の取得方法, 測光・位置測定の精度と制限
tags: [Roman, GBTDS, WFI, commissioning, catalog, photometry, astrometry, MAST]
---

# Roman GBTDS Commissioning Catalog

Roman 宇宙望遠鏡は [Galactic Bulge Time-Domain Survey (GBTDS)](../survey/gbtds.md) の開始に先立ち, 銀河バルジの星が密集した領域で精密追尾の試験を行った. Terry et al. (2026) はこのときの画像を用いて, **57,476,924 天体**の位置と最大 8 帯域の AB 等級を収録した暫定版の点源カタログ (v0.1) を作成した.

| 項目 | 参照先 |
|---|---|
| 論文 | [Terry et al. (2026), The Roman GBTDS Commissioning Catalog][paper] ([全文][html]) |
| カタログ v0.1 | [Zenodo][zenodo] / [Roman Research Nexus での利用方法][rges] |
| 試験観測の記録 | [STScI, Roman Commissioning Datasets][datasets] (Program ID `1054`) |
| 観測画像 | [MAST, Roman WFI Search][mast] / [銀河中心付近の 8 帯域の画像](#skycell) |
| 利用例 | [カタログからの天体の抽出](#catalog-example) / [同じ天体の画像上の位置](#image-example) |


## GBTDS 本観測と試験観測

GBTDS の高ケイデンス観測では, 約 1.7 平方度を占める 6 視野を F146 で約 12 分ごとに巡回する. 1 シーズン約 70.5 日の観測を 6 シーズン行い, 重力マイクロレンズなどに伴う明るさの変化を追跡する.

今回のカタログでは, 2026 年 9–10 月の試験観測 (Commissioning Activity Request 910, 以下 CAR 910) から, 原則として**各指向・各フィルターにつき 1 露光**を選んでいる. Cycle 2 の観測提案や GBTDS 第 1 シーズンの準備にあたり, 対象天体の明るさや周囲の星の混み具合を調べることができる. 時系列の測光値や固有運動は収録されていない.

![銀河バルジの広域モザイクと GBTDS の秋季の視野配置 (白枠). 銀河北が上で, 下の連続した 5 視野が Field 1–5, 上の 1 視野が銀河中心方向の Field 6 である. Terry et al. (2026), Fig. 6.](./figs/gbtdscc-mosaic.webp)

### 観測領域とフィルター

[Wide Field Instrument (WFI)](../inst/wfi.md) は 18 台の検出器 (WFI01–18) で 1 指向あたり約 0.28 平方度を撮像する. 各検出器の有効画素数は 4,088 × 4,088, 画素スケールは約 0.11 秒角である. CAR 910.2 では GBTDS の秋季と同じ視野中心と位置角 (270.6°) を採用した ([原論文 Fig. 1][fig1]).

| CAR | 観測日 (2026 年, UTC) | 撮像フィルター | カタログへの採用 |
|---|---|---|---|
| 910.1 | 9 月 15–16 日 | F087, F146, F213 | 姿勢の整定不足や指向ずれのため除外 |
| 910.2 | 9 月 29–30 日 | F087, F146, F213 | 6 視野の主要 3 帯域 |
| 910.3 | 10 月 7–8 日 | F062, F184, F213 | 広域観測のうち F062, F184 |
| 910.4 | 10 月 12 日 | F106, F129, F158 | 広域観測の 3 帯域すべて |
| 910.5 | 10 月 19–20 日 | F062, F184, F213 | F062, F184 のタイル間の隙間を補完 |

原論文 §2 によれば, 主要 3 帯域の露光時間は約 67 秒, 追加の 5 帯域は約 60 秒である. CAR 910.2 では主要 3 帯域のそれぞれについて 6 視野 × 18 検出器の 108 枚を解析した. F213 は広域観測でも取得されているが, カタログでは CAR 910.2 の画像を用いている.

追加の 5 帯域は約 10 平方度の広域モザイクのうち GBTDS と重なる指向を抽出したもので, 全体として公称領域の 95% 以上を覆う. 帯域ごとに指向が異なり, 特に Field 6 の南側 (銀緯 −0.5° 付近) に欠けがある. また, 主要 3 帯域と追加の 5 帯域では観測時期が異なるため, 変光星の色には光度変化の影響が含まれる.


## 点源の検出と位置測定

### PSF 測光

著者らは `romancal` v1.2.0 で較正された Level 2 (L2) 画像に対して, [rst1pass][rst] (roman1pass) を用いて点源を検出した. 近傍の星を反復的に差し引く処理は行わず, 個々の画像を 1 回走査する.

1. 半径 4 画素以内で最も明るい画素を探し, 中心の 3 × 3 画素で局所的な背景を引いた計数率の合計が 10 DN/s を超えるものを候補とする.
2. 中心の 3 × 3 画素に点像分布関数 (PSF) を当てはめ, 位置, 計数率 $f$ (DN/s), フィット残差の絶対値を星のフラックスで規格化した適合度 $q$ を求める. 中心が飽和した天体では未飽和の画素を使う.
3. 検出器ごとに位置の幾何歪みを補正し, 機器等級 $m_{\rm inst}=-2.5\log_{10} f$ には画素の立体角の違いを補正する. `xym2mat` で Gaia DR3 と照合し, 検出器ごとに位置合わせを検証する.

### 焦点面内の PSF の変化

大マゼラン雲の基準天域 (CAR 138) で観測した孤立星から, フィルターと検出器ごとに経験的な [PSF ライブラリ][psfs] を作成している. 各検出器上の 5 × 5 点に 1/4 画素刻みで標本化した PSF を用意し, 星の位置に応じて補間する.

![各検出器の中心での PSF (左) と, 18 台の平均から各検出器の PSF を引いた残差 (右). 上から F087, F146, F213. 各枠には中心から ±4 画素の範囲を拡大して示す. Terry et al. (2026), Fig. 3.](./figs/gbtdscc-psf.webp)

星が画素の中心にあるとき, 中心画素に入る光量の割合は平均で F087 が 38%, F146 が 26%, F213 が 17% である. 短波長側では重心をずらす非対称な残差, 長波長側では回折像の中心核や第 1 Airy 環の大きさの違いに由来する環状の残差が目立つ. 焦点面全体で共通の PSF を使うと, 位置と測光値の両方に系統誤差が生じる ([追加 5 帯域の PSF][fig5]).

### 帯域間の照合と代表位置

未飽和の検出については $q<0$ または $q>0.5$ のものを除き, 飽和した検出は $q$ によらず残す. 同一帯域の重複領域で同じ星を検出した場合は位置やフラックスを平均する. この処理で得た 8 個の帯域別カタログには合計 **197,791,179 件**の測定がある.

帯域間では天球座標を用いて 0.06 秒角以内で 1 対 1 の照合を順次行う. 統合カタログの代表位置には, 以下の順で最初に測定値のある帯域の位置を採用する.

**F146 → F213 → F087 → F158 → F129 → F184 → F106 → F062**

| 位置の比較 | 結果 |
|---|---|
| 各帯域の位置と同一天体の検出帯域全体の平均位置との離角 | 中央値 8–10 mas, 95 パーセンタイル 31–34 mas |
| Science Operations Center (SOC) の標準カタログ (L4) との比較 | 差 2–18 mas, ばらつき約 10 mas |
| 著者らによる位置精度の見積もり | 約 15 mas (WFI の約 0.14 画素) |

ここで mas はミリ秒角を表す. 代表位置は 1 帯域の測定値なので, 配布表の代表位置からの離角と, 論文で評価した平均位置からの離角は異なる. v0.1 には Gaia の天体パラメータは含まれない.


## 測光較正と精度

### AB 等級と開口補正

測光のゼロ点は各 L2 画像の `meta.photometry` に記録された変換係数 $C$ (`conversion_megajanskys`, 1 DN/s あたりの MJy/sr) と画素の立体角 $\Omega_{\rm pix}$ (`pixel_area`, sr) から計算する. AB 等級の基準フラックス密度は 3,631 Jy である.

$$
{\rm ZP}_{\rm AB}=-2.5\log_{10}\left(\frac{10^6 C\,\Omega_{\rm pix}}{3631}\right)
$$

PSF の規格化半径は F146 が 12 画素, 他の 7 帯域が 5.5 画素である. この半径の外側にも星の光が広がるため, [CRDS](../inst/crds.md) の開口補正ファイルにある包囲エネルギー率 (encircled energy, EE) を用いる. [原論文 Table 4][table4] に各帯域のゼロ点と EE がまとめられている.

!!! note "開口補正の符号"
    半径内のフラックスを $f_r$, 全フラックスを $f_{\rm tot}$ とすると, $\mathrm{EE}=f_r/f_{\rm tot}$ である. $f_r$ から計算した等級を全光量の等級に変換する際の加算項は $+2.5\log_{10}(\mathrm{EE})$ となる. 原論文 v1 の式 (1) ではこの項の符号が逆になっている. 配布表の `_mag` は較正済みの AB 等級であり, この補正を重ねて適用する必要はない.

### 標準カタログとの比較

著者らは各帯域で WFI01 の 1 露光を選び, 孤立した未飽和星について SOC の Level 4 (L4) と測光値を比較した. この比較では L4 の `psf_flux` を半径 12 画素の EE で割っている. 補正後の等級差 (L4 − rst1pass) の中央値は −0.025 から +0.017 等, ばらつきは F146 で 0.044 等, 他の 7 帯域で 0.010–0.026 等である.

![横軸は rst1pass, 縦軸は開口補正後の L4 の AB 等級. 灰色は共通天体, 青色は比較条件を満たす天体を示す. Terry et al. (2026), Fig. 7.](./figs/gbtdscc-calibration.webp)

- **絶対測光** 両カタログは同じ L2 の較正に依存する. 著者らは絶対測光の不確かさの下限を約 0.04 等と見積もっている. 個々の星の測光誤差は収録されていない.
- **F146 の色依存性** 帯域幅が広く, 星の色によって実効的な PSF が変化する. v0.1 のフィットではこの色依存性を考慮していない.
- **検出器上の氷** ベーキング後に成長する氷の膜は, 波長と膜厚に応じて感度を変化させる. CAR 910.2 に対するモデルの補正量は F087, F146, F213 の順に +4.5, −1.5, −7.9 mmag (1 mmag = 0.001 等) と見積もられた. 観測時期による感度変化については [STScI の較正上の注意点][issues] も参照されたい.


## 天体面密度と光度関数

Field 1–5 では F146 の 1 露光で検出器あたり約 28 万天体, 1 平方秒角あたり約 1.4 天体を検出した. 5 視野間の検出数の違いは F146 で 4% 以内, F213 で 2% 以内である. 一方, F087 では星間減光のむらが顕著であり, Field 6 の検出数は F146 の約 1/24 にとどまる ([追加 5 帯域の面密度][fig4]).

![左から F087, F146, F213 の品質選別前の検出数密度 (天体数 / 平方秒角). 横軸は銀経, 縦軸は銀緯. Terry et al. (2026), Fig. 2.](./figs/gbtdscc-density.webp)

光度関数は 0.1 等ごとに検出天体数を数え, 等級幅と各帯域の観測面積で規格化したものである. 近赤外域ではバルジの red clump 星による構造が Field 1–5 で約 15 等, 減光の大きい Field 6 で約 17 等に見える.

![Field 1–5 (左) と Field 6 (右) の光度関数. 横軸は AB 等級, 縦軸は 1 平方分角・1 等級あたりの天体数. Terry et al. (2026), Fig. 8.](./figs/gbtdscc-lf.svg)

下表は [原論文 Table 3][table3] と [Table 5][table5] に基づく. 天体数は各帯域で選別と重複処理を行った後の値である. 飽和等級は半数の星が飽和する等級, ピークと半値はそれぞれ光度関数が最大になる等級と, そこから暗い側で最大値の半分になる等級を表す (すべて AB 等級).

| 帯域 | 天体数 | 飽和等級 | Field 1–5 ピーク / 半値 | Field 6 ピーク / 半値 |
|---|---:|---:|---:|---:|
| F062 | 9,754,640 | 14.8 | 22.5 / 22.9 | 22.1 / 22.9 |
| F087 | 17,633,877 | 14.5 | 21.6 / 22.4 | 22.1 / 22.5 |
| F106 | 27,207,710 | 14.3 | 20.8 / 22.2 | 22.2 / 22.5 |
| F129 | 30,960,458 | 14.3 | 20.3 / 21.7 | 22.0 / 22.4 |
| F146 | 28,889,444 | 15.8 | 20.2 / 21.6 | 22.2 / 23.3 |
| F158 | 31,309,135 | 14.0 | 19.9 / 21.3 | 21.7 / 22.2 |
| F184 | 28,541,713 | 13.3 | 19.8 / 21.0 | 20.9 / 21.5 |
| F213 | 23,494,202 | 13.5 | 19.9 / 21.0 | 20.6 / 21.3 |

F146 では Field 6 の方が 2 等暗いところで光度関数がピークを迎える. 著者らは, 減光により検出可能な星の面密度が下がり, 星像の重なりが減るためと解釈している. 人工星を用いた検出率の評価は行われておらず, **光度関数の半値は 50% 検出限界を意味しない**. GBTDS 本観測で多数の露光を積算した場合には, さらに暗い天体の検出が見込まれる. 著者らは第 1 シーズンに Microlensing Science Operations System (MSOS) が作成するカタログによって, この暫定版が置き換えられると見込んでいる.


## カタログの取得方法

### Zenodo

[Zenodo の v0.1 公開ページ][zenodo] (2026 年 12 月 14 日公開) の Files から必要なファイルを選ぶ. 全 18 ファイルで約 12.8 GB となる. 多色測光には統合表, ある帯域での個々の位置やフラックス密度には帯域別の表を用いる.

| ファイル | 内容 |
|---|---|
| [ReadMe.txt][readme] | 列名, 単位, 欠測値, 照合方法 |
| [MATCHED_CAT.parquet][matched] (5.9 GB) | 1 天体 1 行の統合カタログ |
| [CAT.F146.parquet][single] (1.1 GB) など 8 個 | 帯域別カタログ. 位置, 検出露光数 `n`, `ABmag`, `Fnu` (nJy), `q`, `sat` など |
| [CAT.F146.footprints.npz][footprint] など 8 個 | 各露光の被覆範囲を表す多角形の頂点の赤経・赤緯 (度), 視野, 検出器番号など |

### Roman Research Nexus

[Roman Research Nexus](../rrn/overview.md) を利用する場合は, [Nexus][nexus] にログインし, JupyterLab のターミナルで以下を実行すると, v0.1 のファイル一覧を確認して統合表を作業ディレクトリにコピーできる.

```bash
base='s3://arn:aws:s3:us-east-1:339954342234:accesspoint/rges-pit-gbtds-commissioning-catalog'
aws s3 ls "$base/v0.1/"
aws s3 cp "$base/v0.1/MATCHED_CAT.parquet" .
```

S3 上の Parquet ファイルから必要な列だけを直接読み込む場合は, [RGES-PIT の利用例][rges] を参照されたい.

### 統合カタログの列と欠測値

以下は [ReadMe.txt][readme] に基づく. フィルターごとに用意されている列については F146 を例に示す.

| 列 | 内容 |
|---|---|
| `id`, `ra`, `dec` | 天体識別子と代表位置 (ICRS, 度) |
| `nfilt`, `pos_filt`, `pos_row` | 測定値のある帯域数, 代表位置を与えたフィルターとその帯域別カタログの行番号 |
| `field`, `WFI_det`, `x`, `y` | 代表位置に対応する視野, 検出器, 歪み補正前の画素位置 (1 始まり). `field` には `3up` や `6.2` などの文字列もある |
| `F146_mag`, `F146_instmag` | AB 等級と機器等級. 測定値がないときは `NaN` |
| `F146_q`, `F146_sat` | PSF の適合度 (0 が最良) と飽和フラグ (1 露光以上で飽和すると 1) |
| `F146_cov` | 検出器端から 5 画素内側を境界として, この位置を覆った入力露光の数 |
| `F146_sep` | F146 の位置と統合表の代表位置との離角 (mas) |
| `F146_row` | `CAT.F146.parquet` の `row` に対応する 0 始まりの行番号. 測定値がないときは −1 |

例えば `F087_mag` が欠測のとき, `F087_cov` が 0 なら観測範囲外または検出器間の隙間にある. 1 以上なら画像はあるが, 未検出あるいは品質選別で測定値が残らなかったことを示す. 片方の帯域で検出されなかった天体を調べる際には両者を区別する.

!!! warning "飽和星の取り扱い"
    飽和星の一部には, PSF フィットに失敗して AB 25–27 等と記録されたものがある. 著者らは光度関数の集計から除いているが, 配布表には残っている. F146 の場合は `F146_sat == 1` かつ `F146_instmag > -1` の測定を除外する (原論文 §4.3). この判定に使うのは機器等級である.

### カタログからの天体の抽出 { #catalog-example }

[原論文 Table 6][table6] に掲載された `RGES174548.233-290644.04` は, Field 6 で 8 帯域すべてに測定値のある F146 = 19.29 等の天体である. 以下では `pyarrow` を用いて, その位置の周囲を赤経・赤緯それぞれ ±0.0001 度の範囲で検索する. 読み込む列と一度に処理する行数を指定し, 統合表全体をメモリに展開せずに検索する.

```python
import pyarrow.parquet as pq

catalog = pq.ParquetFile('MATCHED_CAT.parquet')
columns = [
    'id', 'ra', 'dec', 'nfilt', 'pos_filt', 'F146_row',
    'F146_mag', 'F146_sat', 'F146_q', 'F087_mag', 'F087_cov',
]
for batch in catalog.iter_batches(batch_size=100_000, columns=columns):
    ra = batch.column('ra').to_numpy()
    dec = batch.column('dec').to_numpy()
    near = (abs(ra - 266.450970) < 0.0001) & (abs(dec + 29.112234) < 0.0001)
    for star in batch.filter(near).to_pylist():
        print(star)
```

近接した別の星が入る可能性があるため `id` を確認する. F146 の個別の測定値が必要な場合は, `F146_row` が 0 以上の天体について, 帯域別カタログの `row` がその値と一致する行を参照する.


## 観測画像の取得方法

### MAST での検索

STScI の Mikulski Archive for Space Telescopes (MAST) では, [WFI のデータレベル][levels] に応じて検索区分が異なる. 原論文の PSF 測光に用いたのは L2 である. MAST の L4 は SOC の標準処理によるカタログであり, 著者らの 8 帯域の統合表は上記の Zenodo または Nexus から取得する.

| レベル | Dataset Category | ファイル名 | 内容 |
|---|---|---|---|
| L1 | Detector | `*_uncal.asdf` | 検出器の未較正の時系列読出し |
| L2 | Detector | `*_cal.asdf` | 検出器ごとの較正済み単一露光画像 (DN/s) |
| L3 | Skycell | `*_coadd.asdf` | 天球上の区画 (skycell) に再投影した積算画像 (MJy/sr) |
| L4 | Detector / Skycell | `*_cat.parquet` など | 単一露光または積算画像から作成した天体カタログなど |

1. [Roman WFI Search][mast] で **Program ID** に `1054` を入力する. 番号を指定せずに検索する場合は, 既定では除外されている `Commissioning` を **Program Category** に含める ([Roman Data Access FAQ][faq]).
2. **Dataset Category** と **Optical Element** (フィルター) を選び, 観測日や天球座標で絞り込む. 原論文 §2.4 で追加 5 帯域の検索に用いた中心は Field 3 の `17:51:56.48 -29:21:27.72` と Field 6 の `17:46:15.53 -29:07:56.54` である.
3. 時系列撮像は [Dataset J][timeseries] ([visits_J.csv][vj]), 広域撮像は [Dataset B][mosaics] ([visits_B.csv][vb]) で `car_execution`, `filters`, `start_utc` を確認する. 同じ指向で連続して行った一組の観測を visit と呼ぶ. 19 桁の `visit_id` は先頭の 0 を保持して扱う.
4. 検索結果で該当するデータセットを選び, **Download Data Products** から上表の末尾に一致するファイルを取得する. 速報版 (prompt) は再処理で更新されるため, 取得日, `romancal` のバージョン, CRDS context を記録しておく.

### 単一露光の取得例

2026 年 9 月 29 日 20:37:25 UTC に始まった CAR 910.2 の visit `0105402002001002006` を例にとる. 最初の露光 (`0001`) の検出器 WFI10 のデータは以下から取得できる.

- L1 [r0105402002001002006_0001_wfi10_f146_uncal.asdf][l1] (205 MB)
- L2 [r0105402002001002006_0001_wfi10_f146_cal.asdf][l2] (216 MB)

この L2 の露光時間は 66.41188 秒, 較正には `romancal` v1.2.0 と `roman_0104.pmap` が使われている. 同じ観測で得た画像を用いた位置確認の例であり, 著者らがカタログ作成に選んだ露光番号は原論文に明記されていない.

### 銀河中心付近の 8 帯域の積算画像 { #skycell }

以下は上記の天体を含む skycell `267m27x51y28` (中心の赤経 266.454568°, 赤緯 −29.099307°) の例である. 各帯域について 1 visit 分の L3 を示す. 表のファイルサイズから ASDF ファイルを取得できる. 1 区画は 5,000 × 5,000 画素で, 出力画像の画素間隔は 0.055 秒角である.

| 帯域 | 表示 | L3 画像 | 入力表 | CAR | visit_id |
|---|---|---|---|---|---|
| F062 | [PNG][png062] | [491 MB][l3062] | [ASN][asn062] | 910.3 | 0105403003001001019 |
| F087 | [PNG][png087] | [464 MB][l3087] | [ASN][asn087] | 910.2 | 0105402002001005006 |
| F106 | [PNG][png106] | [503 MB][l3106] | [ASN][asn106] | 910.4 | 0105404005001001019 |
| F129 | [PNG][png129] | [503 MB][l3129] | [ASN][asn129] | 910.4 | 0105404006001001019 |
| F146 | [PNG][png146] | [464 MB][l3146] | [ASN][asn146] | 910.2 | 0105402002001002006 |
| F158 | [PNG][png158] | [503 MB][l3158] | [ASN][asn158] | 910.4 | 0105404007001001019 |
| F184 | [PNG][png184] | [491 MB][l3184] | [ASN][asn184] | 910.3 | 0105403008001001019 |
| F213 | [PNG][png213] | [464 MB][l3213] | [ASN][asn213] | 910.2 | 0105402002001007006 |

入力画像との対応は association ファイル (ASN) の `products` → `members` → `expname` で確認できる. 例えば [F146 の ASN][asn146] には 5 露光 × 2 検出器 (WFI10, WFI13) の計 10 枚があり, その 1 枚が上記の L2 である. 各画素に寄与した画像は L3 の `context` 配列で確認する.

銀河バルジ全体のカラー画像は [NASA の Galactic Center][nasa] で拡大表示できる.


## カタログと画像の対応 { #image-example }

[先の例](#catalog-example) と同じ天体を [F146 の L2][l2] と [L3][l3146] で確認する. 2 ファイルを同じディレクトリに保存し, [ASDF](../inst/asdf.md) に格納された天球座標変換 (WCS) を使って, Table 6 の赤経・赤緯から画素位置を求める. 以下は `roman_datamodels` v1.2.0 を用いた例である.

```python
import roman_datamodels as rdm

ra, dec = 266.450970, -29.112234
files = [
    'r0105402002001002006_0001_wfi10_f146_cal.asdf',
    'r01054_p_v02002001002006_267m27x51y28_f146_coadd.asdf',
]
for filename in files:
    with rdm.open(filename) as model:
        x, y = model.meta.wcs.invert(ra, dec)
        print(model.data.shape, f'x = {x:.2f}, y = {y:.2f}')
        i, j = round(x), round(y)
        print(model.data[j-1:j+2, i-1:i+2])
```

| 画像 | 画素位置 (x, y) | `data` の単位 |
|---|---|---|
| L2 (WFI10) | (1160.10, 1888.94) | DN/s |
| L3 (267m27x51y28) | (2704.77, 1652.56) | MJy/sr |

![F146 で観測した RGES174548.233-290644.04 の周囲 5 秒角四方. 左は L2, 右は L3. 各画素を天球上の位置に配置した. 北が上, 東が左で, 水色の印は Table 6 の位置を示す. Roman WFI, Program 1054 (MAST) のデータから作成.](./figs/gbtdscc-f146.png)

WCS が返す `(x, y)` は 0 始まりで, 配列を参照するときは `data[y, x]` の順になる. カタログの `x`, `y` は 1 始まりであり, 対応する検出器と露光が同一かどうかも確認する必要がある.

この例の L2 では, 対象天体に最も近い画素の `dq` は 4 (`JUMP_DET`) である. 試験観測では姿勢変動による星像の移動が jump と判定される場合もある. 再測光の際は [Data Quality フラグ](../inst/data-quality.md) と周辺画素の状態を確認する.


## 参考資料

- [Terry et al. (2026), The Roman GBTDS Commissioning Catalog, arXiv:2612.19240v1][html]. 原論文の Fig. 2, 3, 6, 7, 8 を [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) に基づき掲載した. 一部の図のサイズとファイル形式を変更し, 日本語の説明を付した.
- [Roman GBTDS Commissioning Catalog v0.1, Zenodo, doi:10.5281/zenodo.24993197](https://doi.org/10.5281/zenodo.24993197)
- [STScI, Roman Commissioning Datasets][datasets] / [Roman Data Access FAQ][faq] / [Roman Acknowledgements and Citation Guidelines](https://roman-docs.stsci.edu/roman-acknowledgements-and-citation-guidelines)

[paper]: https://arxiv.org/abs/2612.19240
[html]: https://arxiv.org/html/2612.19240v1
[fig1]: https://arxiv.org/html/2612.19240v1#S2.F1
[fig4]: https://arxiv.org/html/2612.19240v1#S2.F4
[fig5]: https://arxiv.org/html/2612.19240v1#S2.F5
[table3]: https://arxiv.org/html/2612.19240v1#S3.T3
[table4]: https://arxiv.org/html/2612.19240v1#S4.T4
[table5]: https://arxiv.org/html/2612.19240v1#S4.T5
[table6]: https://arxiv.org/html/2612.19240v1#Sx1.T6
[rst]: https://www.stsci.edu/~jayander/RST1PASS/
[psfs]: https://www.stsci.edu/~jayander/RST1PASS/LIB/STDPSFs/
[issues]: https://roman-docs.stsci.edu/roman-news-hub/known-issues/known-issues-for-wfi-exposure-level-data-products
[zenodo]: https://zenodo.org/records/24993197
[readme]: https://zenodo.org/records/24993197/files/ReadMe.txt?download=1
[matched]: https://zenodo.org/records/24993197/files/MATCHED_CAT.parquet?download=1
[single]: https://zenodo.org/records/24993197/files/CAT.F146.parquet?download=1
[footprint]: https://zenodo.org/records/24993197/files/CAT.F146.footprints.npz?download=1
[nexus]: https://roman.science.stsci.edu/
[rges]: https://golmschenk.github.io/nena_component_tools/external_access/nexus_access_to_rges_data.html#gbtds-commissioning-catalog
[mast]: https://mast.stsci.edu/search/ui/#/roman_wfi
[datasets]: https://roman-docs.stsci.edu/roman-news-hub/roman-commissioning-datasets
[timeseries]: https://roman-docs.stsci.edu/roman-news-hub/roman-commissioning-datasets/high-cadence-time-series-datasets
[mosaics]: https://roman-docs.stsci.edu/roman-news-hub/roman-commissioning-datasets/image-mosaics-datasets
[vj]: https://roman-docs.stsci.edu/files/278176851/278176862/1/1796739026472/visits_J.csv
[vb]: https://roman-docs.stsci.edu/files/278176851/278176869/1/1796739026683/visits_B.csv
[faq]: https://roman-docs.stsci.edu/roman-news-hub/roman-data-access-faq
[levels]: https://roman-docs.stsci.edu/data-handbook/wfi-data-levels-and-products
[nasa]: https://science.nasa.gov/asset/roman/galactic-center/
[l1]: https://mast.stsci.edu/search/roman_wfi/api/v0.1/retrieve_product?product_name=r0105402002001002006_0001_wfi10_f146_uncal.asdf
[l2]: https://mast.stsci.edu/search/roman_wfi/api/v0.1/retrieve_product?product_name=r0105402002001002006_0001_wfi10_f146_cal.asdf
[png062]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v03003001001019_267m27x51y28_f062_preview.png
[l3062]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v03003001001019_267m27x51y28_f062_coadd.asdf
[asn062]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v03003001001019_267m27x51y28_f062_asn.json
[png087]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v02002001005006_267m27x51y28_f087_preview.png
[l3087]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v02002001005006_267m27x51y28_f087_coadd.asdf
[asn087]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v02002001005006_267m27x51y28_f087_asn.json
[png106]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v04005001001019_267m27x51y28_f106_preview.png
[l3106]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v04005001001019_267m27x51y28_f106_coadd.asdf
[asn106]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v04005001001019_267m27x51y28_f106_asn.json
[png129]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v04006001001019_267m27x51y28_f129_preview.png
[l3129]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v04006001001019_267m27x51y28_f129_coadd.asdf
[asn129]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v04006001001019_267m27x51y28_f129_asn.json
[png146]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v02002001002006_267m27x51y28_f146_preview.png
[l3146]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v02002001002006_267m27x51y28_f146_coadd.asdf
[asn146]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v02002001002006_267m27x51y28_f146_asn.json
[png158]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v04007001001019_267m27x51y28_f158_preview.png
[l3158]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v04007001001019_267m27x51y28_f158_coadd.asdf
[asn158]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v04007001001019_267m27x51y28_f158_asn.json
[png184]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v03008001001019_267m27x51y28_f184_preview.png
[l3184]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v03008001001019_267m27x51y28_f184_coadd.asdf
[asn184]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v03008001001019_267m27x51y28_f184_asn.json
[png213]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v02002001007006_267m27x51y28_f213_preview.png
[l3213]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v02002001007006_267m27x51y28_f213_coadd.asdf
[asn213]: https://stpubdata.s3.amazonaws.com/roman/public/1054/L3/r01054_p_v02002001007006_267m27x51y28_f213_asn.json
