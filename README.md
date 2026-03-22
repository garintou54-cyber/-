# 顔診断アプリ — デプロイ手順

## 必要なもの
- [Node.js](https://nodejs.org/) (v18以上)
- [GitHubアカウント](https://github.com/)
- [Vercelアカウント](https://vercel.com/)（無料）
- [Anthropic APIキー](https://console.anthropic.com/)

---

## ① ローカルで動作確認

```bash
# 1. このフォルダに入る
cd face-diagnosis

# 2. パッケージをインストール
npm install

# 3. 環境変数ファイルを作成
cp .env.local.example .env.local
# → .env.local を開いて ANTHROPIC_API_KEY に実際のキーを貼り付ける

# 4. 開発サーバー起動
npm run dev
# → http://localhost:3000 で確認
```

---

## ② GitHubにアップ

```bash
git init
git add .
git commit -m "first commit"
```

GitHubで新しいリポジトリを作成 → 表示されるコマンドで push

---

## ③ Vercelにデプロイ

1. [vercel.com](https://vercel.com) にログイン
2. **「Add New Project」** → GitHubリポジトリを選択
3. **「Environment Variables」** に以下を追加：
   - `ANTHROPIC_API_KEY` = `sk-ant-xxxxxxxx...`（実際のキー）
4. **「Deploy」** をクリック

数分後に `https://あなたのプロジェクト名.vercel.app` というURLが発行されます 🎉

---

## ファイル構成

```
face-diagnosis/
├── app/
│   ├── layout.js              # HTMLの骨格
│   ├── page.js                # トップページ
│   ├── FaceDiagnosis.jsx      # メインUI（カメラ・診断・結果表示）
│   └── api/
│       ├── diagnose/route.js  # Claude API呼び出し（サーバー側）
│       └── discord/route.js   # Discord Webhook送信（サーバー側）
├── .env.local.example         # 環境変数のテンプレート
├── next.config.js
└── package.json
```

APIキーとWebhook URLはサーバー側のコードに格納されているため、
ユーザーのブラウザからは見えません。
