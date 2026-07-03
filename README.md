# AI秘書型タスク管理アプリ v3

プロジェクト機能つきの、1ファイル完結型タスク管理アプリです。

## この版について

- `index.html` だけで動きます。
- サーバー側のデータベースは使っていません。
- 入力データは、利用者自身のブラウザ内の `localStorage` に保存されます。
- Gemini APIキーなどの外部APIキーは含めていません。

## GitHubにアップする方法

1. GitHubで新しいリポジトリを作成します。
2. このフォルダ内のファイルを、リポジトリの直下にアップロードします。
3. GitHub Pagesで公開する場合は、以下を設定します。

```text
Settings
→ Pages
→ Build and deployment
→ Source: Deploy from a branch
→ Branch: main
→ Folder: /root
→ Save
```

数分後、GitHub PagesのURLが表示されます。

## NetlifyでGitHub連携する場合

NetlifyでGitHubリポジトリを選択し、以下の設定にします。

```text
Build command: 空欄
Publish directory: .
```

`netlify.toml` も同梱しているため、基本的にはそのままデプロイできます。

## ファイル構成

```text
index.html      アプリ本体
README.md       説明ファイル
.gitignore      GitHubに不要なファイルを上げないための設定
.nojekyll       GitHub Pages用
netlify.toml    Netlify公開用設定
```

## 注意

このアプリはブラウザ内保存です。別端末・別ブラウザではデータは共有されません。
