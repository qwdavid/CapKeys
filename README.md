# CapKeys

静電容量タッチ方式のピアノ鍵盤基板の設計データ（KiCad）。
RP2040 を中心に、タッチセンサ MPR121 で鍵盤へのタッチを検出する。

## 仕様

- 鍵盤：静電容量タッチ 21鍵 ＋ ピッチベンド（各鍵に LED）
- タッチ検出：MPR121QR2 ×4（I2C 接続）
- MCU：RP2040
- フラッシュ：W25Q128JVS（128Mbit）
- 接続：USB Type-C（USB 2.0）
- 電源：USB バスパワーから AMS1117-3.3 で 3.3V を生成

## ファイル構成

- `CapKeys.kicad_sch` — 回路図
- `CapKeys.kicad_pcb` — 基板レイアウト
- `CapKeys.kicad_pro` — KiCad プロジェクト
- `Lib/` — 自作シンボル・フットプリント・3D モデル（piano_keys、pitch_bend、MPR121QR2 など）
- `production/` — 製造用データ（`CapKeys.zip`：ガーバー等、`netlist.ipc`）
- `fabrication-toolkit-options.json` — Fabrication Toolkit の設定

## 開き方

KiCad で `CapKeys.kicad_pro` を開く。

## 備考

- このリポジトリはハードウェアの設計データのみで、ファームウェアは含まれていない。
