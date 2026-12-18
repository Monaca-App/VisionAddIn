# サンプルガイド：Vision_NgReplay_Tuning_Sample

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

## 1. 概要・同梱ファイル一覧および参照ドキュメント

本サンプルは、VisionAddIn の次期改善項目 **V-1（NG 画像フォルダ一括リプレイ ＆ しきい値シミュレーション）** を実機カメラなしで即座に体験・検証するためのサンプルセットです。OK 10 枚・NG 10 枚の混在画像フォルダを一括読込し、しきい値スライダー調整による見逃し（FN）／過検出（FP）件数の即時再計算と推奨しきい値探索を確認できます。

### 同梱ファイル
* `Vision_NgReplay_Tuning_Sample.csv`: 基準比較検証用 Vision マクロスクリプト（Shift-JIS / CRLF）
* `Vision_NgReplay_Tuning_Sample.xlsx`: Excel シーケンス実行用サンプルブック
* `Vision_NgReplay_Tuning_Sample_prompt.md`: 本ガイド兼 AI 自動生成指示書（UTF-8 BOM / CRLF）
* `TestImages_AllExtensions/`: OK 10 枚（`01_ok.png`〜`10_ok.png`）・NG 10 枚（`11_ng.png`〜`20_ng.png`）の合成テスト画像群

### 参照ドキュメント
* 最優先参照: `Manual/Apr/VisionAddIn/マクロスクリプト取扱説明書.Md`
* 個別コマンドリファレンス: `Manual/Apr/VisionAddIn/Cam/Cam_Open.Md`, `Manual/Apr/VisionAddIn/Cam/Vis_JudgeRef.Md`
* 規約マスター: `Apr/rule/サンプル生成規約.md`

## 2. システム絶対制約（全製品共通）

* 表記言語は日本語標準とし、`.csv` は **Shift-JIS（CP932・BOM なし）＋ CRLF**、`.md` / `.xml` は **UTF-8 with BOM ＋ CRLF** で保存すること。
* `PARAM` 6 大鉄則（データ型 6 種限定・表示名／初期値必須）、`PARAM` 行と `SEQUENCE` 行の **空行 1 行区切り**、独立行コメント原則、正式コマンド名（`Cam_*` / `Vis_*`）を厳守すること。
* ローカル絶対パスおよび機密情報の記載を禁止し、`FILE:.\TestImages_AllExtensions` 等の相対パスのみを使用すること。

## 3. 対象仕様および入力ソース・接続条件定義

* **入力ソース**: `FILE:.\TestImages_AllExtensions`（解像度 `320x240`、PNG 20 枚）
* **ROI 定義**: `ROI_LED`（正規化座標 `0.20,0.20,0.60,0.60`）
* **ラベル推定規約**: ファイル名に `_ok` を含む画像を正解 OK、`_ng` を含む画像を正解 NG として自動分類する。

## 4. 実装すべき `COMMAND` ブロックと設計仕様

* **`Vision_NgReplay_Tuning_Sample`**（`RESULT` 返却）:
  * `PARAM`: `IMG_SRC`（Text、初期値 `FILE:.\TestImages_AllExtensions`）、`DIFF_TH`（Number、初期値 `10`）
  * `SEQUENCE`: `Cam_Open` → `Cam_SetROI` → `Cam_CaptureRef` → `Cam_CaptureLive` → `Vis_JudgeRef` → `Cam_PasteToCell` → `Cam_Close` → `Exit`

## 5. 実機レス実行・再現手順

1. `Vision.exe`（または Excel アドインから Vision メイン画面）を起動します。
2. メニューの **「検査」→「NG 画像フォルダ一括リプレイ ＆ しきい値シミュレーション(&N)...」** を開きます。
3. 「参照...」ボタンから同梱の `TestImages_AllExtensions` フォルダを選択し、「一括リプレイ解析」をクリックします。
4. しきい値スライダーを左右に動かすと、見逃し（FN）・過検出（FP）・一致率（%）が即座に再計算され、一覧と選択画像プレビューがリアルタイム更新されることを確認します。
5. 「推奨しきい値探索」ボタンを押すと、FN=0 かつ FP 最小となる最適しきい値が自動設定されます。

## 6. 出力チェックリスト・検証要件

* `.csv` が Shift-JIS（BOM なし）＋ CRLF、`_prompt.md` が UTF-8 BOM ＋ CRLF であること。
* `TestImages_AllExtensions/` に OK 10 枚・NG 10 枚が実在し、`VisionNgReplayDialog` で FN=0 / FP=0 を達成できること。