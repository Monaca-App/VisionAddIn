# サンプルプロンプト・設計ガイド：Vision_Rotation_Baseline（回転模擬ワーク ＆ ベースライン傾き補正）

> **生成AI**: Antigravity (Gemini Neon (Medium))  
> **対象製品**: VisionAddIn × VisionAddIn_7Seg × Monaca VisionEmulator  
> **対応コマンド**: `Cam_Open` / `Cam_SetROI`（第 5 値：傾き角度対応）/ `Cam_Capture` / `Vis_Read7Seg` / `Cam_PasteToCell` / `Cam_Close`

---

## 1. サンプル概要

本サンプルは、**Monaca VisionEmulator** の光学異常機能（`GeometricShift` / `RotationDeg="18"`）で **時計回りに `+18°` 傾いた 7 セグメント計器（`12.34`）** を仮想カメラ（Port `18082`）から常時配信し、Monaca Vision の **ROI ベースライン傾き（`RotationAngleDeg="18"`）** によって斜めワークを正確に読み取る動作を一気通貫で検証するためのサンプル 5 点セットです。

---

## 2. 同梱ファイル構成

| ファイル名 | 役割 | 文字コード / 形式 |
| :--- | :--- | :--- |
| `Vision_Rotation_Baseline_Sample.xlsx` | Excel 実行用ブック（`使い方` シート ＋ `RotBaseline` 実行シート） | Excel ブック（`.xlsx`） |
| `Vision_Rotation_Baseline_Sample.csv` | VisionEmulator（Port `18082`）連携用マクロスクリプト | Shift-JIS (CP932) + CRLF |
| `Vision_Rotation_Baseline.vemu.xml` | VisionEmulator 仮想カメラ定義（`Rotation_7Seg_Cam` / `SevenSegMeter` / `+18°` 回転 / Port `18082`） | UTF-8 with BOM + CRLF |
| `Profile_Rotation_Baseline.xml` | 専用カメラプロファイル（`ROI_7SEG` に `RotationAngleDeg="18"` 設定済み） | UTF-8 with BOM + CRLF |
| `Vision_Rotation_Baseline_Sample_prompt.md` | 本ドキュメント（回転模擬サンプル設計・検証ガイド） | UTF-8 with BOM + CRLF |

---

## 3. 実機レス実行・回転補正の体感手順

1. **Monaca VisionEmulator** を起動（または `使い方` シートの **[VisionEmulator 起動]** ボタン）し、`Vision_Rotation_Baseline.vemu.xml` を読み込んで `Rotation_7Seg_Cam`（Port `18082`）を **[配信開始]** にします。
2. `使い方` シートの **[Vision 起動]** ボタン（オプション：`--profile=Profile_Rotation_Baseline.xml`）をクリックし、専用プロファイルで Vision コンソールを起動します。
3. `RotBaseline` シートの **[Start]** を実行し、`+18°` 傾いた 7 セグメント計器から **OK: 12.34** が正確に読み取られることを確認します。
4. **ベースライン傾きの効果を体感するテスト（おすすめ）**:
   * **傾きなし（`0°`）との比較**: `V1:Cam_SetROI` の座標パラメータを `0.20,0.30,0.60,0.40,0` に変えて再実行すると、傾き未補正のため読取が崩れる（`?` 等）ことを確認できます。
   * **マウスで任意角度を合わせる体験**: `VisionEmulator` 側で `RotationDeg` を `-25°` や `90°` へ変更し、Vision プレビュー上で `ROI_7SEG` を選択して **オレンジ色のベースライン丸ハンドルをドラッグ** して傾きを合わせると、任意角度でもそのまま正確に読み取れることを確認できます（`Shift` で `15°` スナップ、ダブルクリックで `0°` リセット）。
