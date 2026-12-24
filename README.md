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
> 本製品は本体標準 8 コマンド・機能別独立アドオン 7 種（計 16 コマンド）・全 5 入力ソースに対応しています。各種取扱説明書は **[操作手順書](./Manual/操作手順書.Md)** ・ **[サンプル解説書](./Manual/サンプル解説書.Md)** ・ **[Excelアドイン取扱説明書](./Manual/Excelアドイン取扱説明書.Md)** ・ **[メイン画面取扱説明書](./Manual/メイン画面取扱説明書.Md)** ・ **[プロパティ設定画面取扱説明書](./Manual/プロパティ設定画面取扱説明書.Md)** ・ **[コマンド編集画面取扱説明書](./Manual/コマンド編集画面取扱説明書.Md)** ・ **[マクロスクリプト取扱説明書](./Manual/マクロスクリプト取扱説明書.Md)** を、システム設計の詳細は **VisionAddIn設計仕様書.md** をご参照ください。

> [!IMPORTANT]
> ### 💡 本アドイン最大の設計思想・特長
> **「専用画像処理コントローラ不要・VBA 不要・カメラなしでもテスト画像入力で全機能検証可能」**
>
> * **VBA・ActiveX 完全非依存・標準 `.xlsx` 形式のまま完全動作**: シート上の実行ボタンはセル内ハイパーリンク立体ボタンとして動作し（ActiveX 無効化環境でも動作・旧版 ActiveX ブックもワンクリック移行可能）、合否枠・スコア・タイムスタンプ付きのエビデンス画像を Excel 成績書セルへ自動貼付（再実行時は重複を自動置換）します。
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

### 1. ライブプレビュー＆ドラッグ ROI 登録・リアルタイム判定メイン画面

![VisionAddIn メイン画面イメージ](./Manual/images/vision_main_gui.svg)

### 2. カメラ設定・光学ロック・エビデンス出力・アドオン管理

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

## ❓ よくある質問（Q&A）

### Q1. ROI（検査範囲）はどうやって登録・変更・削除しますか？
**A.** **メイン画面上で直接マウス操作**できます（プロパティ画面での重複操作は廃止しメイン画面へ一本化しています）。メイン画面上の **ROI ボタン** を押して映像上をドラッグすると登録でき、四隅ハンドルでリサイズ、ROI プルダウンから選択して **`Delete` キー** で即座に削除できます。また、個別 ROI を選択すると **専用の ROI プロパティ画面** が自動ポップアップし、4 種類の判定モード（明るさ・コントラスト／LED 点灯・色／RGB 色範囲／枠表示のみ）としきい値をリアルタイムにきめ細かく設定できます。

### Q2. ROI はいくつまで登録できますか？どこに保存されますか？
**A.** 実用上の上限なく複数登録でき（名前付き管理）、選択中の **カメラプロファイル XML（`Desktop\Monaca\Vision\<プロファイル名>.xml`）** に保存されます。`Setting.xml` には選択中のカメラプロファイル名だけが記録されるため、機種ごとに ROI セットを丸ごと切り替えられます。

### Q3. 拡張機能バーのチェックボックスは複数同時に ON にできますか？
**A.** はい。**全 7 拡張（`Color` / `Inspect` / `Measure` / `7Seg` / `Barcode` / `Ocr` / `AI`）をすべて自由に併用**できます（例：`Barcode` でシリアルを読み取りつつ `AI` で外観検査を行うなど）。画面上部の「有効拡張:」バーから必要な拡張を ON にし、下部ステータスバーで有効な拡張一覧を確認できます。

### Q4. 本番ラインを止めずに、NG 画像を使ってしきい値を調整できますか？
**A.** はい。**NG 画像フォルダ一括リプレイ ＆ しきい値シミュレーション（`VisionNgReplayDialog`）** を使えば、過去の OK/NG 画像フォルダを読み込み、しきい値スライダーを動かしながら **見逃し（FN）／過検出（FP）件数** と差分画像をリアルタイムに比較して最適値を追い込めます。

### Q5. 高解像度カメラ画像を Excel 成績書に貼ると、小さな傷や LED 消灯が見えづらいです。
**A.** `Cam_PasteToCell` コマンドの貼付オプションに **`CROP_ROI`**（指定 ROI 周辺を拡大）または **`ZOOM_NG`**（直前に NG 判定された ROI 周辺を自動拡大クロップ）を指定してください。全体画像と並べて貼ることで不良箇所が一目で確認できます。

### Q6. 1 つの製品を上面カメラと側面カメラの 2 台で同時検査できますか？
**A.** はい。Excel の Vision リボンにある **`シーケンス配置`** ボタンから **「かんたん検査シート作成ウィザード」** を起動し、**「マルチカメラ並列（`V1`＋`V2` 統合合否）」** にチェックを入れると、`V1`（例：`CamTop.xml`）と `V2`（例：`CamSide.xml`）を `--profile=` 指定で並列運用する定型シーケンスを自動生成できます。

### Q7. しばらく運用していると照明劣化や汚れで誤判定が増えないか心配です。
**A.** **照明・露出ドリフト監視（`VisionIlluminationDriftMonitor`）** が基準輝度・コントラストからの乖離を継続記録し、規定ドリフト幅を超えると「照明劣化・レンズ汚れの可能性」を警告します。照明交換後はメニューから基準値をリセットしてください。

### Q8. `VisionAddIn` と `VisionEmulator` の役割の違いは？
**A.** **`VisionAddIn` が検査本番を実行するアプリ**、**`VisionEmulator` はカメラや不良ワーク・光学異常（露出変動・ピンぼけ・ノイズ等）を模擬配信するテスト用アプリ**です。実機切替時はカメラソースを差し替えるだけで、シーケンスや ROI 定義はそのまま使えます。

---

## 📦 同梱サンプルセットのご案内（実機カメラ不要）

インストール先の `Monaca Sample\VisionAddIn\`（リポジトリ：`Apr\Vision\VisionAddIn\Sample\`）には、既存の標準ライン検査サンプル（`Vision_Line1_Inspection`）に加え、量産運用・チューニング支援機能（`V-1`〜`V-4`）を実機カメラなしで即座に体験できる **新規サンプル 4 セット（`.csv`・`.xlsx`・`_prompt.md`・テスト画像／プロファイル XML）** を収録しています。

| 対応機能 | サンプル名 | 主な体験・検証内容 |
| :---: | :--- | :--- |
| **`V-1`** | `Vision_NgReplay_Tuning_Sample` | OK 10 枚・NG 10 枚のテスト画像フォルダ（`TestImages_OkNg20\`）を一括リプレイし、しきい値スライダーで FN / FP 件数を最適化 |
| **`V-2`** | `Vision_RoiZoomReport_Sample` | 全体アノテーション画像（`ANNOTATED`）と NG ROI 周辺拡大画像（`ZOOM_NG` / `CROP_ROI`）を並べた Excel 成績書出力（`TestImages_RoiZoom\`） |
| **`V-3`** | `Vision_MultiCam_Sync_Sample` | `CamTop.xml`（`V1` 上面カメラ）＋ `CamSide.xml`（`V2` 側面カメラ）による 2 視点マルチカメラ同期撮像・統合合否判定 |
| **`V-4`** | `Vision_IlluminationDrift_Sample` | 輝度段階低下テスト画像 5 枚（`TestImages_Drift5\`）による照明・露出ドリフト警告の発報確認と基準リセット |

---

## 🚀 インストール・セットアップ手順

<a href="https://github.com/Monaca-App/VisionAddIn/raw/main/Setup/VisionAddIn_Setup.zip" title="クリックするとセットアッププログラム一式をダウンロードします">
  <img src="images/Monaca_app_get.jpg" width="140" alt="プログラム（入手）" />
</a>

> 上記の **「プログラム（入手）」アイコン** をクリックすると、セットアッププログラム一式（[`VisionAddIn_Setup.zip`](https://github.com/Monaca-App/VisionAddIn/raw/main/Setup/VisionAddIn_Setup.zip)）が直接ダウンロードされます。全 7 Vision 拡張の一括導入パック（[`VisionAnalysis_Setup.zip`](https://github.com/Monaca-App/VisionAddIn/raw/main/Setup/VisionAnalysis_Setup.zip)）と併せてご利用ください。

### インストーラー構成（`VisionAddIn_Setup.zip` / `VisionAnalysis_Setup.zip`）

| 導入順 | 配布 ZIP / フォルダ | インストーラーファイル | 役割 |
| :---: | :--- | :--- | :--- |
| **① 先に実行** | [`VisionAddIn_Setup.zip`](https://github.com/Monaca-App/VisionAddIn/raw/main/Setup/VisionAddIn_Setup.zip) 内 `Vision/` | `setup.exe` / `Vision.Setup.msi` | Vision 本体アプリ（`Vision.exe`）・共通基盤・HTML 取扱説明書を導入します。 |
| **② 次に実行** | [`VisionAddIn_Setup.zip`](https://github.com/Monaca-App/VisionAddIn/raw/main/Setup/VisionAddIn_Setup.zip) 内 `VisionAddIn/` | `setup.exe` / `VisionAddIn.Setup.msi` | Excel VSTO アドイン本体（`Monaca.Vision.AddIn`）を導入し、Excel へ自動登録します。 |
| **③ 一括導入（推奨）** | [`VisionAnalysis_Setup.zip`](https://github.com/Monaca-App/VisionAddIn/raw/main/Setup/VisionAnalysis_Setup.zip) 内 `VisionAnalysis.All/` | `setup.exe` / `VisionAnalysis.All.Setup.msi` | 全 7 種の画像検査・読取・AI 拡張 DLL および各サンプル資材を一括導入します。 |
| **③ 個別導入（任意）** | 各拡張 ZIP (`Setup/VisionAddIn_*_Setup.zip`) | `VisionAnalysis.*.Setup.msi` / `setup.exe` | 必要な検査・読取拡張のみを個別に導入する場合に使用します（[Color](https://github.com/Monaca-App/VisionAddIn_Color) / [Inspect](https://github.com/Monaca-App/VisionAddIn_Inspect) / [Measure](https://github.com/Monaca-App/VisionAddIn_Measure) / [Barcode](https://github.com/Monaca-App/VisionAddIn_Barcode) / [7Seg](https://github.com/Monaca-App/VisionAddIn_7Seg) / [Ocr](https://github.com/Monaca-App/VisionAddIn_Ocr) / [AI](https://github.com/Monaca-App/VisionAddIn_AI)）。 |

### 導入ステップ

1. **① 本体（`Vision.Setup`）のインストール**:
   * ダウンロードした **`VisionAddIn_Setup.zip`** を展開し、 **`Vision/`** フォルダ内の **`setup.exe`** （または **`Vision.Setup.msi`** ）を実行します。
   * ※ 管理者権限（UAC 承認）が必要です。既定のインストール先は `C:\Program Files (x86)\Monaca_App_Store\Monaca Common\` です。
2. **② Excel アドイン（`VisionAddIn.Setup`）のインストール**:
   * **Microsoft Excel をすべて終了** した後、 **`VisionAddIn/`** フォルダ内の **`setup.exe`** （または **`VisionAddIn.Setup.msi`** ）を実行します。
3. **③ 画像検査・読取拡張のインストール（一括パックまたは個別導入）**:
   * **全 7 拡張を一括導入する場合（推奨）**: **[`VisionAnalysis_Setup.zip`](https://github.com/Monaca-App/VisionAddIn/raw/main/Setup/VisionAnalysis_Setup.zip)** を展開し、 **`VisionAnalysis.All/`** フォルダ内の **`setup.exe`** （または **`VisionAnalysis.All.Setup.msi`** ）を実行します。
   * **必要な機能のみ個別導入する場合**: 各拡張ページから `VisionAddIn_<Ext>_Setup.zip` をダウンロード・展開して実行します。
4. **動作確認**:
   * **Microsoft Excel** を起動し、上部リボンの **「アドイン」タブ** 内に **「Vision制御」** グループが追加されていることを確認します。

### ⚠️ インストール時に認証・セキュリティメッセージが表示される場合
* **Microsoft Defender SmartScreen（「Windows によって PC が保護されました」）**: 画面内の **「詳細情報」** → **「実行」** をクリックしてください。
* **ダウンロードファイルのブロック**: ファイルのプロパティ（「全般」タブ下部）で **「許可する」** （または「ブロックの解除」）にチェックを入れて適用してください。

### アンインストール手順
* Windows の「設定」>「アプリ」>「インストールされているアプリ」から、① **`Monaca VisionAnalysis.All`** （または個別 **`Monaca VisionAnalysis.<Ext>`** ）、② **`Monaca VisionAddIn`** 、③ **`Monaca Vision`** の順にアンインストールしてください。

---

## 💳 ライセンス・購入プラン（本体 ＋ 機能別個別ライセンス）

> [!NOTE]
> **試用動作およびライセンス体系について**  
> ライセンス未配置・無効時でも、Excel アドイン（`VisionAddIn`）・`Vision.exe` 単体起動ともに起動から **10 分間（600 秒）** は全コマンドを動作確認できます（10 分超過後は未保有機能のコマンド実行のみスルーし結果セルへ `"NOP"` を転記、`Vision.exe` は操作ロック）。  
> 本体カメラ・撮像基盤（`VisionAddIn`）および各検査・読取・AI 拡張について、用途に合わせて **一括購入（買い切り）またはサブスクリプション（月額・週額）** から選択できます。メールアドレスの誤入力によるライセンス不着を防ぐため、 **事前のメールアドレス確認** を行った上で、 **Stripe** による安全なオンライン決済へご案内いたします（表記価格はすべて税別です）。

### 📦 本体および対象エクステンション・ライセンス一覧（全 8 ターゲット）

| グループ | 製品 / エクステンション名 | 主な機能 | 対応ライセンスファイル | 価格プラン（一括 / 月額 / 週額・税別） | お申込み |
| :---: | :--- | :--- | :--- | :---: | :---: |
| **本体** | **`VisionAddIn`（本体）** | カメラ撮像・ROI 管理・Excel 画像貼付・マルチカメラ | `VisionAddIn.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision) |
| **Inspect** | **[VisionAddIn_Color](https://github.com/Monaca-App/VisionAddIn_Color)** | LED 点灯色・消灯・点滅 HSV 判定 (`Vis_CheckColor`) | `VisionAddIn_Color.License` | **¥32,000** / ¥3,000 / ¥1,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_color) |
| **Inspect** | **[VisionAddIn_Inspect](https://github.com/Monaca-App/VisionAddIn_Inspect)** | 部品有無・テンプレート一致・差分検査 (`Vis_CheckPresence` / `Vis_DiffCheck`) | `VisionAddIn_Inspect.License` | **¥98,000** / ¥8,800 / ¥3,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_inspect) |
| **Inspect** | **[VisionAddIn_Measure](https://github.com/Monaca-App/VisionAddIn_Measure)** | ワーク寸法・面積・傾き非接触計測 (`Vis_MeasureDim`) | `VisionAddIn_Measure.License` | **¥98,000** / ¥8,800 / ¥3,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_measure) |
| **Read** | **[VisionAddIn_Barcode](https://github.com/Monaca-App/VisionAddIn_Barcode)** | QR・DataMatrix・1D バーコード読取 (`Vis_ReadBarcode`) | `VisionAddIn_Barcode.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_barcode) |
| **Read** | **[VisionAddIn_7Seg](https://github.com/Monaca-App/VisionAddIn_7Seg)** | 7 セグメントデジタル表示器数値読取 (`Vis_Read7Seg`) | `VisionAddIn_7Seg.License` | **¥49,000** / ¥4,400 / ¥1,500 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_7seg) |
| **Read** | **[VisionAddIn_Ocr](https://github.com/Monaca-App/VisionAddIn_Ocr)** | 液晶・銘板・ロット印字 OCR 読取 (`Vis_Ocr`) | `VisionAddIn_Ocr.License` | **¥98,000** / ¥8,800 / ¥3,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_ocr) |
| **AI** | **[VisionAddIn_AI](https://github.com/Monaca-App/VisionAddIn_AI)** | ONNX 外観 AI 推論・異常検知 (`Vis_OnnxInfer`) | `VisionAddIn_AI.License` | **¥196,000** / ¥17,600 / ¥6,000 | [👉 購入手続きへ](https://stripe-license-generator.y-nakai-5a3.workers.dev/?target=vision_ai) |

### 📋 ご購入・ライセンス発行の流れ
1. **メールアドレス確認**: 各製品のリンクから、ライセンスファイルを受信するメールアドレスを入力して送信します。
2. **決済案内メールの受信**: 送信用メールアドレス **「sales@monaca-app-store.com」** より決済リンクのご案内メールが即時届きます。
3. **Stripe 決済**: ご希望プランのボタンをクリックし、カード情報とともにご利用 PC の **「PC名（`PC_Name`）」** および **「ユーザー名（`User_Name`）」** を入力して決済を完了します。
4. **ライセンス自動配信・配置**: 届いた暗号署名入りライセンスファイル（例: `VisionAddIn.License`, `VisionAddIn_Color.License` 等）を `%USERPROFILE%\Desktop\Monaca\License\`（または `%USERPROFILE%\Desktop\Monaca\`）へ配置すると制限が解除されます。

* ※ **PC_Name / User_Name の確認方法**: コマンドプロンプトまたは PowerShell で `whoami` を実行し、表示される `PC名\ユーザー名` の左辺を `PC_Name`、右辺を `User_Name` としてご入力ください（1 ユーザー / 1 PC ノードロック方式）。
* ※ サブスクリプションプランは自動更新しません。更新時は再度申し込んでください。
* ※ 試用環境やノート PC で作成した `.xlsx` シーケンスシートは、ライセンス有りの本番検査 PC へ移行するだけでそのまま制限なく実行できます。

---

## 📄 ライセンス & サポート

* **開発元**: [Monaca アプリ工房 (Monaca App Store)](https://github.com/Monaca-App/store)
* **関連製品・コンパニオンツール**: [GpibAddIn](https://github.com/Monaca-App/GpibAddIn) ／ [TermAddIn](https://github.com/Monaca-App/TermAddIn) ／ [DBAddIn](https://github.com/Monaca-App/DBAddIn) ／ [SeqAnalyzer](https://github.com/Monaca-App/SeqAnalyzer)
* **Copyright**: Copyright (C) Monaca App Store 2026 All rights reserved.
* **お問い合わせ**: ご要望やお問い合わせは GitHub の Issue までお気軽にご連絡ください。
