---
title: Roman CRDS と WFI 較正参照ファイル
description: Roman WFI の現行 CRDS context, 較正参照ファイル, 解析時の確認事項
tags: [Roman, WFI, CRDS, calibration, reference file, spectroscopy, BAM, distortion, astrometry, romancal]
---

# Roman CRDS と WFI 較正参照ファイル

このページの内容は主に以下のソースを引用・参考にしている:

- [CRDS for Reference Files](https://roman-docs.stsci.edu/data-handbook-home/accessing-wfi-data/crds-for-reference-files) (STScI, Publication: 2024-01-05, Latest Update: 2024-12-20)
- [Roman CRDS All Contexts](https://roman-crds.stsci.edu/display_all_contexts/) (STScI, Delivery: 2026-12-01, 2026-12-03 閲覧)
- [Exposure Pipeline](https://roman-docs.stsci.edu/data-handbook/roman-wfi-data-pipelines/exposure-pipeline) (STScI, 2026-12-03 閲覧)
- [Historical References: roman_0102.pmap](https://roman-crds.stsci.edu/context_table/roman_0102.pmap) (STScI, 2026-12-01 閲覧)
- [Browse roman_0093.pmap](https://roman-crds.stsci.edu/browse/roman_0093.pmap) (STScI, Delivery: 2026-11-27, Activation: 2026-11-28)
- [Historical References: roman_0093.pmap](https://roman-crds.stsci.edu/context_table/roman_0093.pmap) (STScI, 2026-11-28 閲覧)

## 概要

Calibration Reference Data System (CRDS) は, Roman WFI Data Pipelines が使用する較正参照ファイルと parameter file を管理する. exposure-level pipeline は, Level 1 (L1) の未較正データから Level 2 (L2) の較正済み rate image を生成する際に CRDS を利用する. Roman I-Sim などの simulation tool も一部の参照ファイルを利用する.

CRDS context は pipeline mapping (PMAP) ファイルで表され, 各参照ファイル種別に使用する reference mapping (RMAP) を指定する. RMAP は観測メタデータを参照ファイルへ対応付ける. `USEAFTER` は参照ファイルの適用開始時刻であり, CRDS は観測時刻以前で最も近い `USEAFTER` と, 参照ファイル種別ごとの追加条件を用いてファイルを選択する.

処理に使われた context 名はデータ製品の ASDF metadata に記録される. L2 ASDF では, 使用した各参照ファイル名も metadata の dictionary と処理 log から確認できる. 再現性を保つには, `romancal` version だけでなく context 名と参照ファイル名を記録する.

## 現行の較正状況

2026-12-03 の確認時点で, CRDS の context 一覧は 2026-12-01 に delivery された `roman_0104.pmap` を `latest` と表示している. 2026-12-01 時点で `latest` であった `roman_0102.pmap` は `archived` と表示されている. `latest` は CRDS server 上の状態であり, 既存製品の処理や pipeline release に対応する検証済み context を意味しない. 実際に使用された context と参照ファイルは製品の metadata と log で確認する.

2026-11-27 時点で `latest` であった `roman_0078.pmap` は, `roman_0077.pmap` までの imaging, detector, spectral calibration files, Boresight Alignment Matrix (BAM), detector distortion, pixel area map を引き継ぎ, WFI empirical point-spread function (ePSF) の mapping を更新している.

### 2026-12-01 に delivery された基準画素補正 parameter

CRDS の delivery note によれば, `roman_0103.pmap` は WFI の `pars-refpixstep` RMAP を初期化し, 続く parameter file の delivery に備えた. `roman_0104.pmap` は新しい基準画素補正 step の parameter file を delivery し, 重み付け mode の既定値を元に戻した. delivery note は dynamic weight mode が試験中であり, commissioning data 全体に基づく sigma threshold はまだ決定されていないと説明している.

基準画素補正は露光データの読み出し電子ノイズを推定・除去する exposure pipeline の処理である. この delivery note はノイズや測光・位置精度への影響を定量化していない. `latest` の表示は既存製品にこの設定が適用されたことを意味しないため, 処理に使用した context と parameter を確認する. 出典: [CRDS context 一覧](https://roman-crds.stsci.edu/display_all_contexts/) (Delivery: 2026-12-01), [Exposure Pipeline](https://roman-docs.stsci.edu/data-handbook/roman-wfi-data-pipelines/exposure-pipeline).

### 2026-11-30 に delivery された context

CRDS の delivery note によれば, `roman_0102.pmap` は `2026-09-01` を `USEAFTER` とする古い地上試験由来の saturation, linearity, inverse linearity の参照ファイルの一部を RMAP から除去した. これらの種別には, `2023-08-01` に遡る `USEAFTER` を持つ新しいファイルが既に delivery されている. この日付は選択条件であり, 観測日や作成日を意味しない.

`roman_0096.pmap` から `roman_0099.pmap` は, 軌道上 commissioning data に由来する BAM を再作成し, `set_telescope_pointing` 用の V2 ref, V3 ref, V3 ideal y angle の metadata を追加した. `roman_0100.pmap` の ExposurePipeline parameter file は `source_catalog.match_jitter=False` を設定し, CRDS ePSF に jitter の畳み込み・逆畳み込みを行わない. delivery note は, 軌道上 ePSF が利用可能になる前に STPSF model に基づく ePSF を使う場合を想定している. `roman_0101.pmap` は skycells reference file に parity に関する `vparity` metadata を追加し, Build 24 の `romancal` の変更と対応する.

2026-12-01 の確認時点では `roman_0096.pmap` から `roman_0101.pmap` は `archived` と表示されている. `roman_0102.pmap` の [context table](https://roman-crds.stsci.edu/context_table/roman_0102.pmap) には, 更新された BAM, ExposurePipeline parameter, skycells, saturation, linearity, inverse linearity の RMAP が含まれる. 実際の製品に適用された context, 参照ファイルと parameter は metadata と log で確認する. delivery note は測光・位置精度への影響を定量化していない. 出典: [CRDS context 一覧](https://roman-crds.stsci.edu/display_all_contexts/) (Delivery: 2026-11-30).

### 2026-11-25 に delivery された context

CRDS の context 一覧では, 2026-11-25 に `roman_0079.pmap` から `roman_0083.pmap` が delivery された一方, 2026-11-27 時点ではこれらは `archived`, `roman_0078.pmap` は `latest` と表示されている. 以下の新しい参照ファイルを `latest` context で選択されるものとみなさず, 処理に使用した context と参照ファイルを確認する.

- `roman_0079.pmap`: commissioning の軌道上データに基づく distortion reference files を再作成し, `set_telescope_pointing` 用の V2 ref, V3 ref, V3 ideal y angle の metadata を追加した.
- `roman_0080.pmap`: commissioning data に基づく bad pixel mask, dark rate, photom を追加した. mask は 2026-10-20 と 2026-11-18 の装置の温度サイクルの間に取得されたデータに最も適している.
- `roman_0081.pmap` と `roman_0082.pmap`: 地上の熱真空試験データと, 該当する場合は軌道上 commissioning data を用いた gain, read noise, saturation, linearity, inverse linearity の参照ファイルを追加した.
- `roman_0083.pmap`: CAR-140 (PID 1008) の軌道上 commissioning data を用いた ePSF library を追加した. モデルは 4 倍に oversample され, pixel 内で積分済みである. 一方, extended ePSF は STPSF model を pixel 内で積分し, 正規化した CRDS IPC kernel と畳み込んだものである.

これらは CRDS の delivery の記述であり, アストロメトリや測光の精度改善量を示すものではない. 適用範囲と activation の状態は利用時に CRDS で再確認する. 出典: [CRDS context 一覧](https://roman-crds.stsci.edu/display_all_contexts/) (Delivery: 2026-11-25), [`roman_0083.pmap` の context table](https://roman-crds.stsci.edu/context_table/roman_0083.pmap).

### Imaging および detector calibration

`roman_0078.pmap` が引き継いだ主な参照ファイルは次のとおりである.

| 種別 | ファイル数・適用範囲 | 公式に示された由来 |
|---|---|---|
| flat | 144 files: imaging の 18 detectors × 8 filters | TVAC および SCIPA ground testing |
| saturation, mask, linearity, inverse linearity, photom | 各 18 files: imaging および spectral modes | TVAC および SCIPA ground testing |

`roman_0078.pmap` では, flat, saturation, mask, linearity, inverse linearity, photom は `2026-09-01 00:00:00` を `USEAFTER` とする detector 別ファイルを引き続き選択する. flat は imaging filter ごとに選択され, `GRISM`, `PRISM`, `DARK` には適用されない.

### 軌道上データに基づく F062 flat の delivery

CRDS は 2026-11-27 に `roman_0084.pmap` から `roman_0093.pmap` までの context を delivery し, WFI detectors の半数を対象とする新しい flat reference files を各 delivery note で報告した. これらは dark element で規格化した RCS LED band 1 のデータを用い, F062 filter の応答を近似する. 画素間の変動は CAR-94 (PID 1027), 低空間周波数の変動は CAR-140 に基づき, CAR-141 による測光規格化と GSFC v3 ice model による氷の応答補正を含む.

delivery note によれば, flat は最も近い CAR-94 pass から観測までの時間差がおよそ 3.5-4.5 日以内となるよう選択され, 週単位の氷に伴う応答変動を捉える. 2026-11-29 の確認時点では, `roman_0093.pmap` が `latest` と表示されている. この context の [`roman_wfi_flat_0019.rmap`](https://roman-crds.stsci.edu/browse/roman_wfi_flat_0019.rmap) は detector, optical element, exposure start time に基づいて参照ファイルを選択する. 新しい delivery が標準処理に使用されているとは限らないため, 解析では実際に使用された context と flat file を確認する. delivery note は測光精度の改善量を定量化していない.

### Detector 別 ePSF mapping

`roman_0078.pmap` の `roman_wfi_epsf_0005.rmap` は, WFI の 18 detectors と 8 imaging filters の組ごとに detector 別 ePSF reference file を選択する. RMAP の change level は `SEVERE` であり, 2026-11-12 に delivery および activation された.

CRDS の delivery note によれば, 従来の mapping には開発用に simulation された WFI02 の ePSF が含まれ, 当時は全 detectors に適用されていた. 0078 はこれらの古い files を除去し, すでに delivery 済みの detector 別 files を使用する mapping に整理した. 各 entry の `USEAFTER` は `2020-01-01 00:00:00` であるが, これは selection rule の適用時刻であり, ePSF が 2020 年の軌道上観測から導出されたことを意味しない.

この更新は detector 間の PSF 差を扱う解析と PSF-fitting photometry に関係する. 一方, delivery note は ePSF の導出データ, detector ごとの PSF residual, 測光精度, centroiding または astrometric accuracy の改善量を示していない. 解析結果を比較・再現する場合は, PMAP 名に加えて実際に選択された ePSF reference file 名を記録する.

### 軌道上 SIAF に基づく distortion と pixel area

`roman_0077.pmap` の `roman_wfi_distortion_0006.rmap` と `roman_wfi_area_0006.rmap` は, 18 detectors すべてについて `2026-10-13 02:22:00` を `USEAFTER` とする新しい参照ファイルを選択する. 両 RMAP の change level は `SEVERE` である.

参照ファイルは, commissioning activity CAR-86.17 の軌道上観測に基づいて 2026-10-13 に生成された新しい SIAF から作成された. CRDS の delivery note は, この SIAF の release identifier を示していない. 一つ前の `roman_0076.pmap` は, CAR-50 Payload Focus and Alignment Campaign (PFAC) の反復後に実施された CAR-86.15 に基づく SIAF `PRDOPSRSOC-013` を用い, `2026-10-09 03:37:00` から適用する参照ファイルを選択していた. `roman_0075.pmap` は, PFAC 1 後の CAR-86.11 に基づく `PRDOPSRSOC-012` を用い, `2026-10-04 01:28:00` から適用する参照ファイルを選択していた. 0075 の delivery note は pixel scale の変更に加え, WFI-CEN aperture location に約 23 pixels の shift が見つかったと記録している.

この約 23 pixels は 0075 で報告された WFI-CEN aperture の参照位置の shift であり, 個々の天体の astrometric residual や sky coordinates 上の一様な shift を直接示す値ではない. 0077 の delivery note は detector ごとの係数差, 0076 からの shift, 天球上の residual を定量化していない. distortion は detector 座標から sky coordinates への WCS model に, pixel area map は歪みのある detector frame での測光補正に関係するため, context をまたいで位置・測光を比較する場合は実データで影響を評価する.

### Spectral calibration

`roman_0073.pmap` は, grism と prism について次の 5 種別を各 1 file, 合計 10 files の初期参照ファイルとして選択する.

| 種別 | 内容 | 現在の状態・由来 |
|---|---|---|
| `optmodel` | direct image と dispersed image の対応, trace, wavelength solution を含む optical model | TVAC ground testing で更新された WFI as-built design model から導出 |
| `absflux` | absolute flux calibration | TVAC ground testing で更新された WFI as-built design model から導出 |
| `specpsf` | spectral point-spread function (PSF) | TVAC ground testing で更新された WFI as-built design model から導出 |
| `relflux` | relative flux calibration | unity を設定した dummy file |
| `sflat` | pixel-level small-scale flat-field | unity を設定した dummy file |

各 RMAP は `GRISM` と `PRISM` を分け, `2020-01-01 00:00:00` を `USEAFTER` として対応するファイルを選択する. change level は `SEVERE` である.

`relflux` と `sflat` は in-flight commissioning data による更新が予定されている. したがって, 現在の処理は波長依存の相対感度や画素ごとの小スケール分光 flat を実測値で補正したものではない. 分光データの定量解析では, dummy file の制約を明示する必要がある. `optmodel`, `absflux`, `specpsf` も ground model に基づく初期値であり, commissioning 後に更新される可能性がある.

### Boresight alignment

`roman_0093.pmap` の `roman_wfi_bam_0008.rmap` は, `2026-10-13 02:22:00` 以降の exposure に `roman_wfi_bam_0007.asdf` を選択する. この BAM は, CAR-86.17 の軌道上観測に基づいて 2026-10-13 に生成された新しい SIAF から導出された. RMAP の change level は `SEVERE` である.

`2026-10-09 03:37:00` から `2026-10-13 02:22:00` より前の exposure には `roman_wfi_bam_0006.asdf` が選択される. この BAM は, CAR-50 PFAC の反復後に実施された CAR-86.15 の軌道上観測に基づく SIAF `PRDOPSRSOC-013` から導出された. `2026-10-04 01:28:00` から `2026-10-09 03:37:00` より前の exposure には, 最初の PFAC 後の commissioning で得た軌道上 quaternion 値を反映した `roman_wfi_bam_0005.asdf` が選択される. さらに, `2026-09-01 00:00:00` から `2026-10-04 01:28:00` より前の exposure には, 2026-09-18 から 2026-09-20 の CAR-86.4 および CAR-86.7 恒星観測から導出された `roman_wfi_bam_0004.asdf` が選択される.

BAM は WFI, observatory boresight, FGS の相対 alignment に関係する. CRDS では BAM と detector distortion が別の参照ファイル種別として管理されているため, 同じ SIAF delivery に基づく更新であっても, BAM と detector distortion model の役割を同一視してはならない. 0077 の delivery note は quaternion の数値差や astrometric shift の大きさを示していない.

## ローカル環境の設定

`romancal` から Roman CRDS へ接続する基本設定は次のとおり.

```bash
export CRDS_SERVER_URL=https://roman-crds.stsci.edu
export CRDS_PATH=$HOME/data/crds_cache/
```

特定の context で再処理する場合は `CRDS_CONTEXT` を明示する. 次は `roman_0078.pmap` で処理された結果を再現する場合の例であり, 現行の `latest` context を推奨するものではない.

```bash
export CRDS_CONTEXT=roman_0078.pmap
```

`latest` context は更新され得る. 既存結果を再現する場合は, 処理時点の具体的な PMAP 名を指定し, pipeline release に対応する検証済み context も確認する. 公式 `romancal` release table では, 2026-11-10 公開の release 1.2.0 (27Q1_B24) と 2026-10-19 公開の release 1.0.3 (26Q3_B22.6) に `roman_0077.pmap` が対応付けられている. 2026-11-15 時点で server 上の `latest` であった `roman_0078.pmap` は同表の operational build に対応付けられていない. release と対応 context の組は, CRDS server 上の `latest` context と必ずしも同一ではない. `1.0.3` は Build 22 系の patch release であり, Build 23 の `1.1.0` や Build 24 の `1.2.0` より新しい運用系列を意味しない.

### WFI18 first-read transient の変更

`romancal` 1.0.3 は, WFI18 の最初の resultant に現れる transient signal を補正する `wfi18_transient` step を更新した. 4 resultants の exposure では, 従来の affected rows の masking への fallback に代えて, 最後の 2 resultants から弱く照射された pixels を選び, transient を fit して減算する. さらに, 弱照射 pixels の選択基準が各 column の中央値と比較されていた実装誤りを修正し, 意図どおり各 row の中央値と比較するようになった. この処理は WFI imaging, prism, grism の WFI18 data に適用される.

この変更は CRDS reference file の追加・差し替えではなく, 同じ `roman_0077.pmap` に対応する pipeline code の変更である. WFI18 の結果を比較・再現する場合は, CRDS context だけでなく `romancal` version も確認する.

### `romancal` 1.2.0 の主な変更

2026 年 11 月 10 日公開の `romancal` 1.2.0 は, DMS operational build `27Q1_B24` に対応し, 検証済み CRDS context として `roman_0077.pmap` を用いる. 解析に関係する主な変更は次のとおりである.

- `TimeDomainCatalogStep` を追加し, 一つ以上の入力 catalog の天体位置について, 個々の L2 image 上で PSF photometry と forced aperture photometry を行えるようになった.
- `SourceCatalogStep` は, 複数スケールの matched filter と watershed deblending を組み合わせる検出法へ変更された. `kernel_fwhm` と `bkg_boxsize` の単位は pixel から arcsec へ変わり, catalog には検出 template・significance, 非 mask Kron flux, `image_flags2`, PSF 位置誤差などが追加された. また, L2 image と source catalog から empirical ePSF reference file を作る `roman_epsf_from_model` が追加された.
- reference-pixel correction は sigma clipping による外れ値除去と DR15 voltage sag の row ごとの動的補正に対応し, saturation step は飽和画素からの charge migration の影響を既定で mask するようになった. 2, 3, 4 resultants の image も処理できる.
- `TweakRegStep` の sigma clipping は既定の統計量が RMSE から MAD に変わり, 既定の反復上限が 3 から 10 へ増えた. crowded field での不一致 pair に対する robustness を意図した変更である. telescope pointing の算出法と skycell WCS の handedness の扱いも更新された.

これらは pipeline code と data-product behavior の変更であり, 新しい CRDS context の公開を意味しない. 特に検出 parameter の単位, source-catalog column, DQ 配列, PSF model, astrometric alignment の挙動が変わるため, 旧 release と結果を比較する場合は `romancal` version と parameter file を記録する. TweakReg と pointing の変更は処理の robustness や WCS の一貫性に関係するが, 個別データに対する absolute astrometric accuracy の改善量を保証するものではない.

## 解析時の確認事項

- archive product では ASDF metadata と処理 log から CRDS context と参照ファイル名を確認する.
- ローカル再処理では `romancal` version, `CRDS_CONTEXT`, parameter file, 実行時刻を記録する.
- 異なる context の結果を比較する場合は PMAP 全体の差分を確認し, BAM, distortion, ePSF のいずれかだけが異なると仮定しない.
- WFI spectral mode の処理では, `relflux` と `sflat` が commissioning data に基づく更新前の dummy file であることを確認する.
- 過去の data release や operational build は, server 上の `latest` ではなく指定された検証済み context を用いる場合がある.
- BAM や distortion 更新の astrometry への影響を報告する場合は, CRDS の説明と実データで測定した結果を区別する.

## Context と pipeline の更新履歴

[Roman CRDS All Contexts](https://roman-crds.stsci.edu/display_all_contexts/) (STScI, 2026-11-15 閲覧) と [`romancal` DMS Operational Build Versions](https://github.com/spacetelescope/romancal#dms-operational-build-versions) に基づき, 主な context と pipeline release の更新を次にまとめる. RMAP のリンクは, 各 context で更新された参照ファイル種別を示す.

| 種別 | Context / release | 日付 | 更新内容 |
|---|---|---|---|
| CRDS | [`roman_0078.pmap`](https://roman-crds.stsci.edu/context_table/roman_0078.pmap) | Delivery/Activation: 2026-11-12 | 全 detectors に流用されていた開発用 WFI02 ePSF files を除去し, detector 別 files を選択する [ePSF mapping](https://roman-crds.stsci.edu/browse/roman_wfi_epsf_0005.rmap) に更新 |
| Pipeline | [`romancal` 1.2.0](https://github.com/spacetelescope/romancal/releases/tag/1.2.0) | Release: 2026-11-10 | DMS operational build `27Q1_B24`; 検証済み context は `roman_0077.pmap` |
| Pipeline | [`romancal` 1.0.3](https://github.com/spacetelescope/romancal/releases/tag/1.0.3) | Release: 2026-10-19 | DMS operational build `26Q3_B22.6`; 検証済み context は `roman_0077.pmap`; WFI18 first-read transient 処理を更新 |
| CRDS | [`roman_0077.pmap`](https://roman-crds.stsci.edu/context_table/roman_0077.pmap) | Delivery/Activation: 2026-10-13 | CAR-86.17 の軌道上観測に基づいて 2026-10-13 に生成された SIAF を反映した [BAM](https://roman-crds.stsci.edu/browse/roman_wfi_bam_0008.rmap), [distortion](https://roman-crds.stsci.edu/browse/roman_wfi_distortion_0006.rmap), [pixel area map](https://roman-crds.stsci.edu/browse/roman_wfi_area_0006.rmap) |
| CRDS | [`roman_0076.pmap`](https://roman-crds.stsci.edu/context_table/roman_0076.pmap) | Delivery/Activation: 2026-10-09 | CAR-86.15 に基づく SIAF `PRDOPSRSOC-013` を反映した [BAM](https://roman-crds.stsci.edu/browse/roman_wfi_bam_0007.rmap), [distortion](https://roman-crds.stsci.edu/browse/roman_wfi_distortion_0005.rmap), [pixel area map](https://roman-crds.stsci.edu/browse/roman_wfi_area_0005.rmap) |
| CRDS | [`roman_0075.pmap`](https://roman-crds.stsci.edu/context_table/roman_0075.pmap) | Delivery/Activation: 2026-10-08 | CAR-86.11 に基づく SIAF `PRDOPSRSOC-012` を反映した [distortion](https://roman-crds.stsci.edu/browse/roman_wfi_distortion_0004.rmap) と [pixel area map](https://roman-crds.stsci.edu/browse/roman_wfi_area_0004.rmap) |
| CRDS | [`roman_0074.pmap`](https://roman-crds.stsci.edu/context_table/roman_0074.pmap) | Delivery: 2026-10-05 | 最初の PFAC 後の軌道上 quaternion 値を反映した [BAM](https://roman-crds.stsci.edu/browse/roman_wfi_bam_0006.rmap) |
| CRDS | [`roman_0073.pmap`](https://roman-crds.stsci.edu/context_table/roman_0073.pmap) | Activation: 2026-10-02 | grism/prism 用の初期 [optical model](https://roman-crds.stsci.edu/browse/roman_wfi_optmodel_0002.rmap), [absolute flux calibration](https://roman-crds.stsci.edu/browse/roman_wfi_absflux_0002.rmap), [spectral PSF](https://roman-crds.stsci.edu/browse/roman_wfi_specpsf_0002.rmap), [relative flux calibration](https://roman-crds.stsci.edu/browse/roman_wfi_relflux_0002.rmap), [small-scale flat-field](https://roman-crds.stsci.edu/browse/roman_wfi_sflat_0002.rmap) |
| CRDS | [`roman_0072.pmap`](https://roman-crds.stsci.edu/context_table/roman_0072.pmap) | Activation: 2026-09-24 | [flat](https://roman-crds.stsci.edu/browse/roman_wfi_flat_0008.rmap), [pixel area map](https://roman-crds.stsci.edu/browse/roman_wfi_area_0003.rmap), [distortion](https://roman-crds.stsci.edu/browse/roman_wfi_distortion_0003.rmap), [mask](https://roman-crds.stsci.edu/browse/roman_wfi_mask_0005.rmap), [photom](https://roman-crds.stsci.edu/browse/roman_wfi_photom_0006.rmap), [linearity](https://roman-crds.stsci.edu/browse/roman_wfi_linearity_0006.rmap), [inverse linearity](https://roman-crds.stsci.edu/browse/roman_wfi_inverselinearity_0006.rmap), [saturation](https://roman-crds.stsci.edu/browse/roman_wfi_saturation_0004.rmap) |
| CRDS | [`roman_0067.pmap`](https://roman-crds.stsci.edu/context_table/roman_0067.pmap) | Activation: 2026-09-21 | CAR-86.4/86.7 の恒星観測に基づく [BAM](https://roman-crds.stsci.edu/browse/roman_wfi_bam_0005.rmap); `roman_wfi_bam_0004.asdf` を追加 |
| CRDS | [`roman_0066.pmap`](https://roman-crds.stsci.edu/context_table/roman_0066.pmap) | Activation: 2026-09-19 | CAR-86.4 の恒星観測に基づく BAM |
| CRDS | [`roman_0065.pmap`](https://roman-crds.stsci.edu/context_table/roman_0065.pmap) | Activation: 2026-09-16 | commissioning で測定した軌道上 BAM を初めて追加 |

注: `roman_0074.pmap` は context history に delivery 日付のみが表示されるため, 表では delivery 日付を示した.
