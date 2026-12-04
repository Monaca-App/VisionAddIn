# サンプルガイド：Vision_Line1_Inspection

## 概要
`VisionAddIn` および `Monaca Vision` コンソール向けの検査工程・外観自動化サンプルです。同梱の `TestImages/` を使用することで、USB カメラを接続せずに LED 色判定・バーコード読取・アノテーション画像貼付を一気通貫で検証できます。

## 同梱ファイル
* `Vision_Line1_Inspection.csv`: 外観検査シーケンス定義
* `Vision_Line1_Inspection.vemu.xml`: `VisionEmulator` 読込用回帰パック定義
* `TestImages/`: 合成テスト画像 4 枚＋バーコード／OCR サイドカーテキスト

## 実行手順
1. `Vision.exe` を起動し、ツールバーの「フォルダを開く」から `TestImages` フォルダを選択します。
2. ツールバーの「単発撮像」または「ライブ開始」をクリックし、緑 LED の `OK:GREEN` 判定と赤 LED の `NG` 判定を確認します。
3. `VisionEmulator.exe` を使用する場合は「ファイル → 定義パックを開く」から `Vision_Line1_Inspection.vemu.xml` を読み込みます。