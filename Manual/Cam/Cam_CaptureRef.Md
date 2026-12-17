# コマンドリファレンス：Cam_CaptureRef

👉 [← マクロスクリプト取扱説明書に戻る](../マクロスクリプト取扱説明書.Md)

## 概要

**Cam_CaptureRef** は、VisionAddIn 本体基盤（`VisionAnalysis.Core.dll` / `Monaca.Vision.Main.dll`）が提供する**基準画像取得コマンド**です。オープン中のカメラ（またはテスト画像フォルダ）から良品基準画像を 1 フレーム撮像してメモリ上へ保持し、必要に応じて PNG ファイルへ保存します。また、保存済み PNG ファイルを読み込んで基準画像として登録することもできます。

> 💡 **補足**  
> 取得した基準画像は後続の [`Vis_JudgeRef`](./Vis_JudgeRef.Md)（検査判定コマンド）から基準キー（既定: `REF_1`）または保存した PNG パスで参照できます。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, 030, Cam_CaptureRef, "REF_1", ".\ref_master.png"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 説明 | 指定方法 / 有効な入力値 |
| :--- | :--- | :--- | :--- |
| 引数1 | `基準キー` | メモリ上に保持する基準画像の識別キー（任意、省略時は `"REF_1"`） | 固定値または `$PARAMキー$` 動的置換対応 |
| 引数2 | `保存/読込 PNG パス` | 保存先または読込元の PNG ファイルパス（任意）。カメラ接続時は撮像後に指定パスへ PNG 保存、カメラ未接続時または `LOAD:<パス>` 指定時は既存 PNG を読込 | 相対パス（Excel ブックフォルダ基準）または絶対パス |

* **結果セル戻り値**:
  * カメラ撮像（メモリのみ）: `REF_CAPTURED: <基準キー> (<幅>x<高さ>)`
  * カメラ撮像＋PNG 保存: `REF_CAPTURED: <基準キー> (<幅>x<高さ>, <保存パス>)`
  * PNG 読込: `REF_LOADED: <基準キー> (<幅>x<高さ>, <読込パス>)`

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 全引数で `$PARAMキー$` 動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用（合否分岐は後続の `Judge` / `Excel_Judge` 等で実施します）。
* **共通コマンド指定（`@`）**: 非適用（アドイン専用コマンドとして直接呼び出します）。
* **カンマのエスケープ**: 引数文字列にカンマを含む場合は二重引用符で囲みます。

---

## 💡 動作例（正しい構文での記述例）

```csv
COMMAND, "Sample_RefJudge", "RESULT"
,SEQUENCE, 010, Cam_Open, "http://127.0.0.1:18080/snapshot.png", "640x480", "Line1_Cam"
,SEQUENCE, 020, Cam_CaptureRef, "REF_1", ".\ref_master.png"
,SEQUENCE, 030, Cam_CaptureLive, "LIVE_1"
,SEQUENCE, 040, Vis_JudgeRef, "REF_1", "ALL", "5", "20,10"
,SEQUENCE, 050, Cam_Close
,SEQUENCE, 060, Exit
```

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Engine as "シーケンス実行エンジン"
    participant Host as "VisionUnifiedAnalysisHost"
    participant Cam as "カメラ / PNG ファイル"

    Engine->>Host: Cam_CaptureRef(基準キー, PNGパス)
    alt LOAD: 指定または未接続かつ PNG 実在
        Host->>Cam: PNG ファイル読込
        Cam-->>Host: Bitmap
        Host->>Host: _referenceFrames[基準キー] へ登録
        Host-->>Engine: REF_LOADED
    else カメラオープン中
        Host->>Cam: 1 フレーム撮像
        Cam-->>Host: VisionFrame
        Host->>Host: _referenceFrames[基準キー]・プレビュー更新
        opt PNG パス指定あり
            Host->>Cam: PNG ファイル保存
        end
        Host-->>Engine: REF_CAPTURED
    end
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **カメラ未接続かつ読込 PNG 未存在**:
   - カメラソースが未オープンで有効な PNG ファイルも存在しない場合、例外クラッシュさせずエラー応答を返却します。
2. **GDI+ リソース解放**:
   - 同一基準キーへ再登録する際は既存の `Bitmap` を即時 `Dispose()` し、ホスト終了時にも全基準画像を解放します。

---

## 🧪 ユニットテスト仕様

* **テストランナー**: `Vision.Tests.exe`（`RunReferenceLiveJudgeTest`）
* **検証結果出力**: 標準出力へ `ALL_VISIONADDIN_TESTS_PASSED=11` を出力

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | オープン中ソースから `Cam_CaptureRef("REF_A", savedRef)` を実行 | `REF_CAPTURED:` を返却し、`savedRef` に PNG ファイルが生成される | 基準画像の撮像・メモリ保持・PNG 保存の検証 |
| **2** | 正常系 | 生成済み PNG パスを後続の `Vis_JudgeRef` へ直接指定 | 基準 PNG が読み込まれて正常に比較判定される | 永続化 PNG からの基準画像参照の検証 |
