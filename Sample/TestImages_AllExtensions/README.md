# VisionAddIn 全 7 拡張＋本体標準 最適テスト画像セット

実機カメラなしで **VisionAddIn 本体標準（`Vis_JudgeRef` 等）および全 7 拡張アドオン（Color / 7Seg / Measure / Barcode / OCR / Inspect / AI）** の正常系（OK）・異常系（NG）を一括および個別検証できるテスト画像セットです。

---

## 1. オールインワン統合テストボード（1280×720）

1 枚の基板画像上に全 7 拡張の検査対象を配置しており、**`Vision.exe` の「テスト画像フォルダを開く」** または **`Cam_Open("FILE:.\TestImages_AllExtensions")`** ですぐに全拡張を連続確認できます。

* **`00_AllExt_01_Master_OK.png`**（良品マスターボード）
* **`00_AllExt_02_Defect_NG.png`**（全項目へ不良を注入した NG ボード）

### 統合ボード ROI 座標一覧（`Cam_SetROI` へそのまま利用可能）

| No. | 拡張機能 | ROI 名 | ピクセル座標 (`X,Y,W,H`) | 正規化座標 (`0.0〜1.0`) | 良品 (`Master_OK`) 期待結果 | 不良品 (`Defect_NG`) 期待結果 |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | **Color** | `ROI_COLOR_LED` | `64,96,200,180` | `0.0500,0.1333,0.1563,0.2500` | `OK`（緑 LED 点灯） | `NG`（赤 LED 点灯） |
| 2 | **7Seg** | `ROI_7SEG` | `320,96,360,180` | `0.2500,0.1333,0.2813,0.2500` | `OK: 12.34`（`4,LED`, `AUTO`） | `OK: 88.88`（値変化検知） |
| 3 | **Measure** | `ROI_MEASURE` | `736,96,280,180` | `0.5750,0.1333,0.2188,0.2500` | `WIDTH=10.000mm` / `HEIGHT=5.000mm`（`0.05 mm/px`） | `WIDTH=8.000mm` / `HEIGHT=4.000mm`（寸法不足） |
| 4 | **Barcode** | `ROI_BARCODE` | `1056,96,176,180` | `0.8250,0.1333,0.1375,0.2500` | `OK: QR:SN-20261218-0001` | `OK: QR:SN-20261218-9999` |
| 5 | **OCR** | `ROI_OCR` | `64,360,360,160` | `0.0500,0.5000,0.2813,0.2222` | `OK: MODEL:MONACA-V1 LOT:20261218-A01 PASS` | `OK: MODEL:MONACA-V1 LOT:20261218-ERR NG` |
| 6 | **Inspect** | `ROI_INSPECT` | `480,360,320,240` | `0.3750,0.5000,0.2500,0.3333` | IC チップ実装あり（OK） | IC チップ欠品（NG） |
| 7 | **AI** | `ROI_AI_SURFACE` | `864,360,368,240` | `0.6750,0.5000,0.2875,0.3333` | `OK`（均一良品表面） | `NG`（赤色キズ・異物あり） |

---

## 2. 拡張別・単体検証用画像一覧（640×480）

| ファイル名 | 対象拡張 / 機能 | 内容・検証ポイント |
| :--- | :--- | :--- |
| `01_Color_Green_OK.png` | **Color** | 緑 LED 点灯（中央円） |
| `02_Color_Red_NG.png` | **Color** | 赤 LED 点灯（色異常 NG） |
| `03_Color_Off_NG.png` | **Color** | LED 消灯（光量不足 NG） |
| `04_7Seg_LED_1234_OK.png` | **7Seg** | 明字／暗背景 LED `12.34`（ROI `80,120,480,240`、小数点 `AUTO` 対応） |
| `05_7Seg_LCD_5678_OK.png` | **7Seg** | 暗字／明背景 LCD `5678`（ROI `80,120,480,240`、`4,LCD` モード検証） |
| `06_Measure_Rect_200x100_OK.png` | **Measure** | `200px × 100px` 基準ブロック（`0.05 mm/px` で `WIDTH=10.000mm`, `HEIGHT=5.000mm`, `AREA=50.000mm2`） |
| `07_Measure_Angle_30deg_OK.png` | **Measure** | `30.0°` 傾斜バー（`ANGLE` モード計測検証） |
| `08_Barcode_QR_OK.png` | **Barcode** | QR コード（サイドカー `.barcode.txt` 同梱：`QR:SN-20261218-0001`） |
| `09_Barcode_Code128_OK.png` | **Barcode** | Code128 バーコード（サイドカー `.barcode.txt` 同梱：`CODE128:LOT-2026-A001`） |
| `10_Ocr_Nameplate_OK.png` | **OCR** | 高コントラスト白地黒文字銘板（サイドカー `.ocr.txt` 同梱） |
| `11_Inspect_Master_OK.png` | **Inspect / `Vis_JudgeRef`** | 良品マスター基板（IC チップ実装済） |
| `12_Inspect_MissingPart_NG.png` | **Inspect / `Vis_JudgeRef`** | IC チップ欠品不良（`Vis_DiffCheck` / `Vis_CheckPresence` / `Vis_JudgeRef` NG） |
| `13_Inspect_Shift_NG.png` | **本体 `Vis_JudgeRef`** | 良品から X+18px, Y+10px 位置ズレ（位置ズレ検知検証） |
| `14_Inspect_Template_IC.png` | **Inspect (`Vis_CheckPresence`)** | IC チップ 160×160 テンプレート画像 |
| `15_AI_Surface_Good_OK.png` | **AI (`Vis_OnnxInfer`)** | 均一良品表面（OK） |
| `16_AI_Surface_Scratch_NG.png` | **AI (`Vis_OnnxInfer`)** | 赤色異物・キズ注入不良表面（NG） |

---

## 3. AllExt Master 統合シナリオ派生画像（1280×720・同一フォルダ内フラット配置）

照明ドリフト・位置ズレ・NG 一括リプレイ・ROI 拡大貼付の全シナリオを、別フォルダへ分けず **AllExt Master ボードの派生画像** として同一フォルダへ統合しています。

| ファイル名 | シナリオ | 内容・検証ポイント |
| :--- | :--- | :--- |
| `00_AllExt_01_Master_OK.png` | **全 7 拡張 OK / 基準 / 輝度 100%** | 基準比較・全 7 拡張正常系・照明ドリフト 100% 基準 |
| `00_AllExt_02_Defect_NG.png` | **全 7 拡張 NG / ROI 拡大 NG** | 全 7 箇所不良注入（赤 LED・7Seg 変化・寸法不足・IC 欠品・AI 赤キズ） |
| `00_AllExt_03_Drift95_OK.png` | **照明ドリフト 95%（OK）** | 輝度 -5%（許容幅 ±15% 以内） |
| `00_AllExt_04_Drift88_OK.png` | **照明ドリフト 88%（OK）** | 輝度 -12%（許容幅 ±15% 以内） |
| `00_AllExt_05_Drift78_NG.png` | **照明ドリフト 78%（警告/NG）** | 輝度 -22%（±15% 超過でドリフト警告発報） |
| `00_AllExt_06_Drift65_NG.png` | **照明ドリフト 65%（警告/NG）** | 輝度 -35%（±15% 超過で大幅劣化検知） |
| `00_AllExt_07_Shift_NG.png` | **位置ズレ（NG）** | Master から X+18px, Y+10px シフト（`Vis_JudgeRef` 位置ズレ検知） |
