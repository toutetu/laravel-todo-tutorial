# Laravel ToDo アプリ（学習用）

Laravel 9 の入門教材に沿って作成した ToDo アプリです。教材を終えたあと、操作ログの機能を追加しました。

- 作成期間：2024年6月〜9月
- 構成：PHP 8.2 / Laravel 9 / MySQL 5.7 / nginx / Docker

## 機能

### 教材の範囲（2024年6月〜7月）

- フォルダの一覧・作成・編集・削除
- タスクの一覧・作成・編集・削除（状態・期限日）
- 会員登録、ログイン、ログアウト、パスワードの再設定
- ほかのユーザーのフォルダにアクセスできないようにする制御（ポリシー）
- 入力チェック（フォームリクエスト）と、そのテスト
- エラーページ（403・404・500）

### 教材のあとに追加した機能（2024年9月）

操作ログ（[spatie/laravel-activitylog](https://github.com/spatie/laravel-activitylog) を使用）

- フォルダ・タスクの作成、更新、削除を記録
- ログイン、ログアウトを記録
- リクエストごとに、ユーザー・URL・メソッドを記録（ミドルウェア）
- ログの一覧画面（`/log`、10件ごとにページ送り）

## 起動方法

Docker が必要です。

```bash
docker compose up -d --build
docker compose exec php bash

# ここからはコンテナの中
cd Laravel9TaskList
composer install
cp .env.example .env
php artisan key:generate
php artisan migrate --seed
```

- アプリ：http://localhost
- phpMyAdmin：http://localhost:8080
- MailHog（送信メールの確認）：http://localhost:8025

## 参考にした教材

- eguchi244「[Laravel入門 - Laravelを使ってみよう!](https://zenn.dev/eguchi244_dev/books/laravel-tutorial-books)」（Zenn）
