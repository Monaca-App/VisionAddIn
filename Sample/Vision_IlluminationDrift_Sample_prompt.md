# サンプルガイド：Vision_IlluminationDrift_Sample

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

## 1. 概要・同梱ファイル一覧および参照ドキュメント

本サンプルは、VisionAddIn の次期改善項目 **V-4（照明・露出ドリフト監視：経時劣化アラート）** を実機カメラなしで再現・確認するためのサンプルセットです。輝度を段階的に低下させたテスト画像 5 枚（100% → 95% → 88% → 78% → 65%）を連続検査することで、規定ドリフト閾値（既定 ±15%）を超過したタイミングで「照明劣化・レンズ汚れの可能性」警告が発報される動作を確認できます。

### 同梱ファイル
* `Vision_IlluminationDrift_Sample.csv`: 照明ドリフト検証用 Vision マクロスクリプト（Shift-JIS / CRLF）
* `Vision_IlluminationDrift_Sample.xlsx`: Excel シーケンス実行用サンプルブック
* `Vision_IlluminationDrift_Sample_prompt.md`: 本ガイド兼 AI 自動生成指示書（UTF-8 BOM / CRLF）
* `TestImages_AllExtensions/`: 輝度段階変化テスト画像 5 枚（`01_luma_100pct.png`〜`05_luma_65pct.png`）

### 参照ドキュメント
* 最優先参照: `Manual/Apr/VisionAddIn/マクロスクリプト取扱説明書.Md`
* 個別コマンドリファレンス: `Manual/Apr/VisionAddIn/Cam/Cam_Open.Md`, `Manual/Apr/VisionAddIn/Cam/Vis_JudgeRef.Md`
* 規約マスター: `Apr/rule/サンプル生成規約.md`

## 2. システム絶対制約（全製品共通）

* 表記言語は日本語標準とし、`.csv` は **Shift-JIS（CP932・BOM なし）＋ CRLF**、`.md` は **UTF-8 with BOM ＋ CRLF** で保存すること。
* `PARAM` 6 大鉄則、`PARAM` 行と `SEQUENCE` 行の空行 1 行区切り、独立行コメント原則、正式コマンド名（`Cam_*` / `Vis_*`）を厳守すること。
* ローカル絶対パスを禁止し、`FILE:.\TestImages_AllExtensions` 等の相対パスを使用すること。

## 3. 対象仕様および入力ソース・接続条件定義

* **入力ソース**: `FILE:.\TestImages_AllExtensions`（解像度 `320x240`、PNG 5 枚）
* **ROI 定義**: `ROI_WORK`（正規化座標 `0.20,0.20,0.60,0.60`）
* **ドリフト監視既定値**: 良品基準輝度（Y）・コントラスト（σ）からの許容変化率 ±15.0%

## 4. 実装すべき `COMMAND` ブロックと設計仕様

* **`Vision_IlluminationDrift_Sample`**（`RESULT` 返却）:
  * `PARAM`: `IMG_SRC`（Text、初期値 `FILE:.\TestImages_AllExtensions`）、`EXP_DELTA`（Number、初期値 `20`）
  * `SEQUENCE`: `Cam_Open` → `Cam_SetROI` → `Cam_CaptureRef` → `Cam_CaptureLive` → `Vis_JudgeRef` → `Cam_PasteToCell` → `Cam_Close` → `Exit`

## 5. 実機レス実行・再現手順

1. `Vision.exe`（または Excel アドインの Vision メイン画面）を起動し、「開く」ボタンから同梱の `TestImages_AllExtensions` フォルダを選択します。
2. 1 枚目（`01_luma_100pct.png`）が自動撮像され、照明ドリフト監視の良品基準輝度（Y）が自動登録されます。
3. 「ライブ開始」または「単発撮像」で 2 枚目（95%）→ 3 枚目（88%）と進めると、±15% 以内のため正常表示が続きます。
4. 4 枚目（78%：-22%）および 5 枚目（65%：-35%）へ進むと、バナー・メトリクスに **「照明劣化・レンズ汚れの可能性」** アラートが発報され、ステータスバーへ `Drift Y:-22.0%` 等が表示されることを確認します。
5. 照明清掃やカメラ交換後は、メニュー **「検査」→「照明ドリフト基準（現在フレーム）を再設定(&B)」** から基準値を更新できます。

## 6. 出力チェックリスト・検証要件

* `.csv` が Shift-JIS（BOM なし）＋ CRLF、`_prompt.md` が UTF-8 BOM ＋ CRLF であること。
* `TestImages_AllExtensions/` に 5 枚の段階変化画像が実在し、±15% 超過時に劣化アラートが発報されること。