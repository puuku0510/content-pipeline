# 🎬 コンテンツ制作パイプライン

参考動画のURLを送るだけで、**コメント分析 → 動画構造分析 → YouTube構成案** を自動生成する [Antigravity](https://antigravity.dev) スキルです。

```mermaid
graph TD
    U["URLを送る"] --> A["① NotebookLM\nソース投入"]
    A --> B["② コメント抽出"]
    B --> C["③ 視聴者分析"]
    A --> D["④ 動画の逆解析"]
    C --> E["⑤ 構成案生成"]
    D --> E
    E --> R["📝 レポート → GitHub"]
```

## 🚀 使い方

Antigravity に以下のように話しかけるだけ：

```
コンテンツパイプラインで企画作って

参考動画：
https://www.youtube.com/watch?v=XXXXX
https://www.youtube.com/watch?v=YYYYY
```

### トリガーキーワード

- 「コンテンツパイプライン」
- 「動画企画」
- 「YouTube企画」
- 「参考動画を分析」

## 📦 インストール

### 1. リポジトリをclone

```bash
cd ~/.gemini/antigravity/skills/
git clone https://github.com/puuku0510/content-pipeline.git
```

### 2. YouTube API Key を取得・設定

1. [Google Cloud Console](https://console.cloud.google.com/) でプロジェクト作成
2. YouTube Data API v3 を有効化
3. APIキーを作成
4. 環境変数に設定:
   ```bash
   # Windows (PowerShell)
   $env:YOUTUBE_API_KEY = "YOUR_API_KEY"

   # Mac/Linux
   export YOUTUBE_API_KEY="YOUR_API_KEY"
   ```

### 3. NotebookLM MCP サーバーを接続

Antigravity に NotebookLM MCP サーバーが接続されていることを確認してください。

## 📋 パイプラインの流れ

| ステージ | 内容 | データソース |
|---------|------|------------|
| ① ソース投入 | URLをNotebookLMに登録 | ユーザーのURL |
| ② コメント抽出 | YouTube APIで上位コメント取得 | YouTube API |
| ③ インサイト分析 | コメントから視聴者心理をクラスター化 | コメントのみ |
| ④ 動画の逆解析 | 動画の構成パターン・技法を抽出 | 動画台本のみ |
| ⑤ 構成案生成 | ③④を合流して完璧な構成案を一発生成 | ③④の結果 |
| 📝 レポート | 全工程の詳細をまとめてGitHubにPush | 全データ |

> **③と④は完全に独立したブランチ。** データソースが異なるため互いに干渉しません。

## 📄 出力

### 構成案に含まれるもの
- 動画タイトル案（3案＋根拠）
- サムネイルコンセプト（2案）
- パート別構成（目的・内容・尺・感情曲線・使用技法）
- 使用素材マッピング（インサイト×技法の対応表）
- 差別化ポイント
- リスクと対策

### パイプラインレポート
全工程で何を分析し、何を参照し、どう判断したかの詳細記録。GitHubにPushされます。

## 🗂 ファイル構成

```
content-pipeline/
├── SKILL.md                              ← スキル本体
├── README.md                             ← このファイル
├── LICENSE                               ← MIT License
├── .gitignore
├── resources/
│   └── prompts.md                        ← ③④⑤のプロンプト全文
└── scripts/
    └── fetch-youtube-comments.mjs        ← コメント取得ツール
```

## ⚙️ 前提条件

- [Antigravity](https://antigravity.dev) がインストール済み
- Node.js が利用可能
- 環境変数 `YOUTUBE_API_KEY` が設定済み
- NotebookLM MCP サーバーが接続済み

## 📝 ライセンス

MIT License
