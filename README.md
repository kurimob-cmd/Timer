# 料理の工程タイマー

## アプリ
**[料理の工程タイマーを開く](https://kurimob-cmd.github.io/Timer/)**


料理の工程を自由に登録し、時間指定のカウントダウンと手動工程を組み合わせて使える、GitHub Pages対応のWebアプリです。

## Features
- 工程の追加・編集・削除・上下移動
- 分単位のカウントダウンと手動工程
- タイマーの一時停止・再開、工程スキップ
- 複数レシピの登録・切り替え・複製・削除
- レシピ名・メモの端末内保存（localStorage）
- URLによるレシピ共有
- 土鍋ごはんのサンプルレシピ

## GitHub Pagesで公開する
1. GitHubリポジトリの **Settings → Pages** を開く
2. **Build and deployment** の Source で **GitHub Actions** を選択
3. mainブランチへのpush後、Actionsの実行が完了すると公開されます

## サンプルについて
土鍋ごはんの「弱火10分・蒸らし15分」は初期サンプル値です。米の量、土鍋、火力に応じて調整してください。

## 技術
HTML / CSS / JavaScriptのみ。ビルド工程・バックエンド不要です。