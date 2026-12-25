---
title: WFI データ品質 (DQ) フラグ
description: Roman WFI データ製品の Data Quality 配列と解析時の扱い
tags: [DQ, CRDS, romancal]
---

# WFI データ品質 (DQ) フラグ

このページの内容は主に以下のソースを引用・参考にしている:

- [Data Quality Information](https://roman-docs.stsci.edu/data-handbook/wfi-data-levels-and-products/data-quality-information)

## 概要

Data Quality (DQ) フラグは, 画素の既知の異常特性や個々の露光で検出された事象をビットで表す. 複数の条件がある画素では, 各フラグをビット単位 OR で結合した整数値が DQ 配列に格納される.

DQ 値が 0 でないという理由だけで, 画素を一律に除外してはならない. フラグの意味と科学目的を照合して判断する. 一方, `DO_NOT_USE` (bit 0, 値 1) を含む画素は, 科学解析から除外することが公式文書で推奨されている. ほかのフラグと同時に立っていても, bit 0 の有無を検査する必要がある.

## DQ フラグの由来

### 較正参照ファイル

Bad Pixel Mask (BPM) 参照ファイルは, 装置特性評価で既知となった画素挙動を記録する. `romancal.dq_init.DQInitStep` が BPM の情報をデータモデルの DQ 配列へコピーし, 後続ステップがそこへフラグを追加する.

BPM には, dead, low quantum efficiency (low QE), resistor-capacitor (RC)/inverse RC, telegraph, open/adjacent-to-open などの画素クラスが含まれる. dark current や non-linearity に由来する情報は, 対応する別の参照ファイルから加わる.

参照ファイルは Roman Calibration Reference Data System (CRDS) で管理される. commissioning と運用で軌道上データが蓄積されるにつれ, BPM や `DO_NOT_USE` の対象クラスは更新される見込みである.

### 較正パイプライン

`romancal` の各処理ステップも, 露光ごとの状態を既存の DQ 値へビット単位 OR で追加する. 代表例は次のとおり.

| 条件 | フラグ | 主な処理 |
|---|---|---|
| 飽和 | `SATURATED` | saturation |
| A/D floor 未満 | `AD_FLOOR` | saturation |
| cosmic ray などの jump | `JUMP_DET` | ramp fitting / jump detection |
| guide window 読み出しの影響 | `GW_AFFECTED_DATA` | DQ initialization |
| 外れ値 | `OUTLIER` | higher-level processing |

`GW_AFFECTED_DATA`, `AD_FLOOR`, `OUTLIER` などは `DO_NOT_USE` と同時に設定される場合がある. この対象は軌道上での知見に応じて変わり得る.

## データ製品ごとの格納場所

### `dq2` と `pixeldq2`

2026 年 10 月 15 日公開の RAD 1.2.0 schema では, WFI image model の `dq2` と ramp model の `pixeldq2` が必須フィールドになった. いずれも従来の画素単位 DQ 配列と同じ 2 次元形状を持つ `uint32` 配列であり, 追加の pixel-level DQ flags を格納する.

`dq2` / `pixeldq2` は従来の `dq` / `pixeldq` とは別の配列である. 新しい schema の製品を解析する場合は, 一方だけを調べて全フラグを確認したとみなさない. 一方, 1.2.0 より前の schema で作成された既存製品には第 2 配列がない可能性があるため, model/schema version とフィールドの有無を確認して処理を分岐する.

RAD と `roman_datamodels` の release はデータ構造の公開を示すが, すべての archive products や operational pipeline builds が直ちに第 2 配列へ非ゼロのフラグを格納することを意味しない. 実データでは pipeline version, product schema, DQ definitions を併せて確認する.

### Level 2

Level 2 (L2) の較正済み露光には, science data と uncertainty arrays と同じ画素寸法の DQ 配列がある. ここには参照ファイル由来の既知の画素特性と, `romancal` が露光ごとに検出した条件が統合されている.

### Level 3 mosaic

Level 3 (L3) mosaic は複数の L2 画像を結合するため, 既定では DQ 配列を持たない. `DO_NOT_USE` を含む入力画素は co-add から除外される. どの L2 画像が出力位置へ寄与したかは `context` 配列で確認し, 必要に応じて元の L2 DQ 配列を調べる.

Mosaic Pipeline を手動実行する場合は `propagate_dq=True` により, 入力 L2 の DQ 情報を出力 mosaic と同じ寸法の追加 DQ 配列へ伝播できる. 解析では, 使用した `romancal` バージョンとパラメータも記録する.

STScI の既知の問題 (2026 年 12 月 22 日更新) によれば, 既定の inverse-variance map (IVM) 重み付けで作成した L3 mosaic では, 特に非常に明るい天体の中心付近で少数の重みが負になる場合がある. 負の重みが最も明るい画素を囲む環状領域に現れることが多い. STScI は, 誤差推定や検出の重み付けなど非負の逆分散重みを前提とする解析に重み配列を使用する前に, 重みが負の画素をマスクし, 影響領域の science data に明らかな欠陥がないか目視で確認するよう推奨している. 修正は将来の `romancal` および／または `stcal` release に反映される予定である.

Level 4 (L4) catalog の品質フラグについては, RDox で詳細が今後追加される予定である.

## 解析でのビット判定

`DO_NOT_USE` を含む画素を判定する例:

```python
from romancal.lib import dqflags

do_not_use = dqflags.pixel["DO_NOT_USE"]
bad_mask = (dq & do_not_use) != 0
good_mask = (dq & do_not_use) == 0
```

特定フラグについても同じ方法で判定できる.

```python
jump_mask = (dq & dqflags.pixel["JUMP_DET"]) != 0
saturated_mask = (dq & dqflags.pixel["SATURATED"]) != 0
```

フラグの名称と値はソフトウェア開発に伴い変化し得るため, 整数値を解析コードへ直接埋め込まず, 使用中の `roman_datamodels` が提供する定義を参照する. 結果の再現性のため, データ製品の pipeline/CRDS context とローカル環境のパッケージバージョンを記録することが望ましい.

## commissioning データの既知の制限

2026 年 12 月 8 日に Roman データは MAST で公開された. 同日時点の STScI の説明では, commissioning データは軌道上データを反映した参照ファイルと `romancal` 1.2.0 で再処理され, MAST の製品生成には CRDS context `roman_0104.pmap` が使用されている. 個々の製品の処理履歴はメタデータで確認する.

commissioning 中は姿勢安定度, 焦点, 較正状態などが変化しており, データ品質が時間とともに一様に改善するわけではない. 公開された curated datasets はデータ形式の習得や解析ワークフローの試験に利用できるが, Roman の完全な科学性能を表すものではない. curated collection 以外の観測は装置設定やデータ特性が大きく異なる可能性があり, STScI は利用を推奨していない. 各データセットの観測条件と注意事項を公式文書で確認する.

2026 年 12 月 8 日時点で報告された L2 製品と関連 catalog の制限には次がある:

- commissioning 中の姿勢変動により天体像が画素間を移動し, `ramp_fit` で jump と誤判定される場合がある. L2 の `data` と `dumo` 配列の和を使う方法が一つの回避策として示されている. 適用にあたっては公式の Exposure Pipeline の説明を参照する.
- 現在の画素単位 DQ フラグは影響を受けた画素の状態を常に十分に記述するわけではない. `DO_NOT_USE` は回復不能と判断された挙動を示すが, フラグだけで全ての影響を評価できるとは限らない.
- L2 から生成される L4 catalog の PSF photometry に用いる ePSF には jitter が適用されていない. 現在 CRDS で利用可能な ePSF は STPSF によるシミュレーションに基づき, 軌道上 ePSF が利用可能になるまで jitter 畳み込みは意図的に無効化されている. 軌道上データに基づく ePSF は作成・導入中である.

2026 年 12 月 14 日更新の既知の問題によれば, 大規模で複雑な星雲を含む L2 製品では, `romancal` の天体検出性能が低下し, Gaia 位置 catalog への位置合わせによって WCS が劣化する場合がある. STScI は対策を今後 KnowledgeBase 記事で説明し, 将来の `romancal` release で天体検出 algorithm を更新する予定としている. 位置測定では対象領域の WCS を確認する.

これらの制限と対策は commissioning データの解析に伴い更新される. 最新の既知の問題と各製品の処理条件を確認する.

## 注意事項

- 本ページは WFI imaging の STScI Science Operations Center (SOC) 製品を中心に扱う.
- WFI spectroscopy および microlensing の高次製品は Science Support Center (SSC) の文書を参照する.
- commissioning と初期運用では, BPM, DQ 定義, pipeline behavior が更新される可能性がある. 解析時点の RDox, `romancal`, `roman_datamodels`, CRDS context を確認する.

## 参考文献

- [Roman News Hub](https://roman-docs.stsci.edu/roman-news-hub) (STScI, 2026-12-08 更新)
- [Roman Commissioning Datasets](https://roman-docs.stsci.edu/roman-news-hub/roman-commissioning-datasets) (STScI, Publication: 2026-12-08)
- [Known Issues for WFI Exposure Level Data Products](https://roman-docs.stsci.edu/roman-news-hub/known-issues/known-issues-for-wfi-exposure-level-data-products) (STScI, 2026-12-22 更新)
- [Roman data quality flag definitions](https://github.com/spacetelescope/roman_datamodels/blob/main/src/roman_datamodels/dqflags.py) (`roman_datamodels`, STScI)
- [RAD 1.2.0 release](https://github.com/spacetelescope/rad/releases/tag/1.2.0) (STScI, 2026-10-15)
- [roman_datamodels 1.2.0 release](https://github.com/spacetelescope/roman_datamodels/releases/tag/1.2.0) (STScI, 2026-10-15)
