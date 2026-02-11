# プロジェクト一覧

このリポジトリには複数のプロジェクトが含まれています。

---

## 1. AI画像生成・学習システム

Stable Diffusionベースの高精度画像生成・学習Webアプリケーションです。

### 特徴

- **高精度画像生成**: Stable Diffusionを使用した高品質な画像生成
- **LoRA学習**: カスタムモデルの学習機能
- **日本語対応**: 全てのUI表記が日本語
- **Stable Diffusion風UI**: 使いやすいインターフェース
- **リアルタイム進捗**: 学習状況のリアルタイム表示

### 技術スタック

#### バックエンド
- **FastAPI** (Python 3.10+)
- **PyTorch** + **diffusers**
- **Stable Diffusion** モデル

#### フロントエンド
- **Next.js 14** + **TypeScript**
- **Tailwind CSS**
- **レスポンシブデザイン**

### セットアップ手順

#### 1. リポジトリのクローン
```bash
git clone <repository-url>
cd ai-local
```

#### 2. バックエンドのセットアップ
```bash
cd backend

# Python仮想環境の作成（推奨）
python -m venv venv
source venv/bin/activate  # macOS/Linux
# venv\Scripts\activate  # Windows

# 依存関係のインストール
pip install -r requirements.txt

# サーバーの起動
python main.py
```

バックエンドは `http://localhost:8000` で起動します。

#### 3. フロントエンドのセットアップ
```bash
cd frontend

# 依存関係のインストール
npm install

# 開発サーバーの起動
npm run dev
```

フロントエンドは `http://localhost:3000` で起動します。

### 使用方法

#### 画像生成
1. 「画像生成」タブを選択
2. プロンプトを入力（日本語対応）
3. パラメータを調整
4. 「画像を生成」ボタンをクリック

#### LoRA学習
1. 「LoRA学習」タブを選択
2. 学習データのパスを指定
3. モデル名とパラメータを設定
4. 「LoRA学習を開始」ボタンをクリック

### API エンドポイント

- `POST /generate` - 画像生成
- `POST /train_lora` - LoRA学習開始
- `GET /train_status/{training_id}` - 学習状況確認

### 注意事項

- 画像生成には十分なVRAMが必要です
- 学習には時間がかかります
- 学習データは事前に準備してください

### 開発者向け

#### プロジェクト構造
```
ai-local/
├── backend/          # FastAPI バックエンド
├── frontend/         # Next.js フロントエンド
├── data/             # データ保存用ディレクトリ
└── .projectrules     # プロジェクトルール
```

#### 開発サーバーの起動
```bash
# バックエンド（ターミナル1）
cd backend
python main.py

# フロントエンド（ターミナル2）
cd frontend
npm run dev
```

### ライセンス

このプロジェクトはMITライセンスの下で公開されています。

---

## 2. RePHOTO4K

古い写真を4K相当に高画質化するAndroidアプリ

### 概要

RePHOTO4Kは、古い写真をAI技術を使って4K相当に高画質化するAndroidアプリです。画像加工アプリではなく、"復元アプリ"として設計されており、UIを極限まで簡素化し、誰でも直感で使えるようにしています。

### 主な機能

- 古い写真の4Kアップスケール
- 顔ディテール復元（GFPGAN）
- 小型画像（短辺600px以下）の追加強化モード（自動判定）
- 簡易トーンプリセット（ナチュラル／フィルム／シネマ／アクア／クール）
- 広告モデルによる収益化
- サブスクリプション（500円／1000円）

### 課金プラン

#### 無料（Free）
- 1日3回まで処理可能（0時リセット）
- 処理中広告（強制視聴）
- 保存時広告（短い動画）
- 処理回数超過→サブスク誘導

#### ベーシック（月500円）
- 処理回数：無制限
- 処理中広告：なし
- 保存時広告：あり
- 無料との差別化として「快適さ」を重視

#### プレミアム（月1000円）
- 処理回数：無制限
- 広告：一切なし
- 処理中画面に"進捗バー"表示
- 高速優先サーバー（任意実装）

### プロジェクト構成

このプロジェクトは以下の2つのコンポーネントで構成されています：

1. **Androidアプリ** (`app/`) - クライアントアプリケーション
2. **APIサーバー** (`server/`) - 画像処理サーバー

### セットアップ

#### Androidアプリ

##### 必要な環境

- Android Studio Hedgehog | 2023.1.1 以降
- JDK 17
- Android SDK 24以上（minSdk: 24, targetSdk: 34）

##### ビルド手順

1. リポジトリをクローン
```bash
git clone <repository-url>
cd RePHOTO4K
```

2. `app/build.gradle`の依存関係を確認

3. `app/src/main/java/com/rephoto4k/app/data/api/ApiClient.kt`でAPIのベースURLを設定
   - 開発環境（エミュレータ）: `http://10.0.2.2:8000/`
   - 実機テスト: `http://your-local-ip:8000/`
   - 本番環境: `https://your-api-server.com/`

4. `app/src/main/AndroidManifest.xml`でAdMobのアプリIDを設定
```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-xxxxxxxxxxxxxxxx~xxxxxxxxxx" />
```

5. Google Play BillingのSKUを設定
`app/src/main/java/com/rephoto4k/app/ui/billing/BillingManager.kt`で実際のSKUに変更

6. ビルド
```bash
./gradlew assembleDebug
```

#### APIサーバー

##### 必要な環境

- Python 3.10以上
- 推奨: CPU 2コア以上、RAM 4GB以上

##### セットアップ手順

1. サーバーディレクトリに移動
```bash
cd server
```

2. 依存関係のインストール
```bash
pip install -r requirements.txt
```

3. モデルファイルのダウンロード（オプション）
   - Real-ESRGANモデルを`models/realesrgan/`に配置
   - GFPGANモデルを`models/gfpgan/`に配置
   - モデルがない場合、簡易実装（Lanczos補間）にフォールバック

4. サーバー起動
```bash
python main.py
```

詳細は`server/README.md`を参照してください。

### プロジェクト構造

```
RePHOTO4K/
├── app/                    # Androidアプリ
│   ├── src/main/
│   │   ├── java/          # Kotlinソースコード
│   │   └── res/           # リソースファイル
│   └── build.gradle
├── server/                 # APIサーバー
│   ├── main.py            # FastAPIアプリケーション
│   ├── utils/             # ユーティリティ
│   ├── storage/           # 画像ストレージ
│   └── requirements.txt
└── README.md
```

#### Androidアプリ構造

```
app/
├── src/main/
│   ├── java/com/rephoto4k/app/
│   │   ├── data/
│   │   │   ├── api/          # API通信層
│   │   │   ├── database/     # Room Database
│   │   │   ├── model/        # データモデル
│   │   │   └── repository/   # リポジトリ層
│   │   └── ui/
│   │       ├── ad/           # AdMob統合
│   │       ├── billing/      # Google Play Billing
│   │       ├── gallery/      # ギャラリー関連
│   │       ├── home/         # ホーム画面
│   │       ├── processing/   # 処理中画面
│   │       ├── result/       # 結果画面
│   │       └── settings/     # 設定画面
│   ├── res/                  # リソースファイル
│   └── AndroidManifest.xml
└── build.gradle
```

### アプリアイコンの設定

プロジェクトルートの`4K.jpg`をアプリアイコンとして使用します。

1. Android Studioで`File > New > Image Asset`を開く
2. `4K.jpg`をソース画像として選択
3. 適切なサイズにリサイズして各mipmapフォルダに配置
4. または、手動で以下のサイズにリサイズして配置：
   - `mipmap-mdpi`: 48x48px
   - `mipmap-hdpi`: 72x72px
   - `mipmap-xhdpi`: 96x96px
   - `mipmap-xxhdpi`: 144x144px
   - `mipmap-xxxhdpi`: 192x192px

### 注意事項

- 本番環境では、テスト用の広告IDを実際の広告IDに変更してください
- APIサーバーのURLを実際のサーバーURLに設定してください
- Google Play BillingのSKUを実際のSKUに設定してください
- プライバシーポリシーと利用規約のURLを設定してください
- アプリアイコンは適切なサイズにリサイズして各mipmapフォルダに配置してください

### ライセンス

このプロジェクトのライセンス情報は後日追加予定です。

---

## 3. FX自動売買システム

## 🎯 プロジェクト概要
Python中枢システムとMT5を連携させた高度なFX自動売買システム

## 📁 プロジェクト構造
```
fx_project/
├── 01_MT5部門/              # MT5・MQL5関連
├── 02_中枢分析システム/       # Python中枢システム
├── 03_ファンダメンタル/       # Myfxbook・ニュース分析
├── 04_シグナル連携/          # データ交換・シグナル統合
├── 05_安全制御システム/       # 緊急停止・異常検知・自動復旧
├── 06_プロジェクトルール/     # 企画書・ルール・ドキュメント
├── 07_テスト・デバッグ/       # テストファイル・ログ
├── 08_スリープ防止システム/   # PCスリープ防止機能
├── 09_起動・停止スクリプト/   # システム起動・停止管理
├── 10_設定ファイル/          # 設定ファイル群
├── 11_テスト・デバッグ/       # テスト・デバッグ用ファイル
├── 12_ドキュメント/          # プロジェクトドキュメント
├── 証券解析/                # 証券解析システム
├── venv/                    # Python仮想環境
└── .env                     # 環境変数設定
```

## 🚀 クイックスタート

### 1. 環境構築
```bash
# 仮想環境アクティベート
source venv/bin/activate

# 依存関係インストール
pip install -r requirements.txt
```

### 2. 設定
```bash
# 環境変数設定
cp env_example.txt .env
# .envファイルを編集して設定値を入力
```

### 3. システム起動
```bash
# スリープ防止機能付きで起動（推奨）
./start_fx_with_sleep_prevention.sh

# 停止
./stop_fx_with_sleep_prevention.sh
```

### 4. MT5での操作
```bash
# MT5でMQL5スクリプト実行
# 01_MT5部門/mql5_execution/fx_trading_system.mq5
```

## 🔄 システム連携

### データフロー
```
MT5 → market_data.json → Python中枢 → 分析 → signals.json → MT5 → 取引実行
```

### 主要コンポーネント
- **MT5部門**: リアルタイム取引実行
- **中枢分析システム**: AI分析・判断
- **ファンダメンタル**: ニュース・経済指標分析
- **シグナル連携**: システム間通信

## 📊 機能
- 4銘柄同時監視（XAU/USD, USD/JPY, EUR/JPY, GBP/JPY）
- テクニカル分析（ダウ転換・ゴールデンクロス・グランビル法則）
- リスク管理（ポジションサイズ・損切り・利確）
- ファンダメンタル分析（ニュース・経済指標）
- リアルタイム取引実行

## ⚙️ 設定
- **デモモード**: 取引実行無効（テスト用）
- **本番モード**: 実際の取引実行
- **レバレッジ**: 5倍対応
- **リスク管理**: 0.75%/2%/10%ルール

## 📋 ドキュメント
各部門の詳細は以下のREADMEを参照：
- [01_MT5部門](01_MT5部門/README.md)
- [02_中枢分析システム](02_中枢分析システム/README.md)
- [03_ファンダメンタル](03_ファンダメンタル/README.md)
- [04_シグナル連携](04_シグナル連携/README.md)
- [05_プロジェクトルール](05_プロジェクトルール/README.md)
- [06_テスト・デバッグ](06_テスト・デバッグ/README.md)

---
