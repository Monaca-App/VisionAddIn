# コマンドリファレンス：Cam_CaptureLive

👉 [← マクロスクリプト取扱説明書に戻る](../マクロスクリプト取扱説明書.Md)

## 概要

**Cam_CaptureLive** は、VisionAddIn 本体基盤（`VisionAnalysis.Core.dll` / `Monaca.Vision.Main.dll`）が提供する**ライブ映像取得コマンド**です。オープン中のカメラ（HTTP / MJPEG / `VisionEmulator` / テスト画像フォルダ）から現在の最新ライブ映像を 1 フレーム撮像し、検査対象フレームとして内部バッファと `Vision` プレビュー・ROI 判定表示へ反映します。

> 💡 **補足**  
> 本コマンドで取得したライブ映像は、後続の [`Vis_JudgeRef`](./Vis_JudgeRef.Md)（基準画像比較判定）、[`Vis_CheckColor`](../Inspect/Color/Vis_CheckColor.Md)、[`Cam_PasteToCell`](./Cam_PasteToCell.Md) 等の解析・貼付対象になります。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, 040, Cam_CaptureLive, "LIVE_1"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 説明 | 指定方法 / 有効な入力値 |
| :--- | :--- | :--- | :--- |
| 引数1 | `ライブフレーム名` | 撮像フレームの識別キー（任意、省略時は `"LIVE_1"`） | 固定値または `$PARAMキー$` 動的置換対応 |

* **結果セル戻り値**: `LIVE_CAPTURED: <ライブフレーム名> (<幅>x<高さ>)`

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 引数内で `$PARAMキー$` 動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用。
* **共通コマンド指定（`@`）**: 非適用（アドイン専用コマンドとして直接呼び出します）。

---

## 💡 動作例（正しい構文での記述例）

```csv
COMMAND, "Sample_LiveCapture", "RESULT"
,SEQUENCE, 010, Cam_Open, "http://127.0.0.1:18080/snapshot.png", "640x480", "Line1_Cam"
,SEQUENCE, 020, Cam_CaptureRef, "REF_1"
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
    participant Cam as "オープン中カメラソース"
    participant UI as "VisionMainForm"

    Engine->>Host: Cam_CaptureLive(ライブフレーム名)
    Host->>Cam: CaptureFrameAsync()
    alt 取得成功
        Cam-->>Host: VisionFrame
        Host->>UI: プレビュー画像・総合判定・ROI 結果更新
        Host-->>Engine: LIVE_CAPTURED: LIVE_1 (640x480)
    else 未接続・通信断
        Cam-->>Host: 例外 / 未オープン
        Host-->>Engine: ERR: カメラ未接続または取得失敗
    end
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **カメラ未オープン・通信断時の即時エラー返却**:
   - `Cam_Open` 未実行または `VisionEmulator`／カメラの切断時は擬似画像へフォールバックせず、`ERR:` 応答を返却します。

---

## 🧪 ユニットテスト仕様

* **テストランナー**: `Vision.Tests.exe`（`RunReferenceLiveJudgeTest`）
* **検証結果出力**: 標準出力へ `ALL_VISIONADDIN_TESTS_PASSED=11` を出力

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | オープン中ソースから `Cam_CaptureLive("L1")` を実行 | `LIVE_CAPTURED: L1 (200x120)` を返却し最新フレームを更新 | ライブ映像 1 フレーム取得・バッファ更新の検証 |
