# サンプルガイド：Vision_RoiZoomReport_Sample

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

## 1. 概要・同梱ファイル一覧および参照ドキュメント

本サンプルは、VisionAddIn の次期改善項目 **V-2（ROI 周辺ズーム貼付オプション：`Cam_PasteToCell` の `CROP_ROI` / `ZOOM_NG` 拡張）** を体験・検証するためのサンプルセットです。全体アノテーション画像（`ANNOTATED`）と NG 判定 ROI 周辺を余白 25% 付きで自動拡大クロップした画像（`ZOOM_NG` / `CROP_ROI`）を Excel 成績書へ並べて貼付できます。

### 同梱ファイル
* `Vision_RoiZoomReport_Sample.csv`: 全体＋ROI ズーム並置貼付 Vision マクロスクリプト（Shift-JIS / CRLF）
* `Vision_RoiZoomReport_Sample.xlsx`: Excel シーケンス実行用サンプルブック
* `Vision_RoiZoomReport_Sample_prompt.md`: 本ガイド兼 AI 自動生成指示書（UTF-8 BOM / CRLF）
* `TestImages_AllExtensions/`: 良品基準画像（`01_ok_full.png`）および傷・LED 異常入り不良品画像（`02_ng_scratch.png`）

### 参照ドキュメント
* 最優先参照: `Manual/Apr/VisionAddIn/マクロスクリプト取扱説明書.Md`
* 個別コマンドリファレンス: `Manual/Apr/VisionAddIn/Cam/Cam_PasteToCell.Md`, `Manual/Apr/VisionAddIn/Cam/Vis_JudgeRef.Md`
* 規約マスター: `Apr/rule/サンプル生成規約.md`

## 2. システム絶対制約（全製品共通）

* 表記言語は日本語標準とし、`.csv` は **Shift-JIS（CP932・BOM なし）＋ CRLF**、`.md` は **UTF-8 with BOM ＋ CRLF** で保存すること。
* `PARAM` 6 大鉄則、`PARAM` 行と `SEQUENCE` 行の空行 1 行区切り、独立行コメント原則、正式コマンド名（`Cam_*` / `Vis_*`）を厳守すること。
* ローカル絶対パスを禁止し、`FILE:.\TestImages_AllExtensions` 等の相対パスを使用すること。

## 3. 対象仕様および入力ソース・接続条件定義

* **入力ソース**: `FILE:.\TestImages_AllExtensions`（解像度 `640x480`、PNG 2 枚）
* **ROI 定義**: `ROI_DEFECT`（正規化座標 `0.35,0.30,0.30,0.35`）
* **貼付モード**: 全体貼付 `G10:J20`（`ANNOTATED` / `FIT`）、拡大貼付 `K10:N20`（`ZOOM_NG` または `CROP_ROI` / `FIT`）

## 4. 実装すべき `COMMAND` ブロックと設計仕様

* **`Vision_RoiZoomReport_Sample`**（`RESULT` 返却）:
  * `PARAM`: `IMG_SRC`（Text、初期値 `FILE:.\TestImages_AllExtensions`）、`ZOOM_MODE`（List、初期値 `ZOOM_NG`、選択肢 `CROP_ROI`）
  * `SEQUENCE`: `Cam_Open` → `Cam_SetROI` → `Cam_CaptureRef` → `Cam_CaptureLive` → `Vis_JudgeRef` → `Cam_PasteToCell(ANNOTATED)` → `Cam_PasteToCell($ZOOM_MODE$)` → `Cam_Close` → `Exit`

## 5. 実機レス実行・再現手順

1. Excel で新規ブックを開き、Vision リボンから Vision メイン画面を起動して `Vision_RoiZoomReport_Sample.csv` を読み込みます。
2. コマンド `Vision_RoiZoomReport_Sample` を実行すると、1 枚目の `01_ok_full.png` が基準登録され、2 枚目の `02_ng_scratch.png` がライブ判定されて `ROI_DEFECT` が NG 検出されます。
3. セル範囲 `G10:J20` へ全体画像、`K10:N20` へ NG 箇所（`ROI_DEFECT`＋周囲 25% マージン）の拡大クロップ画像が自動貼付されることを確認します。

## 6. 出力チェックリスト・検証要件

* `.csv` が Shift-JIS（BOM なし）＋ CRLF、`_prompt.md` が UTF-8 BOM ＋ CRLF であること。
* `Cam_PasteToCell` の `CROP_ROI` および `ZOOM_NG` モードで ROI 周囲 25% マージン付きクロップ画像が正常生成されること。