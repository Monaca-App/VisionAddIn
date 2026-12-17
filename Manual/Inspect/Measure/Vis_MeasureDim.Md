# コマンドリファレンス：Vis_MeasureDim

👉 [← Measure アドイン取扱説明書に戻る](./Measure取扱説明書.Md) ／ [← マクロスクリプト取扱説明書に戻る](../../マクロスクリプト取扱説明書.Md)

## 概要

**Vis_MeasureDim** は、 **VisionAddIn_Measure** （`VisionAnalysis.Measure.dll`）が提供する外観検査・読取コマンドです。エッジ・輪郭解析により実寸の幅・高さ・面積・傾き角度を計測して数値返却します。

> 💡 **補足**  
> 本コマンドは実機カメラ入力およびオフラインテスト画像フォルダ（`FILE:<dir>`）の両入力に対応し、結果セルへ `OK: {mode}={val:F3}{unit}`（例：`OK: WIDTH=12.345mm`）を返却します。

---

## 💡 書式・パラメータ仕様

### コマンド構文

```csv
,SEQUENCE, 050, Vis_MeasureDim, "ROI_PART", "WIDTH", "0.025"
```

### パラメータ（引数）一覧

| 引数位置 | 引数名 | 説明 | 指定方法 / 有効な入力値 |
| :--- | :--- | :--- | :--- |
| 引数1 | `Param1` | ROI 名 | 固定値または `$PARAMキー$` 動的置換対応 |
| 引数2 | `Param2` | 計測モード（WIDTH / HEIGHT / AREA / ANGLE） | 固定値または `$PARAMキー$` 動的置換対応 |
| 引数3 | `Param3` | 校正係数（mm/px） | 固定値または `$PARAMキー$` 動的置換対応 |

* **結果セル戻り値**: `OK: {mode}={val:F3}{unit}`（例：`OK: WIDTH=12.345mm`、`mm` / `mm2` / `deg`）

---

## 🔄 特殊置換規約・分岐規約の適用

本コマンドの引数における特殊記法および解釈ルールです。
* **動的置換（`$`）**: 引数内で `$PARAMキー$` のように記述すると、実行時に変数プール（PARAM）の値へ動的置換されます。（適用可能な引数: 全引数対応）
* **ジャンプ先指定（`#`）**: 非適用（結果判定に基づく分岐は後続の `Judge` / `Excel_Judge` コマンドで実施します）。
* **共通コマンド指定（`@`）**: 非適用（アドイン専用コマンドとして直接呼び出します）。
* **カンマのエスケープ**: 引数文字列自体にカンマを含める場合は、必ず `","` と二重引用符で囲んで記述します。
* **エイリアス（別名）**: `Vis_Measure`（後方互換エイリアス）

---

## 💡 動作例（正しい構文での記述例）

### スクリプト記述例

```csv
COMMAND, "Sample_Vis_MeasureDim", "RESULT"
; カメラ撮像・検査実行例
,PARAM, WORK_ID, Text, "ワークID", "SN-20261204-0001"
,SEQUENCE, 050, Vis_MeasureDim, "ROI_PART", "WIDTH", "0.025"
,SEQUENCE, 999, Exit
```

### 実行時の挙動・変数変化

* **実行前の状態**: 対象カメラソース（UVC / MJPEG / テスト画像フォルダ）が初期化され、必要に応じて ROI が定義済みの状態。
* **実行後の状態**: 撮像・解析処理が完了し、結果セルへ `OK: {mode}={val:F3}{unit}` が格納され、エビデンス画像バッファが更新されます。

---

## 🔄 動作フロー（シーケンス図）

```mermaid
sequenceDiagram
    autonumber
    participant Engine as "シーケンス実行エンジン"
    participant Cmd as "Vis_MeasureDim コマンド"
    participant Core as "VisionAnalysis Core / Addon"
    participant Cam as "カメラ / テスト画像ソース"

    Engine->>Cmd: 実行指示(引数)
    activate Cmd
    Cmd->>Cmd: 引数検証・ROI 座標クランプ
    Cmd->>Core: 撮像 / 解析要求発行
    activate Core
    Core->>Cam: フレーム取得 / 画像参照
    alt 正常完了
        Cam-->>Core: フレーム画像返却
        Core-->>Cmd: 判定・計測結果
        Cmd-->>Engine: 結果セル出力
    else 未接続・画像欠損・タイムアウト
        Cam-->>Core: 取得失敗 / 例外
        Core->>Core: ErrorLogger 記録・GDI+ リソース解放
        Core-->>Cmd: NG / ERR 応答
        Cmd-->>Engine: 安全停止 / エラー戻り値返却
    end
    deactivate Core
    deactivate Cmd
```

---

## 🚫 エラーハンドリング・安全設計（仕様制限）

1. **カメラ未オープン・デバイス切断・モデル／テンプレートファイル未検出**:
   - 未接続または参照ファイル欠損を事前検知して例外クラッシュを防ぎ、`ErrorLogger.LogCritical` へ記録した上で `NG:` または `ERR:` を返却します。
2. **ROI 範囲外指定・GDI+ ハンドルリーク防止**:
   - `RoiDefinition.ToPixelRectangle` が画像境界内へ自動クランプし、全 `Bitmap` / `Graphics` を `using` ブロックで即時解放して連続検査時のメモリ枯渇を防ぎます。

---

## 🧪 ユニットテスト仕様

本コマンドが依存する撮像・解析パイプラインは 自動回帰テストスイート（VisionAddIn 検証テスト）によって自動検証されます。

### テスト実行前提条件

* **実行トリガー**: `Vision.Tests.exe` による自動回帰テストスイート実行
* **有効化条件**: 一時ディレクトリ上の合成テスト画像を用いて実機カメラ不要で実行可能であること
* **検証結果出力**: 標準出力へ `ALL_VISIONADDIN_TESTS_PASSED=11` を出力し、異常時は `Trace.TraceError` および非 0 終了コードを記録

### テストケース一覧

| No | テストカテゴリ | テスト条件（入力値） | 期待される結果（出力値） | 検証の目的 / 観点 |
| :---: | :--- | :--- | :--- | :--- |
| **1** | 正常系 | 良品テスト画像・正常 ROI 定義で `Vis_MeasureDim` の対象処理を実行 | `OK: {mode}={val:F3}{unit}` の期待判定結果を返却 | 正常系撮像・解析アルゴリズムの検証 |
| **2** | 異常系 | 不良テスト画像・境界外 ROI・未検出条件を入力 | NG 判定または境界クランプ・エラー戻り値で安全終了 | 例外クラッシュ防御および誤判定防止の検証 |
