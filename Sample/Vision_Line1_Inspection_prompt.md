# サンプルガイド：Vision_Line1_Inspection（全 7 拡張＋本体標準 一気通貫テスト）

> **生成AI**: Antigravity (Gemini 4 Neon (Medium))

## 概要
`VisionAddIn` および `Monaca Vision` コンソール向けの **全 7 拡張アドオン＋本体標準 一気通貫検査サンプル** です。同梱の **`TestImages_AllExtensions/`**（1280×720 統合テストボード：良品 `00_AllExt_01_Master_OK.png` ＆ 不良品 `00_AllExt_02_Defect_NG.png`）を使用することで、実機カメラや外部エミュレータなしで **基準比較（`Vis_JudgeRef`）＋全 7 拡張（Color / 7Seg / Measure / Barcode / OCR / Inspect / AI）＋アノテーション画像貼付** を 1 シートで検証できます。

## 同梱ファイル
* `Vision_Line1_Inspection_Sample.xlsx`: Excel シーケンス実行サンプルブック（「使い方」「Line1Inspect」シート、全 20 ステップ、`V1:` プレフィックス付き）
* `Vision_Line1_Inspection.csv`: 全 7 拡張＋本体標準の一気通貫シーケンス定義（`Cam_Open` / `Cam_SetROI`×7 / `Cam_CaptureRef` / `Cam_CaptureLive` / `Vis_JudgeRef` / `Vis_CheckColor` / `Vis_Read7Seg` / `Vis_MeasureDim` / `Vis_ReadBarcode` / `Vis_Ocr` / `Vis_DiffCheck` / `Vis_OnnxInfer` / `Cam_PasteToCell` / `Cam_Close`）
* `Vision_Line1_Inspection.vemu.xml`: `VisionEmulator` 読込用回帰パック定義（HTTP 配信連携時用）
* `TestImages_AllExtensions/`: 1280×720 統合テストボード（OK / NG）＋拡張別単体画像（計 18 枚＋サイドカー＋ROI 座標 `README.md`）

## 実行手順
1. `Vision_Line1_Inspection_Sample.xlsx` を開き、保護ビューやコンテンツ有効化の黄色バーが出た場合は有効化します。
2. 「使い方」シートの `[Vision 起動]` をクリックすると、`Vision_Line1_Inspection.csv` を自動読込した状態で `Vision` コンソールが開きます（実機カメラ・エミュレータ不要）。
3. 「Line1Inspect」シートへ切り替え、上部の **`[Start]`** をクリックすると、1 フレーム目の良品統合ボード（`00_AllExt_01_Master_OK.png`）に対して全 7 拡張＋基準比較が連続実行され、結果セル（F 列）へ `OK` 結果が返り、`G46:K56` へアノテーション付き画像が自動貼付されます。
4. 不良品検知を確認したい場合は、`Cam_Open` 後に `Cam_CaptureLive` を 2 回実行して 2 フレーム目（`00_AllExt_02_Defect_NG.png`）を取り込んだ状態で各判定行の `[実行]` を押すと、Color / Inspect / AI / `Vis_JudgeRef` で `NG`、7Seg で `88.88`、Measure で `WIDTH=8.050mm` が検出されることを確認できます。

## 参照ドキュメント・準拠規格

* **最優先参照**: Manual/Apr/VisionAddIn/マクロスクリプト取扱説明書.Md
* **操作手順書**: Manual/Apr/VisionAddIn/操作手順書.Md
* **個別コマンドリファレンス**: Manual/Apr/VisionAddIn/{Cam,Read,Inspect,AI}/*.Md
* **規約マスター**: Apr/rule/サンプル生成規約.md

## システム絶対制約（全製品共通）

* 日本語標準、.csv は **Shift-JIS（CP932・BOM なし）＋ CRLF**、.md / .xml は **UTF-8 with BOM ＋ CRLF** で保存すること。
* PARAM 6 大鉄則、PARAM 行と SEQUENCE 行の **空行 1 行区切り**、独立行コメント原則、正式コマンド名（Cam_* / Vis_*）厳守、相対パス（`FILE:.\TestImages_AllExtensions` 等）厳守。

## 対象仕様および入力ソース・COMMAND 設計仕様

* **入力ソース・画像前提**: 同梱 `TestImages_AllExtensions/`（`FILE:.\TestImages_AllExtensions`, 1280×720）を既定とし、必要に応じて `VisionEmulator`（`http://127.0.0.1:18080/snapshot.png`）や実機カメラへ切替可能。
* **主要スクリプト**: `Vision_Line1_Inspection.csv`（基準比較・Color・7Seg・Measure・Barcode・OCR・Inspect・AI 推論・セル貼付フロー）。

## 出力チェックリスト・検証要件

* `SeqAnalyzer check` エラー 0 件、`.csv` Shift-JIS+CRLF、`.md` UTF-8 with BOM+CRLF、`Verify-SampleGateB.ps1` `OK`（`WARN=0, NG=0`）、実機カメラなしでの正常系・異常系再現合格を確認すること。
