# サンプルガイド：Vision_Line1_Inspection

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

## 概要
`VisionAddIn` および `Monaca Vision` コンソール向けの検査工程・外観自動化サンプルです。`VisionEmulator`（仮想カメラ HTTP 配信）または同梱の `TestImages/` を使用することで、実機カメラなしで **基準画像取得（`Cam_CaptureRef`）→ ライブ映像取得（`Cam_CaptureLive`）→ 基準比較検査判定（`Vis_JudgeRef`）→ LED 色判定・バーコード読取・アノテーション画像貼付** を一気通貫で検証できます。

## 同梱ファイル
* `Vision_Line1_Inspection_Sample.xlsx`: Excel シーケンス実行サンプルブック（「使い方」「Line1Inspect」シート、コマンド列は `V1:` プレフィックス付き）
* `Vision_Line1_Inspection.csv`: 外観検査シーケンス定義（`Cam_CaptureRef` / `Cam_CaptureLive` / `Vis_JudgeRef` / `Vis_CheckColor`（第 3 引数: 最小占有率(%) `15`、第 4 引数: 最小ピクセル数 `MinPx=50`）/ `Vis_ReadBarcode`（`ROI_LED1`, `QR`）対応）
* `Vision_Line1_Inspection.vemu.xml`: `VisionEmulator` 読込用回帰パック定義
* `TestImages/`: テスト画像 4 枚＋サイドカーテキスト（`03_7seg_1234.7seg.txt`、`04_barcode_lot.barcode.txt`）

## 実行手順
1. `Vision_Line1_Inspection_Sample.xlsx` を開き、「使い方」シートの `[VisionEmulator 起動]` と `[Vision 起動]` をクリックします。
2. 「Line1Inspect」シートへ切り替え、まずは `VisionEmulator` 側が正常（異常なし）の状態で **`V1:Cam_Open` → `V1:Cam_CaptureRef`（基準画像取得）** を実行します（メモリ保持＋ `.\ref_master.png` 保存）。
3. 次に **`V1:Cam_CaptureLive`（ライブ映像取得）→ `V1:Vis_JudgeRef`（検査判定）→ `V1:Vis_CheckColor`（LED 色判定）** を実行すると、良品一致時は `OK: DiffRate=0.0%...` が返ります。CSV シーケンスでは続けて `Vis_ReadBarcode`（バーコード読取）と `Cam_PasteToCell`（アノテーション画像貼付）を実行します。
4. `VisionEmulator` の「光学異常・欠陥注入」タブで「露出ドリフト」や「位置ズレ・回転」「欠陥重畳」を周期発生／ランダム発生に設定してから再度 `V1:Cam_CaptureLive` → `V1:Vis_JudgeRef`（または `[Start]`）を実行すると、`NG: DiffRate=... ExpDelta=... Shift=...` として異常が検出されることを確認できます。

## 参照ドキュメント・準拠規格

* **最優先参照**: Manual/Apr/VisionAddIn/マクロスクリプト取扱説明書.Md
* **個別コマンドリファレンス**: Manual/Apr/VisionAddIn/{Cam,Read,Inspect,AI}/*.Md
* **規約マスター**: Apr/rule/サンプル生成規約.md

## システム絶対制約（全製品共通）

* 日本語標準、.csv は **Shift-JIS（CP932・BOM なし）＋ CRLF**、.md / .xml は **UTF-8 with BOM ＋ CRLF** で保存すること。
* PARAM 6 大鉄則、PARAM 行と SEQUENCE 行の **空行 1 行区切り**、独立行コメント原則、正式コマンド名（Cam_* / Vis_*）厳守、相対パス（FILE:.\TestImages, .\models\*.onnx 等）厳守。

## 対象仕様および入力ソース・COMMAND 設計仕様

* **入力ソース・画像前提**: VisionEmulator（Vision_Line1_Inspection.vemu.xml、127.0.0.1:18080）または同梱 TestImages/（良品・不良品画像および必要に応じサイドカーテキスト／ONNX モデル）を使用。
* **主要スクリプト**: Vision_Line1_Inspection.csv（基準比較・色判定・読取・計測・AI 推論・セル貼付フロー）。

## 出力チェックリスト・検証要件

* SeqAnalyzer check エラー 0 件、.csv Shift-JIS+CRLF、.vemu.xml XML パースエラー 0 件、RelativeImagePath 実在確認、実機カメラなしでの正常系・異常注入系再現合格を確認すること。
