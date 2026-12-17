# サンプルガイド：Vision_MultiCam_Sync_Sample

> **生成AI**: Antigravity (Gemini 4 Carbon (Medium))

## 1. 概要・同梱ファイル一覧および参照ドキュメント

本サンプルは、VisionAddIn の次期改善項目 **V-3（マルチカメラ同期撮像・統合合否支援：`V1`〜`V10` 連携）** を体験・検証するためのサンプルセットです。上面カメラ（`V1` / `CamTop.xml`）と側面カメラ（`V2` / `CamSide.xml`）を `--profile=` 指定で並列運用し、全カメラ同期撮像・基準比較判定・NG ROI ズーム貼付を実行できます。

### 同梱ファイル
* `Vision_MultiCam_Sync_Sample.csv`: マルチカメラ上面・側面 2 視点サンプルスクリプト（Shift-JIS / CRLF）
* `Vision_MultiCam_Sync_Sample.xlsx`: Excel シーケンス実行用サンプルブック
* `Vision_MultiCam_Sync_Sample_prompt.md`: 本ガイド兼 AI 自動生成指示書（UTF-8 BOM / CRLF）
* `CamTop.xml`: 上面カメラ（`V1`・ポート `18080`）用プロファイル XML（UTF-8 BOM / CRLF）
* `CamSide.xml`: 側面カメラ（`V2`・ポート `18081`）用プロファイル XML（UTF-8 BOM / CRLF）

### 参照ドキュメント
* 最優先参照: `Manual/Apr/VisionAddIn/マクロスクリプト取扱説明書.Md`
* 個別コマンドリファレンス: `Manual/Apr/VisionAddIn/Cam/Cam_Open.Md`, `Manual/Apr/VisionAddIn/Cam/Cam_PasteToCell.Md`
* 規約マスター: `Apr/rule/サンプル生成規約.md`

## 2. システム絶対制約（全製品共通）

* 表記言語は日本語標準とし、`.csv` は **Shift-JIS（CP932・BOM なし）＋ CRLF**、`.md` / `.xml` は **UTF-8 with BOM ＋ CRLF** で保存すること。
* `PARAM` 6 大鉄則、`PARAM` 行と `SEQUENCE` 行の空行 1 行区切り、独立行コメント原則、正式コマンド名（`Cam_*` / `Vis_*`）を厳守すること。
* ローカル絶対パスを禁止し、プロファイル XML は `Desktop\Monaca\Vision\` へコピーして `--profile=CamTop` / `--profile=CamSide` で指定すること。

## 3. 対象仕様および入力ソース・接続条件定義

* **V1（上面カメラ）**: `CamTop.xml`（`http://127.0.0.1:18080/snapshot.png`、`640x480`、`ROI_TOP`）
* **V2（側面カメラ）**: `CamSide.xml`（`http://127.0.0.1:18081/snapshot.png`、`640x480`、`ROI_SIDE`）

## 4. 実装すべき `COMMAND` ブロックと設計仕様

* **`Vision_MultiCam_Sync_Sample`**（`RESULT` 返却）:
  * `PARAM`: `TOP_SRC`（Text、初期値 `http://127.0.0.1:18080/snapshot.png`）、`SIDE_SRC`（Text、初期値 `http://127.0.0.1:18081/snapshot.png`）
  * Excel 統合シートでは Vision リボンの **`[シーケンス配置]`** ボタンから **「かんたん検査シート作成ウィザード」** を開き、**「マルチカメラ並列（V1＋V2 統合合否）」** にチェックを入れることで、`V1:` / `V2:` 同期ステップが一括生成されます。

## 5. 実機レス実行・再現手順

1. 同梱の `CamTop.xml` と `CamSide.xml` を `Desktop\Monaca\Vision\` フォルダへコピーします。
2. `VisionEmulator` でポート `18080`（上面）と `18081`（側面）の 2 チャネル配信を開始します。
3. Excel の Vision リボンから **`[シーケンス配置]`** をクリックして **「かんたん検査シート作成ウィザード」** を開き、**「マルチカメラ並列（V1＋V2 統合合否）」** にチェックを入れて `V1=CamTop`, `V2=CamSide` でシートを自動生成します。
4. シート上の `[Start]` を実行し、2 台のカメラが順次同期撮像・判定され、NG 時は該当カメラの `ZOOM_NG` 拡大画像がセルへ貼付されることを確認します。

## 6. 出力チェックリスト・検証要件

* `.csv` が Shift-JIS（BOM なし）＋ CRLF、`_prompt.md` および `CamTop.xml` / `CamSide.xml` が UTF-8 BOM ＋ CRLF であること。
* `CamTop.xml` / `CamSide.xml` が XML パースエラー 0 件で `VisionCameraProfileStore` と完全互換であること。