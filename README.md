# BATONS MK.7 — RhinoBike

鋭い角を持つサイ型の三輪バイクロボット。

<img src="images/main.jpg" width="420" alt="MK.7">

- 資料の日付: 2022-11-23
- 作者: 三好陽向 (Hinata Miyoshi)

## 概要

- 後輪駆動+前輪サーボステアリング
- 先端はサイの角
- 赤外線リモコン操作

## 操作

市販のテレビ用赤外線リモコン(ELECOM ERC-TV01SBK-MU)

| キー | 動作 |
|---|---|
| 電源 | リセット |
| 2 / 8 | 前進 / 後退 |
| 4 / 6 | 左 / 右 |
| 5 | 停止 |
| 11 | サーボをセンターへ |

## ハードウェア

| 項目 | 内容 |
|---|---|
| マイコン | Arduino UNO(回路図より) |
| 電源 | 単3電池×4 |
| 赤外線受信 | D11 |
| 駆動モーター | D9 / D10 |
| ステアリングサーボ | D8 |

## 回路図・配線

![circuit.png](docs/circuit.png)

## プログラム

- [`firmware/RhinoBike_IR/RhinoBike_IR.ino`](firmware/RhinoBike_IR/RhinoBike_IR.ino) — リモコン操作プログラム
- [`firmware/RhinoBike/RhinoBike.ino`](firmware/RhinoBike/RhinoBike.ino) — 別バージョン: 超音波センサー2個・ブザー・音声データ入り

使用ライブラリ: IRremote, Servo

> IRremote は `decode(&results)` を使う旧API(2.x系の書き方)。新しい版ではそのままコンパイルできない。

Pagesで保管していたコードを `.ino` に書き出したもの。再ビルドは未確認。

## 3Dモデル

- [`models/Cap.stl`](models/Cap.stl)
- [`models/RhinoBike_Joint.stl`](models/RhinoBike_Joint.stl)
- [`models/RhinoBike_back.stl`](models/RhinoBike_back.stl)
- [`models/RhinoBike_berL.stl`](models/RhinoBike_berL.stl)
- [`models/RhinoBike_berR.stl`](models/RhinoBike_berR.stl)
- [`models/RhinoBike_berV3.stl`](models/RhinoBike_berV3.stl)
- [`models/RhinoBike_front.stl`](models/RhinoBike_front.stl)

## ギャラリー

<img src="images/01.jpg" width="420">
<img src="images/02.jpg" width="420">
<img src="images/03.jpg" width="420">
<img src="images/04.jpg" width="420">
<img src="images/05.jpg" width="420">

## BATONSシリーズ

[MK.1](https://github.com/Hinata-344/BATONS_MK.1_FOS) / [MK.2](https://github.com/Hinata-344/BATONS_MK.2) / [MK.3](https://github.com/Hinata-344/BATONS_MK.3_MAICR) / [MK.4](https://github.com/Hinata-344/BATONS_MK.4_QWPR) / [MK.5](https://github.com/Hinata-344/BATONS_MK.5_Tricycle) / [MK.6](https://github.com/Hinata-344/BATONS_MK.6_QuickBlast) / **MK.7** / [MK.8](https://github.com/Hinata-344/BATONS_MK.8_BigLion) / [MK.9](https://github.com/Hinata-344/BATONS_MK.9_TankGun) / [MK.10](https://github.com/Hinata-344/BATONS_MK.10_WildRush) / [MK.11](https://github.com/Hinata-344/BATONS_MK.11_Diablo) / [MK.12](https://github.com/Hinata-344/BATONS_MK.12_Advance) / [MK.13](https://github.com/Hinata-344/BATONS_MK.13_TinyCompanion) / [MK.14](https://github.com/Hinata-344/BATONS_MK.14_Tony2) / [MK.15](https://github.com/Hinata-344/BATONS_MK.15_RollingShell) / [MK.16](https://github.com/Hinata-344/BATONS_MK.16_SparkleChaser) / [MK.17](https://github.com/Hinata-344/BATONS_MK.17_Beak) / [MK.18](https://github.com/Hinata-344/BATONS_MK.18_Gobbler) / [MK.19](https://github.com/Hinata-344/BATONS_MK.19)
