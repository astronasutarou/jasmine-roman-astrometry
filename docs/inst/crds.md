---
title: Roman CRDS と WFI 較正参照ファイル
description: Roman WFI の CRDS context, 較正参照ファイル, 解析時の確認事項
tags: [Roman, WFI, CRDS, calibration, reference file, spectroscopy, BAM, distortion, astrometry, romancal]
---

# Roman CRDS と WFI 較正参照ファイル

このページの内容は主に以下のソースを引用・参考にしている:

- [CRDS for Reference Files](https://roman-docs.stsci.edu/data-handbook/accessing-wfi-data/crds-for-reference-files)

## 概要

Calibration Reference Data System (CRDS) は, Roman WFI Data Pipelines が使用する較正参照ファイルと parameter file を管理する. exposure-level pipeline は Level 1 (L1) の未較正データを Level 2 (L2) の較正済み rate image に変換する際に CRDS を利用する. Roman I-Sim などの simulation tool も参照ファイルを利用する.

CRDS context は pipeline mapping (PMAP) ファイルで表され, 各参照ファイル種別に使用する reference mapping (RMAP) を指定する. RMAP は観測 metadata を参照ファイルに対応付ける. `USEAFTER` は適用開始時刻であり, CRDS は観測時刻以前で最も近い `USEAFTER` と参照ファイル種別ごとの追加条件を用いて選択する. 例えば, 観測日が 2027-01-01 で, dark file の適用開始日が 2026-12-01 と 2027-01-07 の場合, 前者が選択される.

## 現行の較正状況

2026-12-08 更新の Roman News Hub によれば, 同日時点で MAST の製品は `romancal` 1.2.0 と `roman_0104.pmap` で生成されている. CRDS context 一覧では 2026-12-19 の確認時点で `roman_0105.pmap` が `latest` と表示される. これは確認時点の状況であり, 個々の製品に使用された context を保証するものではない. また server の `latest` と pipeline release の検証済み context は同じ意味ではない. 製品の metadata と log で実際の設定を確認する.

参照ファイルは commissioning data の解析に伴って改善されている. 2026-11-25 には distortion, dark, gain, read noise, linearity, bad pixel mask, flat などが更新された. 個別の観測に適用される file は detector, 観測時刻, optical element などの条件に依存する.

### Detector と撮像較正

bad pixel mask は既知の異常画素を記録し, dark, gain, read noise, saturation, linearity は各 detector の特性を記述する. commissioning data に基づく mask の一部は装置の温度サイクル間に取得されたデータに最も適している. 使用する観測に対する適用範囲を確認する.

flat は画素応答を補正し, photom は測光較正に用いられる. CRDS の delivery note によれば, F062 の応答を近似する flat には氷に伴う週単位の応答変動を捉えるため, 観測時刻に近い較正データが用いられる.

2026-12-14 更新の STScI の既知の問題では, `roman_0104.pmap` の flat は P-flat と L-flat の取得時期に対応する氷の影響を受けた filter bandpass ではなく, 内部 flat 用の RCS LED で規格化されている. このため, 同じ天体の測定 flux が時間とともに青側で約 15%, 赤側で約 5% 変動し得る. 対策は調査中であり, STScI は `flat` 参照ファイルの更新を予定している.

同じ文書によれば, `photom` 参照ファイル内の effective area 配列 (単位 m²) は運用開始時の model に対応し, 軌道上の測光 zero point に合わせた再規格化が未実施である. `stsynphot` などでこの配列を使用する際は, effective area と単位なしの throughput を混同せず, [synphot tutorial](https://github.com/spacetelescope/roman_notebooks/tree/main/notebooks/synphot) が示す filter・detector ごとの補正係数を適用する. STScI は `photom` ファイルの更新も予定している. これらは文書更新日時点の制限であり, 個々の製品で使用された参照ファイルと最新の既知の問題を確認する.

同文書の更新時点では, prompt 製品は 2026-11-25 の参照ファイル更新前に取得された最新の週次 flat を引き続き使用しており, それ以降の noodle flagging と ice-flat 補正は更新されていない. STScI は 11 月 25 日以降の CRDS ファイルの作成・配信を予定している.

基準画素補正は読み出しノイズの推定・除去に用いられる. `roman_0104.pmap` の delivery note は重み付け mode の既定値を戻したと説明しており, dynamic weight mode は試験中である.

### 位置較正と ePSF

distortion 参照ファイルは detector 座標から sky coordinates への WCS model に関係し, pixel area map は歪みのある detector frame の測光に用いられる. Boresight Alignment Matrix (BAM) は望遠鏡の pointing reference と姿勢基準系の alignment を表し, detector distortion とは別の参照ファイルである. 軌道上 commissioning 観測に基づく SIAF の更新を反映したファイルが配信されている. 異なる context の位置測定を比較する際は, 選択された BAM と distortion を確認し, 精度への影響を実データで評価する.

ePSF は PSF fitting に用いられる. CRDS の delivery note は `roman_0083.pmap` で commissioning 観測由来の ePSF を配信したと記す. 配信だけから個々の製品への適用を推定せず, 製品 metadata と公式の更新情報を確認する.

2026-12-18 に配信された `roman_0105.pmap` は WFI の distortion mapping を更新し, `BORESIGHT` と `CGI GEN` aperture 用の参照ファイルを有効にする. CRDS の delivery note によれば, これらは特定 aperture を用いる program の処理上の問題に対処するため手作業で作成され, 特定の keyword のため検証を無効にして作成された. この配信だけから通常の WFI detector 全体の distortion が変更されたことや, 個々の MAST 製品への適用を推定しない.

### 分光較正

grism と prism の初期参照ファイルには optical model, absolute flux calibration, spectral PSF, relative flux calibration (`relflux`), small-scale flat (`sflat`) がある. CRDS の delivery note によれば, 初期の `relflux` と `sflat` は unity の dummy file であり, 軌道上データによる更新が予定されている. 個別の分光解析では実際に選択されたファイルとその適用範囲を確認する.

## ローカル環境の設定

`romancal` から Roman CRDS へ接続する基本設定は次のとおり.

```bash
export CRDS_SERVER_URL=https://roman-crds.stsci.edu
export CRDS_PATH=$HOME/data/crds_cache/
```

特定の context で結果を再現する場合は, その製品に記録された PMAP を指定する. 例えば `roman_0104.pmap` を用いた処理を再現する場合は次のように設定する.

```bash
export CRDS_CONTEXT=roman_0104.pmap
```

`latest` は変化するため, 比較や再現には具体的な context 名を記録する. `romancal` version と parameter file も結果に影響する.

## 解析時の確認事項

- archive product の ASDF metadata と処理 log から, 使用された context と参照ファイル名を確認する.
- ローカル再処理では `romancal` version, `CRDS_CONTEXT`, parameter file と実行時刻を記録する.
- 異なる context を比較する際は PMAP 全体の差分を確認し, BAM, distortion, ePSF の一つだけが異なると仮定しない.
- commissioning data の観測条件と較正は変化している. ファイルの適用範囲と既知の制限を確認し, 測光・位置精度の変化は実データで評価する.

## 参考文献

- [Roman News Hub](https://roman-docs.stsci.edu/roman-news-hub) (STScI, 2026-12-08 更新)
- [Known Issues for WFI Exposure Level Data Products](https://roman-docs.stsci.edu/roman-news-hub/known-issues/known-issues-for-wfi-exposure-level-data-products) (STScI, 2026-12-14 更新)
- [Roman CRDS All Contexts](https://roman-crds.stsci.edu/display_all_contexts/) (STScI, 2026-12-19 閲覧)
- [Commissioning Data Considerations](https://roman-docs.stsci.edu/roman-news-hub/roman-commissioning-datasets/commissioning-data-considerations)
- [Exposure Pipeline](https://roman-docs.stsci.edu/data-handbook/roman-wfi-data-pipelines/exposure-pipeline)
- [romancal DMS Operational Build Versions](https://github.com/spacetelescope/romancal#dms-operational-build-versions)
