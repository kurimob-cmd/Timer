# 料理の工程タイマー / Cooking Step Timer

## アプリ / App

**[アプリを開く / Open the app](https://kurimob-cmd.github.io/Timer/)**

日本語と英語を切り替えて使える、料理の工程タイマーです。
A cooking timer with a Japanese / English language switch.

## Features / 機能

- 日本語 / English の表示切り替え（言語設定は端末に保存）
- 複数レシピの登録・切り替え・複製・削除 / Create, switch, duplicate, and delete recipes
- 工程の追加・編集・削除・上下移動 / Add, edit, delete, and reorder steps
- 分単位のカウントダウンと手動工程 / Minute-based countdowns and manual steps
- タイマーの一時停止・再開、工程スキップ / Pause, resume, and skip steps
- レシピ名・メモの端末内保存 / Save recipe names and notes on this device
- URLによるレシピ共有 / Share recipes with a URL
- 土鍋ごはんのサンプルレシピ / Donabe rice sample recipe

## GitHub Pagesで公開する / Deploy with GitHub Pages

1. リポジトリの **Settings → Pages** を開く / Open **Settings → Pages**
2. **Build and deployment** の Source で **GitHub Actions** を選択 / Set Source to **GitHub Actions**
3. mainブランチへのpush後、Actionsの実行が完了すると公開されます / The app is deployed after the GitHub Actions workflow completes for a push to `main`.

## サンプルについて / About the sample

土鍋ごはんの「弱火10分・蒸らし15分」は初期サンプル値です。米の量、土鍋、火力に応じて調整してください。

The donabe rice sample uses 10 minutes on low heat and 15 minutes to steam. Adjust these example timings to suit your rice quantity, pot, and heat source.

## 技術 / Technology

HTML / CSS / JavaScriptのみ。ビルド工程・バックエンド不要です。

Built with HTML, CSS, and JavaScript. No build step or backend is required.
