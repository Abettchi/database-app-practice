# database-app-practice

## 概要
COACHTECH 教材 Tutorial 9-3「データベース操作ハンズオン演習」で作成した成果物です。
マイグレーションで `products` テーブルを作成し、シーダーでテストデータ（商品5件）を投入したうえで、クエリビルダ（`DB` ファサード）を使ってデータを取得し、商品一覧ページ（`/products`）に表示させました。

## 使用技術
- PHP 8.5.13
- Laravel 10.50.5
- MySQL
- マイグレーション、シーダー
- クエリビルダ（`DB` ファサード）
- Docker / Laravel Sail

## 学んだこと
- マイグレーション（テーブル作成）→シーダー（テストデータ投入）→クエリビルダ（データ取得・表示）の一連の流れ
- ファサード（'Facade'）は、裏側の複雑な処理を'DB::table(...)'のように短く呼び出すための仕組みであり、'use Illuminate\Support\Facades\DB;`'でインポートして使うこと
- 'tinker'を使ったデータの確認方法（出力末尾に`:`が出た時は`Enter`/`Space`で続きを表示、`q`で終了）と、エラー画面のファイル名・行番号を見てタイプミス（`update_at`、`pubric`、`%`、`});`の消し残りなど）を１つずつ解消する手順

## 動作確認
1. プロジェクト直下で Docker コンテナを起動する
   ```bash
   sail up -d
2. マイグレーションとシーダーを実行する
   sail artisan migrate
   sail artisan db:seed --class=ProductSeeder
3. （任意）tinker で商品が5件登録されていることを確認する
   sail artisan tinker --execute="echo \Illuminate\Support\Facades\DB::table('products')->count() . PHP_EOL;"
4. ブラウザで http://localhost/products にアクセスし、登録した商品データ5件（ノートPC・マウス・キーボード・デスク・チェア）が表示されることを確認する