# 島原大門邸 MEO投稿ジェネレーター
## セットアップ手順（初回のみ・担当者1名が実施）

---

## 全体の流れ

```
① GitHubにアップロード（3分）
　　↓
② Netlifyにデプロイ（3分）
　　↓
③ APIキーを設定（1分）
　　↓
④ NotionにURLを貼る（1分）
　　↓
✅ スタッフ全員がAPIキーなしで使える！
```

---

## Step 1 ── GitHubにアップロード

1. [github.com](https://github.com) でアカウント作成（無料）
2. 「New repository」→ リポジトリ名：`shimabara-meo` → Create
3. 「uploading an existing file」をクリック
4. このフォルダごとドラッグ＆ドロップ（`index.html` と `netlify/` フォルダ）
5. 「Commit changes」をクリック

---

## Step 2 ── Netlifyにデプロイ

1. [netlify.com](https://netlify.com) でアカウント作成（無料・Googleアカウントで可）
2. 「Add new site」→「Import an existing project」
3. 「GitHub」を選択 → `shimabara-meo` を選択
4. Build settings はそのままで「Deploy site」をクリック
5. 数分後に `https://xxxxxxxx.netlify.app` のようなURLが発行される

---

## Step 3 ── APIキーを設定（これだけ秘密情報）

1. Netlifyの管理画面 → 「Site configuration」→「Environment variables」
2. 「Add a variable」をクリック
3. 以下を入力して保存：
   - Key：`ANTHROPIC_API_KEY`
   - Value：`sk-ant-api03-xxxxxxxx`（Anthropicのコンソールで取得したAPIキー）
4. 「Deploys」→「Trigger deploy」→「Deploy site」で再デプロイ

> **APIキーの取得場所：** [console.anthropic.com/keys](https://console.anthropic.com/keys)

---

## Step 4 ── Notionに埋め込む

1. Notionの任意のページを開く
2. `/embed` と入力 → 「埋め込み」を選択
3. Step 2 で発行された URL（例：`https://shimabara-meo.netlify.app`）を貼り付け
4. 「リンクを埋め込む」をクリック

✅ これでスタッフ全員がNotionからAPIキーなしで使えます！

---

## 費用

| サービス | 費用 |
|---|---|
| GitHub | 無料 |
| Netlify | 無料（月100GB帯域・125,000関数呼び出しまで） |
| Anthropic API | 従量課金（投稿1件あたり約0.5〜1円程度） |

---

## ファイル構成

```
shimabara-meo/
├── index.html                    ← メイン画面
├── netlify.toml                  ← Netlify設定
└── netlify/
    └── functions/
        └── generate.js           ← APIキーを隠すサーバー関数
```
