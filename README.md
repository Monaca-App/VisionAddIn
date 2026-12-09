<img src="images/Monaca_store.png" align="right" width="130" alt="Monaca Mascot" />

# VisionAddIn - Excel 検査工程・外観自動化アドイン

👉 [← Monaca アプリ工房（トップ）に戻る](https://github.com/Monaca-App/store)

---

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-blue.svg)](https://www.microsoft.com/)
[![Excel](https://img.shields.io/badge/Excel-2016%20%2F%202019%20%2F%202021%20%2F%20M365-green.svg)](https://www.microsoft.com/excel)
[![Framework](https://img.shields.io/badge/.NET%20Framework-4.8-purple.svg)](https://dotnet.microsoft.com/)
[![Architecture](https://img.shields.io/badge/Architecture-VSTO%20Add--In%20%2B%20Feature%20Addons-orange.svg)]()
[![Status](https://img.shields.io/badge/Status-Active%20(v0.9.7)-brightgreen.svg)]()

## 📖 概要

**VisionAddIn** は、製造ラインや評価ラボにおける **「バーコード／QR 読取」「LED 点灯色・点滅判定」「通信ポートを持たない旧型計器の 7 セグメント数値読取」「部品有無・外観簡易判定」「寸法計測」「合否枠付きエビデンス画像の Excel 成績書貼付」** を、高価な専用画像処理コントローラや VBA マクロを一切使わずに、 **通常 PC ＋市販 UVC USB カメラ＋ Excel（`.xlsx`）単体で自動化** する Excel VSTO アドイン兼スタンドアロンツール（`Vision.exe`）です。

[TermAddIn](https://github.com/Monaca-App/TermAddIn) や [DBAddIn](https://github.com/Monaca-App/DBAddIn) と完全同一の **本体基盤 ＋ 機能別独立アドオン（選択購入型）** アーキテクチャを採用しており、本体単独でもライブプレビュー・AE/AWB/AF 固定・ROI 管理・基準画像取得・ライブ映像取得・基準比較検査判定・Excel 成績書への自動画像貼付（本体標準 8 コマンド）が完結し、必要な検査機能アドオンだけを選択導入できます。

> [!NOTE]
> **詳細マニュアルのご案内**  
> 本製品は本体標準 8 コマンド・機能別独立アドオン 7 種（計 16 コマンド）・全 5 入力ソースに対応しています。各種取扱説明書は **[Excelアドイン取扱説明書](./Manual/Excelアドイン取扱説明書.Md)** ・ **[メイン画面取扱説明書](./Manual/メイン画面取扱説明書.Md)** ・ **[プロパティ設定画面取扱説明書](./Manual/プロパティ設定画面取扱説明書.Md)** ・ **[コマンド編集画面取扱説明書](./Manual/コマンド編集画面取扱説明書.Md)** ・ **[マクロスクリプト取扱説明書](./Manual/マクロスクリプト取扱説明書.Md)** を、システム設計の詳細は **VisionAddIn設計仕様書.md** をご参照ください。

> [!IMPORTANT]
> ### 💡 本アドイン最大の設計思想・特長
> **「専用画像処理コントローラ不要・VBA 不要・カメラなしでもテスト画像入力で全機能検証可能」**
>
> * **標準 `.xlsx` 形式のまま完全動作**: ActiveX ボタンはアドイン側から動的バインドされ、合否枠・スコア・タイムスタンプ付きのエビデンス画像を Excel 成績書セルへ自動貼付（再実行時は重複を自動置換）します。
> * **再現性を確保する AE / AWB / AF ロック ＆ ROI 管理**: 露出・ホワイトバランス・フォーカスをプロファイル固定し、解像度変更にも強い正規化座標（0.0〜1.0）および絶対ピクセル座標の ROI 管理を備えます。
> * **カメラ未接続でも動作する内蔵テスト画像入力**: `Cam_Open("FILE:.\TestImages")` によりローカル静止画を順次フレーム供給できるため、実機カメラが手元にないノート PC でも全検査シーケンスを開発・検証できます。

```mermaid
flowchart TD
    Excel["Microsoft Excel (.xlsx) — シーケンスシート・結果セル・画像貼付領域"]
    Excel --> Core["VisionAddIn 本体基盤 (本体標準8コマンド / ライブプレビュー / ROI管理 / 基準比較判定 / 貼付)"]

    Core --> Src["入力デバイス抽象化層（全 5 種） (UVC USBカメラ / テスト画像 / HTTP-MJPEG / RTSP / GenICamSource［Core 内包］)"]
    Core --> Loader["機能別 動的プラグインローダー (選択導入・個別ライセンス検証)"]

    Loader --> F1["VisionAddIn_Barcode (QR / 1D・2D読取)"]
    Loader --> F2["VisionAddIn_Color (LED点灯色・点滅判定)"]
    Loader --> F3["VisionAddIn_Inspect (部品有無・差分検査)"]
    Loader --> F4["VisionAddIn_7Seg (7セグ数値読取)"]
    Loader --> F5["VisionAddIn_Ocr (液晶・銘板OCR)"]
    Loader --> F6["VisionAddIn_Measure (寸法・角度計測)"]
    Loader --> F7["VisionAddIn_AI (ONNX外観AI推論)"]
```

---

## ✨ 主な機能・特徴

### 1. 本体単独で完結する撮像・基準比較検査・ROI 管理・Excel エビデンス自動貼付（本体標準 8 コマンド）
* ライブプレビュー（2 fps（500ms 間隔非同期更新））、露出・ホワイトバランス・フォーカスの手動固定、マウスドラッグによる ROI 登録、アノテーション描画（OK＝緑／NG＝赤枠＋ミリ秒タイムスタンプ）、および Excel 指定セル範囲への自動フィット貼付を本体標準で提供します。

### 2. 重い依存ライブラリを隔離する機能別独立アドオン構成（全 7 種）
* `ZXing.Net`（バーコード）、`OpenCvSharp4`（外観検査）、`Tesseract.dll`（OCR）、`Microsoft.ML.OnnxRuntime`（AI 推論）などの外部 SDK は個別アドオン側で動的連携＋内蔵フォールバック構成とし、寸法計測は純 C# 実装（外部 SDK 不要）で軽量化。現場で必要な検査機能だけを選択購入・軽量導入できます。

### 3. 他アドインとの同一ワークブック協調による一気通貫検査フロー
* [GpibAddIn](https://github.com/Monaca-App/GpibAddIn) ・ [TermAddIn](https://github.com/Monaca-App/TermAddIn) ・ [DBAddIn](https://github.com/Monaca-App/DBAddIn) と同一シート内で併用し、 **「QR 読取 ➔ 規格マスタ取得 ➔ 電気計測・PLC 制御 ➔ LED 色・7 セグ判定 ➔ エビデンス画像貼付 ➔ DB 自動登録」** を 1 ボタンで完結できます。

---

## 📷 機能別独立アドオン・ラインナップ（全 7 種）

| グループ | フェーズ | アドオン製品名 | 提供コマンド | 対応ライセンスファイル | 主な機能・用途 | ページ |
| :---: | :---: | :--- | :--- | :--- | :--- | :---: |
| **Read** | **Phase 1 (MVP)** | **`VisionAddIn_Barcode`** | `Vis_ReadBarcode` | `VisionAddIn_Barcode.License` | QR / DataMatrix / Code128 / JAN 等の 1D・2D コード高速読取 | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Barcode) |
| **Read** | **Phase 2** | **`VisionAddIn_7Seg`** | `Vis_Read7Seg` | `VisionAddIn_7Seg.License` | 通信ポートのない旧型計測器・温調器の 7 セグメント数値読取 | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_7Seg) |
| **Read** | **Phase 2** | **`VisionAddIn_Ocr`** | `Vis_Ocr` | `VisionAddIn_Ocr.License` | `Tesseract.dll` 連携 OCR による液晶・製品銘板・ロット印字の文字認識（日英） | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Ocr) |
| **Inspect** | **Phase 1 (MVP)** | **`VisionAddIn_Color`** | `Vis_CheckColor` | `VisionAddIn_Color.License` | HSV 色空間による LED 点灯色（赤/緑/青/黄/白/消灯）・点滅周期判定 | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Color) |
| **Inspect** | **Phase 1 (MVP)** | **`VisionAddIn_Inspect`** | `Vis_CheckPresence`<br>`Vis_DiffCheck` | `VisionAddIn_Inspect.License` | テンプレートマッチング部品有無・極性判定、良品マスター差分比較 | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Inspect) |
| **Inspect** | **Phase 2** | **`VisionAddIn_Measure`** | `Vis_MeasureDim` | `VisionAddIn_Measure.License` | 事前校正スケール（mm/px）に基づく 2 点間距離・外径・面積・傾き計測 | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_Measure) |
| **AI** | **Phase 3** | **`VisionAddIn_AI`** | `Vis_OnnxInfer` | `VisionAddIn_AI.License` | ONNX Runtime による学習済みモデル外観良品／不良品 AI 推論 | [詳細を見る](https://github.com/Monaca-App/VisionAddIn_AI) |

---

## 🔌 提供マクロコマンド一覧（本体 8 ＋ アドオン 8 ＝ 全 16 コマンド）

| # | 提供元 | コマンド名 | 主な役割・用途 |
| :---: | :--- | :--- | :--- |
| 1 | `VisionAddIn` 本体 | **`Cam_Open`** | カメラ（UVC / RTSP / HTTP 等）またはテスト画像フォルダをオープンし、AE/AWB/AF 固定設定を適用 |
| 2 | `VisionAddIn` 本体 | **`Cam_Close`** | カメラセッションを安全に解放 |
| 3 | `VisionAddIn` 本体 | **`Cam_Capture`** | 静止画を 1 フレーム撮像（タイムスタンプ重畳・ファイル保存対応） |
| 4 | `VisionAddIn` 本体 | **`Cam_CaptureRef`** | 良品基準画像を撮像してメモリ保持（任意で PNG 保存・既存 PNG 読込対応） |
| 5 | `VisionAddIn` 本体 | **`Cam_CaptureLive`** | 最新のライブ映像を 1 フレーム撮像し、検査対象フレームおよびプレビューを更新 |
| 6 | `VisionAddIn` 本体 | **`Vis_JudgeRef`** | 基準画像とライブ映像の画素差分・露出差・位置ズレ量を比較し、詳細スコア付きで OK / NG 判定 |
| 7 | `VisionAddIn` 本体 | **`Cam_PasteToCell`** | 撮像画像または合否アノテーション付き画像を Excel 指定セル範囲へ自動貼付（重複自動置換） |
| 8 | `VisionAddIn` 本体 | **`Cam_SetROI`** | 検査対象領域（ROI）を登録・切替（正規化座標／絶対座標両対応） |
| 9 | `VisionAddIn_Barcode` | **`Vis_ReadBarcode`** | 1D / 2D バーコード・QR コードを読取り、製品シリアル等を結果セルへ転記 |
| 10 | `VisionAddIn_7Seg` | **`Vis_Read7Seg`** | 旧型計測器・温調器の 7 セグメント表示を数値読取 |
| 11 | `VisionAddIn_Ocr` | **`Vis_Ocr`** | 液晶表示・製品銘板・ロット印字の文字認識（正規表現抽出対応） |
| 12 | `VisionAddIn_Color` | **`Vis_CheckColor`** | LED 点灯色および点滅状態の自動合否判定 |
| 13 | `VisionAddIn_Inspect` | **`Vis_CheckPresence`** | 部品有無・極性・コネクタ嵌合・印字有無のテンプレートマッチング判定 |
| 14 | `VisionAddIn_Inspect` | **`Vis_DiffCheck`** | 良品マスターとの差分比較による欠損・異物・傷検出 |
| 15 | `VisionAddIn_Measure` | **`Vis_MeasureDim`** | エッジ検出に基づく寸法（幅・高さ・面積・角度）計測 |
| 16 | `VisionAddIn_AI` | **`Vis_OnnxInfer`** | ONNX 学習済みモデルによる外観良品／不良品 AI 推論 |

---

## 🖥️ GUI 画面の構成と操作方法

### 1. ライブプレビュー＆リアルタイム判定メイン画面

![VisionAddIn メイン画面イメージ](./Manual/images/vision_main_gui.svg)

### 2. カメラ設定・ROI チューニング・エビデンス出力・アドオン管理

![プロパティ設定画面イメージ](./Manual/images/vision_properties_roi.svg)

![判定およびエビデンス出力設定タブイメージ](./Manual/images/vision_properties_output.svg)

![機能別独立アドオンおよびライセンス管理タブイメージ](./Manual/images/vision_addon_manager.svg)

### 3. Excel シーケンスシート＆合否枠付きエビデンス画像自動貼付イメージ

![Excel シーケンスシートおよびエビデンス画像自動貼付イメージ](./Manual/images/vision_excel_sheet.svg)

---

## 💻 動作環境・システム要件

| 項目 | システム要件 |
| :--- | :--- |
| **OS** | Windows 10 / Windows 11 (64bit / 32bit) |
| **対応 Excel** | Microsoft Excel 2016 / 2019 / 2021 / Microsoft 365 (デスクトップ版 32bit / 64bit) |
| **必須ランタイム** | .NET Framework 4.8 ／ Visual Studio 2010 Tools for Office Runtime (VSTO ランタイム) |
| **対応入力ソース** | 市販 UVC USB カメラ・USB マイクロスコープ・内蔵テスト画像フォルダ・HTTP/MJPEG・RTSP IP カメラ・GenICam 産業用カメラ（全 5 種対応） |

---

## 💳 ライセンス体系・試用条件

* **機能別選択購入型ライセンス**: `VisionAddIn` 本体（`VisionAddIn.License`）および必要な機能別アドオン（`VisionAddIn_<Feature>.License`）を個別に選択購入できます。
* **10 分間の期間限定試用モード**: ライセンス未配置または無効な状態でも、起動から **10 分間（600 秒）** は本体および未保有アドオンの全コマンドを動作確認できます（10 分超過後は未保有機能のコマンド実行のみスルーし結果セルへ `"NOP"` を転記）。
* **完全なファイル互換性**: 試用環境やノート PC で作成した `.xlsx` シーケンスシートは、ライセンス有りの本番検査 PC へ移行するだけでそのまま制限なく実行できます。
* **価格・決済窓口**: 正式リリースに合わせて本ページおよび各機能アドオンページへ掲載予定です。

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **関連製品・コンパニオンツール**: [GpibAddIn](https://github.com/Monaca-App/GpibAddIn) ／ [TermAddIn](https://github.com/Monaca-App/TermAddIn) ／ [DBAddIn](https://github.com/Monaca-App/DBAddIn) ／ [SeqAnalyzer](https://github.com/Monaca-App/SeqAnalyzer)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
