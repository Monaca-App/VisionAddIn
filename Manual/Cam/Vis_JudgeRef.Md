# コマンドリファレンス：Vis_JudgeRef

👉 [← マクロスクリプト取扱説明書に戻る](../マクロスクリプト取扱説明書.Md)

## 概要

**Vis_JudgeRef** は、VisionAddIn 本体基盤（`VisionAnalysis.Core.dll` / `Monaca.Vision.Main.dll`）が提供する**基準画像比較による検査判定コマンド**です。[`Cam_CaptureRef`](./Cam_CaptureRef.Md) で取得した基準画像（または指定した基準 PNG ファイル）と、[`Cam_CaptureLive`](./Cam_CaptureLive.Md)（または [`Cam_Capture`](./Cam_Capture.Md)）で取得した最新ライブ映像を比較し、以下の 3 指標を同時評価して総合 `OK` / `NG` と詳細スコアを返却します。

1. **画素差分（`DiffRate%`・`MeanDiff`）**: ROI 内の対応ピクセル RGB 平均絶対差と不一致ピクセル率（%）
2. **明るさ／露出差（`ExpDelta`）**: ROI 内の平均輝度差（ライブ平均輝度 − 基準平均輝度）
3. **位置ズレ量（`Shift=(X,Y)/距離px`）**: 露出変化の影響を除去したゼロ平均 1 次元水平・垂直投影プロファイルの相互相関による X / Y シフト量（最大 ±48px 探索）

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, 050, Vis_JudgeRef, "REF_1", "ALL", "5", "20,10"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 説明 | 指定方法 / 有効な入力値 |
| :--- | :--- | :--- | :--- |
| 引数1 | `基準キー/PNGパス` | 比較元の基準画像キー（省略時は `"REF_1"`）または基準 PNG ファイルパス | 固定値または `$PARAMキー$` 動的置換対応 |
| 引数2 | `ROI 名` | 比較対象の ROI 名（省略または `"ALL"` の場合は画像全体を比較） | `Cam_SetROI` 登録済み ROI 名または `"ALL"` |
| 引数3 | `不一致率しきい値(%)` | 許容する画素不一致率の上限（%、省略時は `5.0`） | 数値（例: `"5"`, `"3.5"`） |
| 引数4 | `露出差,位置ズレpx` | 許容する露出差（輝度差）と位置ズレ距離（px）の上限（カンマ区切り、省略時は `"20,10"`） | `"20,10"` 形式（単一数値の場合は露出差上限のみ指定） |

* **結果セル戻り値**:
  * 良品（全指標が許容値以内）:  
    `OK: DiffRate=0.0%(<=5.0%), MeanDiff=0.0, ExpDelta=0.0(<=20.0), Shift=(0,0)/0.0px(<=10.0px)`
  * 不良品（いずれかの指標が許容値超過）:  
    `NG: DiffRate=18.5%(<=5.0%), MeanDiff=14.2, ExpDelta=+42.0(<=20.0), Shift=(20,0)/20.0px(<=10.0px)`

---

## 🔄 特殊置換規約・分岐規約の適用

* **動的置換（`$`）**: 全引数で `$PARAMキー$` 動的置換に対応します。
* **ジャンプ先指定（`#`）**: 非適用（戻り値の先頭 `"OK:"` / `"NG:"` に基づく分岐は `Judge` / `Excel_Judge` 等で実施します）。
* **カンマのエスケープ**: 引数 4（`"20,10"`）のようにカンマを含む場合は必ず二重引用符で囲んで記述します。

---

## 💡 動作例（正しい構文での記述例）

```csv
COMMAND, "Sample_JudgeRef", "RESULT"
,SEQUENCE, 010, Cam_Open, "http://127.0.0.1:18080/snapshot.png", "640x480", "Line1_Cam"
,SEQUENCE, 020, Cam_CaptureRef, "REF_1", ".\ref_master.png"
,SEQUENCE, 030, Cam_CaptureLive, "LIVE_1"
,SEQUENCE, 040, Vis_JudgeRef, "REF_1", "ALL", "5", "20,10"
,SEQUENCE, 050, Cam_PasteToCell, "G24:K34", "ANNOTATED", "FIT"
,SEQUENCE, 060, Cam_Close
,SEQUENCE, 070, Exit
```

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Engine as "シーケンス実行エンジン"
    participant Host as "VisionUnifiedAnalysisHost"

    Engine->>Host: Vis_JudgeRef(基準, ROI, 不一致率%, 露出/位置ズレ)
    Host->>Host: 基準画像・ライブ映像取得および ROI クリップ
    Host->>Host: 画素差分率・平均色差・平均輝度差(露出)を算出
    Host->>Host: ゼロ平均1D投影相互相関で位置ズレ(ShiftX, ShiftY)を推定
    alt 全指標が許容値以内
        Host-->>Engine: OK: DiffRate=... ExpDelta=... Shift=...
    else いずれかが許容値超過
        Host-->>Engine: NG: DiffRate=... ExpDelta=... Shift=...
    end
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **基準画像／ライブ映像未取得の防御**:
   - `Cam_CaptureRef` 未実行（かつ指定 PNG 不在）または `Cam_CaptureLive`／`Cam_Capture` 未実行時は、例外クラッシュせず `ERR:` を返却します。
2. **解像度差・ROI 境界クランプ**:
   - 基準画像とライブ映像のサイズが異なる場合でも共通領域内へ自動クリップして安全に比較します。

---

## 🧪 ユニットテスト仕様

* **テストランナー**: `Vision.Tests.exe`（`RunReferenceLiveJudgeTest`）
* **検証結果出力**: 標準出力へ `ALL_VISIONADDIN_TESTS_PASSED=11` を出力

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | 基準画像と同一の良品ライブ映像を比較 | `OK:`（`DiffRate=0.0%`, `ExpDelta=0.0`, `Shift=(0,0)`） | 良品一致時の正常判定検証 |
| **2** | 異常系 | 明るさを +55 変化させた露出異常ライブ映像を比較 | `NG:`（露出差超過を検出） | 露出異常検出の検証 |
| **3** | 異常系 | X 方向へ +20px ずらしたライブ映像を保存済み PNG と比較 | `NG:` かつ `Shift=(20,0)` を検出 | 位置ズレ推定および PNG 基準直接指定の検証 |
