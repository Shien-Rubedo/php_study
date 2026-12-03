### php,laravel学習全体マップ
>本稿は個人的なphp学習の全体ロードマップである。
>phpは動的型付け言語でありフレームワークなしでまともに全体を構造化するには適していない。そのためlaravelをもとにそれと合わせて全体構造を整理していく。
#### 全体構造
# PHP 文法構造 リンク＆早見インデックス


1. 基本ルール・データ型    [練習コード](./サンプルコード/php/基本ルール・データ型.php)
- 記述ルール   [解説](./解説/php/基本ルール・データ型/記述ルール.md)
    -  出力・デバッグ   [解説](./解説/php/基本ルール・データ型/出力・デバッグ.md)
    - 変数・定数   [解説](./解説/php/基本ルール・データ型/変数・定数.md)
    - データ型   [解説](./解説/php/基本ルール・データ型/データ型.md)
        - スカラー型
        - 複合型
        - 特殊型
    - 型変換   [解説](./解説/php/基本ルール・データ型/型変換.md)

2. 演算子   [練習コード](./サンプルコード/php/演算子.php)
    - 代入・算術演算子   [解説](./解説/php/演算子/代入・算術演算子.md)
    - 文字列演算子   [解説](./解説/php/演算子/文字列演算子.md)
    - 比較演算子   [解説](./解説/php/演算子/比較演算子.md)
    -論理演算子   [解説](./解説/php/演算子/論理演算子.md)
    - 配列演算子   [解説](./解説/php/演算子/配列演算子.md)
    - 三項・Null系演算子   [解説](./解説/php/演算子/三項・Null系演算子.md)
    - エラー制御・実行演算子   [解説](./解説/php/演算子/エラー制御・実行演算子.md)

3. 制御構文    [練習コード](./サンプルコード/php/制御構文.php)
    - 条件分岐   [解説](./解説/php/制御構文/条件分岐.md)
        - if / elseif / else
        - switch / case / default / break
        - match 式
    - 繰り返し   [解説](./解説/php/制御構文/繰り返し.md)
        - foreach
        - for
        - while / do-while
        - ループ制御
    - テンプレート用代替構文   [解説](./解説/php/制御構文/テンプレート用代替構文.md)

4. 配列    [練習コード](./サンプルコード/php/配列.php)
    - 配列の定義   [解説](./解説/php/配列/配列の定義.md)
    - 要素の操作   [解説](./解説/php/配列/要素の操作.md)
    - 主要な配列関数   [解説](./解説/php/配列/主要な配列関数.md)
        - 変換・抽出
        - 検索・判定
        - 結合・分割
        - ソート

5. 関数    [練習コード](./サンプルコード/php/関数.php)
    - 関数の定義と呼び出し   [解説](./解説/php/関数/関数の定義と呼び出し.md)
    - 引数の仕様   [解説](./解説/php/関数/引数の仕様.md)
        - 値渡しと参照渡し
        - デフォルト引数・可変長引数
        - 名前付き引数
    - 型宣言   [解説](./解説/php/関数/型宣言（Type%20Declarations）.md)
    - 基本型・クラス型・Nullable型   [解説](./解説/php/関数/基本型・クラス型・Nullable型.md)
    - ユニオン型・交差型   [解説](./解説/php/関数/ユニオン型・交差型.md)
    - 変数のスコープ   [解説](./解説/php/関数/変数のスコープ.md)
    - 無名関数・クロージャ・アロー関数   [解説](./解説/php/関数/無名関数・クロージャ・アロー関数.md)
        - 無名関数
        - アロー関数

6. オブジェクト指向プログラミング   [練習コード](./サンプルコード/php/オブジェクト指向プログラミング.php)
    - クラスの基本   [解説](./解説/php/オブジェクト指向プログラミング/クラスの基本.md)
    - 特殊変数・キーワード   [解説](./解説/php/オブジェクト指向プログラミング/特殊変数・キーワード.md)
    - コンストラクタ・デストラクタ   [解説](./解説/php/オブジェクト指向プログラミング/コンストラクタ・デストラクタ.md)
    - アクセス修飾子・修飾子   [解説](./解説/php/オブジェクト指向プログラミング/アクセス修飾子・修飾子.md)
    - 継承・抽象化・契約   [解説](./解説/php/オブジェクト指向プログラミング/継承・抽象化・契約.md)
        - 継承
        - 抽象クラス
        - インターフェース
    - トレイト   [解説](./解説/php/オブジェクト指向プログラミング/トレイト.md)
    - マジックメソッド   [解説](./解説/php/オブジェクト指向プログラミング/マジックメソッド.md)
    - オブジェクトの挙動   [解説](./解説/php/オブジェクト指向プログラミング/オブジェクトの挙動.md)
    - 属性 / アトリビュート   [解説](./解説/php/オブジェクト指向プログラミング/属性%20%20アトリビュート.md)
    - 列挙型 / Enum   [解説](./解説/php/オブジェクト指向プログラミング/列挙型%20%20Enum.md)

7. 名前空間とファイル分割   [練習コード](./サンプルコード/php/名前空間とファイル分割.php)
    - ファイル読み込み   [解説](./解説/php/名前空間とファイル分割/ファイル読み込み.md)
    - 名前空間   [解説](./解説/php/名前空間とファイル分割/名前空間.md)
    - インポート・エイリアス   [解説](./解説/php/名前空間とファイル分割/インポート・エイリアス.md)
    - オートロード   [解説](./解説/php/名前空間とファイル分割/オートロード.md)

8. エラーハンドリングと例外処理    [練習コード](./サンプルコード/php/エラーハンドリングと例外処理.php)
    - エラーレベルと設定   [解説](./解説/php/エラーハンドリングと例外処理/エラーレベルと設定.md)
    - 例外処理構文   [解説](./解説/php/エラーハンドリングと例外処理/例外処理構文.md)
    - 例外階層   [解説](./解説/php/エラーハンドリングと例外処理/例外階層.md)

9. Web開発・標準組込み機能    [練習コード](./サンプルコード/php/Web開発・標準組込み機能.php)
    - スーパーグローバル変数   [解説](./解説/php/Web開発・標準組込み機能/スーパーグローバル変数.md)
    - 文字列操作   [解説](./解説/php/Web開発・標準組込み機能/文字列操作.md)
    - JSON・シリアライズ   [解説](./解説/php/Web開発・標準組込み機能/JSON・シリアライズ.md)
    - 日付・時刻   [解説](./解説/php/Web開発・標準組込み機能/日付・時刻.md)
    - ファイルシステム操作   [解説](./解説/php/Web開発・標準組込み機能/ファイルシステム操作.md)
    - データベース接続標準   [解説](./解説/php/Web開発・標準組込み機能/データベース接続標準.md)

# PHP 文法構造 完全インデックス

* PHP（8.x系）の言語仕様・文法構造を体系的に網羅したインデックスです。

```text
■ 1. 基本ルール・データ型（言語の土台）
├── 記述ルール（<?php ... ?>, 終了タグ省略ルール, コメント // /* */ #）
├── 出力・デバッグ（echo, print, print_r, var_dump）
├── 変数・定数（\(var, 可変変数 \)\$var, const, define(), マジック定数 __DIR__ 等）
├── データ型
│   ├── スカラー型（int, float, string, bool）
│   ├── 複合型（array, object, callable, iterable）
│   └── 特殊型（null, resource）
└── 型変換（キャスト (int), (string), (array) / 厳格型モード declare(strict_types=1)）

■ 2. 演算子（計算・比較・結合）
├── 代入・算術演算子（=, +=, +, -, *, /, %, ** 累乗, ++, --）
├── 文字列演算子（. 連結, .= 連結代入）
├── 比較演算子（=== 厳密等価, !==, == 緩やかな比較, <, >, <=, >=, <=> 宇宙船）
├── 論理演算子（&&, ||, !, and, or, xor）
├── 配列演算子（+ 結合, === 一致）
├── 三項・Null系演算子（? :, ?: エルビス, ?? Null合体, ??= Null合体代入, ?-> Nullsafe）
└── エラー制御・実行演算子（@, バッククォート ``, instanceof）

■ 3. 制御構文（処理の分岐と繰り返し）
├── 条件分岐
│   ├── if / elseif / else
│   ├── switch / case / default / break
│   └── match 式（厳密比較・値を返す分岐 ※PHP 8.0〜）
├── 繰り返し（ループ）
│   ├── foreach（配列・イテレータの反復 ※キーと値の取得）
│   ├── for（回数指定ループ）
│   ├── while / do-while（条件ループ）
│   └── ループ制御（break, continue, goto）
└── テンプレート用代替構文（if(): ... endif;, foreach(): ... endforeach;）

■ 4. 配列（PHPで最も重要なデータ構造）
├── 配列の定義（短縮構文 [...], インデックス配列, 連想配列, 多次元配列）
├── 要素の操作（追加 \(arr[] =, 削除 unset(), 分割代入 [\)a, \(b] =, スプレッド ...\)arr）
└── 主要な配列関数
    ├── 変換・抽出（array_map, array_filter, array_reduce, array_column）
    ├── 検索・判定（in_array, array_key_exists, array_search）
    ├── 結合・分割（array_merge, array_slice, array_chunk, array_unique）
    └── ソート（sort, rsort, asort, ksort, usort）

■ 5. 関数（処理のカプセル化）
├── 関数の定義と呼び出し（function, return, void / never 戻り値）
├── 引数の仕様
│   ├── 値渡しと参照渡し（\(arg, &\)arg）
│   ├── デフォルト引数・可変長引数（...\$args）
│   └── 名前付き引数（func(name: 'value') ※PHP 8.0〜）
├── 型宣言（Type Declarations）
│   ├── 基本型・クラス型・Nullable型（?string）
│   └── ユニオン型（int|string）・交差型（A&B）
├── 変数のスコープ（ローカルスコープ, global, static 変数）
└── 無名関数・クロージャ・アロー関数
    ├── 無名関数（\(fn = function() use (\)x) { ... };）
    └── アロー関数（\$fn = fn(\(x) =>\)x * 2; ※自動キャプチャ）

■ 6. オブジェクト指向プログラミング（OOP）
├── クラスの基本（class, new, プロパティ, メソッド, クラス定数 const）
├── 特殊変数・キーワード（\$this, self::, static:: 遅延静的束縛, parent::）
├── コンストラクタ・デストラクタ（__construct, コンストラクタプロパティ昇格, __destruct）
├── アクセス修飾子・修飾子（public, protected, private, static, readonly）
├── 継承・抽象化・契約
│   ├── 継承（extends, オーバーライド, final による継承/上書き禁止）
│   ├── 抽象クラス（abstract class, abstract function）
│   └── インターフェース（interface, implements）
├── トレイト（trait, use, 衝突解決 insteadof / as）
├── マジックメソッド（__toString, __get, __set, __call, __invoke 等）
├── オブジェクトの挙動（クローン clone, オブジェクト比較 == と ===, 反復処理）
├── 属性 / アトリビュート（#[Attribute] メタデータ付与 ※PHP 8.0〜）
└── 列挙型 / Enum（enum, Pure Enum, Backed Enum ※PHP 8.1〜）

■ 7. 名前空間とファイル分割（大規模開発・フレームワーク基盤）
├── ファイル読み込み（require, require_once, include, include_once）
├── 名前空間（namespace, サブ名前空間, グローバル空間 \）
├── インポート・エイリアス（use, use ... as, グループuse宣言）
└── オートロード（spl_autoload_register, Composer PSR-4 規約）

■ 8. エラーハンドリングと例外処理
├── エラーレベルと設定（error_reporting, E_ERROR, E_WARNING, E_NOTICE）
├── 例外処理構文（try, catch, finally, throw）
└── 例外階層（Throwable インターフェース, Exception, Error）

■ 9. Web開発・標準組込み機能（実践領域）
├── スーパーグローバル変数（\(_GET,\)_POST, \(_REQUEST,\)_SERVER, \(_SESSION,\)_COOKIE, \(_FILES,\)_ENV）
├── 文字列操作（式展開 "{\$var}", ヒアドキュメント <<<EOT, explode, implode, trim, strlen, mb_strlen, str_contains, str_starts_with, str_ends_with, sprintf, preg_match, preg_replace）
├── JSON・シリアライズ（json_encode, json_decode, serialize, unserialize）
├── 日付・時刻（DateTime, DateTimeImmutable, DateInterval, DateTimeZone）
├── ファイルシステム操作（file_get_contents, file_put_contents, fopen, fread, fwrite, fclose, file_exists, is_dir）
└── データベース接続標準（PDO: プリペアドステートメント, トランザクション, フェッチモード）
```

# Laravel（11〜12系）MVC役割別・リンクインデックス

* 開発者が触る領域を **MVCの役割別** に整理した2階層インデックスです。
* 各フォルダの役割と代表的な格納ファイルを記載しています。


### ■ 【入口】Routing（URLと処理の紐付け）
>[routes/の解説](./解説/ララベル/【入口】Routing（URLと処理の紐付け）/routesの解説.md)  [練習コード](./サンプルコード/ララベル/【入口】Routing（URLと処理の紐付け）/routesの練習.php)
```text
routes/
├── web.php                       # Web画面のURL定義（ブラウザアクセス用）
├── api.php                       # APIのURL定義（JSON返却・SPA連携用）
└── console.php                   # 定期実行スケジュール・Artisanコマンド定義
```
### ■ 【M】Model（データ操作・ビジネスロジック・DB定義）
>[app/Models/の解説](./解説/ララベル/【M】Model（データ操作・ビジネスロジック・DB定義）/appModelsの解説.md)    [練習コード](./サンプルコード/ララベル/【M】Model（データ操作・ビジネスロジック・DB定義）/appModelsの練習.php)
```text
app/Models/
└── User.php                      # DBテーブル操作、リレーション、アクセサ定義（各テーブル分作成）
```
>[database/の解説](./解説/ララベル/【M】Model（データ操作・ビジネスロジック・DB定義）/databaseの解説.md)    [練習コード](./解説/ララベル/【M】Model（データ操作・ビジネスロジック・DB定義）/databaseの解説.php)
```text
database/
├── migrations/                   # テーブル作成・カラム変更の設計図
├── seeders/                      # 初期データ・マスタデータ投入処理
└── factories/                    # テスト・開発用ダミーデータ生成定義
```
### ■ 【V】View（画面表示・UIコンポーネント・フロント資産）
>[resources/views/の解説](./解説/ララベル/【V】View（画面表示・UIコンポーネント・フロント資産）/resourcesviewsの解説.md)    [練習コード](./サンプルコード/ララベル/【V】View（画面表示・UIコンポーネント・フロント資産）/resourcesviewsの練習.php)
```text
resources/views/
├── layouts/                      # 全画面共通の枠組み（ヘッダー・フッター等）
├── components/                   # 再利用するUIパーツのHTML（ボタン・入力欄等）
└── welcome.blade.php             # 各機能の画面テンプレート（例: posts/index.blade.php）
```
>[resources/の解説](./解説/ララベル/【V】View（画面表示・UIコンポーネント・フロント資産）/resourcesの解説.md)   [練習コード](./サンプルコード/ララベル/【V】View（画面表示・UIコンポーネント・フロント資産）/resourcesの練習.php)
```text
resources/
├── css/                          # スタイルシート（app.css）
└── js/                           # フロントエンドJS（app.js）
```
>[app/View/の解説](./解説/ララベル/【V】View（画面表示・UIコンポーネント・フロント資産）/appViewの解説.md)  [練習コード](./サンプルコード/ララベル/【V】View（画面表示・UIコンポーネント・フロント資産）/appViewの練習.php)
```text
app/View/
└── Components/                   # UIコンポーネントの裏側のデータ整形ロジック（PHP）
```
### ■ 【C】Controller（リクエスト受付・入力検証・処理の振り分け）
>[app/Http/の解説](./解説/ララベル/【C】Controller（リクエスト受付・入力検証・処理の振り分け）/appHttpの解説.md)    [練習コード](./サンプルコード/ララベル/【C】Controller（リクエスト受付・入力検証・処理の振り分け）/appHttpの練習.php)
```text
app/Http/
├── Controllers/                  # リクエストを受け取り、ModelとViewを繋ぐ制御役
├── Requests/                     # フォーム入力値のバリデーション（検証）ルール
└── Middleware/                   # ログイン確認・権限チェック等の共通前処理
```
### ■ 【補助・共通基盤】ビジネスロジック分割・非同期・設定
>[app/の解説](./解説/ララベル/【補助・共通基盤】ビジネスロジック分割・非同期・設定/appの解説.md)    [練習コード](./サンプルコード/ララベル/【補助・共通基盤】ビジネスロジック分割・非同期・設定/appの練習.php)
```text
app/
├── Policies/                     # 「本人のみ編集可」などの認可（権限）ルール
├── Mail/                         # 送信メールの件名・データ定義
├── Notifications/                # メール・Slack・DB通知処理
├── Jobs/                         # 時間のかかる処理の非同期（キュー）実行
├── Events/                       # 処理のトリガーとなるイベント定義
├── Listeners/                    # イベント発生時に実行される後続処理
├── Console/Commands/             # バッチ処理用の独自コマンド
└── Providers/                    # アプリ全体の初期設定・DI（依存性注入）設定
```
>[bootstrap/の解説](./解説/ララベル/【補助・共通基盤】ビジネスロジック分割・非同期・設定/bootstrapの解説.md)    [練習コード](./サンプルコード/ララベル/【補助・共通基盤】ビジネスロジック分割・非同期・設定/bootstrapの練習.php)
```text
bootstrap/
└── app.php                       # ルーティング・ミドルウェア・例外処理の全体設定
```
>[config/の解説](./解説/ララベル/【補助・共通基盤】ビジネスロジック分割・非同期・設定/configの解説.md)  [練習コード](./サンプルコード/ララベル/【補助・共通基盤】ビジネスロジック分割・非同期・設定/configの練習.php)
```text
config/
├── app.php                       # アプリ基本設定（タイムゾーン・言語など）
├── auth.php                      # 認証・ログイン設定
├── database.php                  # DB接続設定
└── filesystems.php               # 画像・ファイルの保存先設定
```
>[tests/の解説](./解説/ララベル/【補助・共通基盤】ビジネスロジック分割・非同期・設定/testsの解説.md)    [練習コード](./サンプルコード/ララベル/【補助・共通基盤】ビジネスロジック分割・非同期・設定/testsの練習.php)
```text
tests/
├── Feature/                      # 画面遷移・API動作の結合テスト
└── Unit/                         # メソッド単位の単体テスト
```

### MVC処理の流れ（インデックス早見表）
1. **Routing** (`routes/web.php`) でURLを受け取る
2. **Controller** (`app/Http/Controllers/`) が **Request** (`app/Http/Requests/`) で入力をチェックする
3. **Controller** が **Model** (`app/Models/`) にデータの取得・保存を依頼する
4. **Controller** が取得したデータを **View** (`resources/views/`) に渡してHTMLを生成し、画面に返す

# Laravel（11〜12系）ディレクトリ・ファイル構成(追加ディレクトリ・ファイル含む)

* **`[+開発で追加]`**：開発の進行に伴い `php artisan make:...` コマンドや初期セットアップ等で追加されるディレクトリ・ファイル

```text
laravel-project/
├── app/                          # アプリケーションのコアロジック
│   ├── Console/                  # [+開発で追加]
│   │   └── Commands/             # [+開発で追加] 自作のArtisanコマンド (make:command)
│   ├── Events/                   # [+開発で追加] イベントクラス (make:event)
│   ├── Exceptions/               # [+開発で追加] カスタム例外クラス (make:exception)
│   ├── Http/
│   │   ├── Controllers/
│   │   │   └── Controller.php    # コントローラーの基底クラス（C：Controller）
│   │   ├── Middleware/           # [+開発で追加] リクエスト前後の共通処理 (make:middleware)
│   │   └── Requests/             # [+開発で追加] バリデーション専用クラス (make:request)
│   ├── Jobs/                     # [+開発で追加] 非同期・キュー処理 (make:job)
│   ├── Listeners/                # [+開発で追加] イベント発生時の処理 (make:listener)
│   ├── Mail/                     # [+開発で追加] メール送信クラス (make:mail)
│   ├── Models/
│   │   └── User.php              # データベースのテーブルと紐づくモデル（M：Model）
│   ├── Notifications/            # [+開発で追加] メールやSlack等への通知 (make:notification)
│   ├── Policies/                 # [+開発で追加] 認可（権限チェック）ロジック (make:policy)
│   ├── Providers/
│   │   └── AppServiceProvider.php # アプリケーションの初期設定やサービス登録
│   ├── Rules/                    # [+開発で追加] カスタムバリデーションルール (make:rule)
│   └── View/                     # [+開発で追加] Bladeコンポーネントのロジック用（※画面HTMLではない）
│       └── Components/           # [+開発で追加] (make:component)
│
├── bootstrap/                    # フレームワークの起動処理・キャッシュ
│   ├── cache/
│   │   └── .gitignore
│   ├── app.php                   # アプリ起動・ルーティング・ミドルウェア設定（※10までのKernelの役割）
│   └── providers.php             # 読み込むサービスプロバイダの一覧
│
├── config/                       # 各種設定ファイル群（※必要に応じて config:publish で追加可能）
│   ├── app.php
│   ├── auth.php
│   ├── cache.php
│   ├── database.php
│   ├── filesystems.php
│   ├── logging.php
│   ├── mail.php
│   ├── queue.php
│   ├── services.php
│   └── session.php
│
├── database/                     # データベースの構築・初期データ関連
│   ├── factories/
│   │   └── UserFactory.php       # テスト用のダミーデータ生成定義
│   ├── migrations/               # テーブル作成・変更の履歴ファイル
│   │   ├── 0001_01_01_000000_create_users_table.php
│   │   ├── 0001_01_01_000001_create_cache_table.php
│   │   └── 0001_01_01_000002_create_jobs_table.php
│   ├── seeders/
│   │   └── DatabaseSeeder.php    # 初期データ投入用クラス
│   ├── .gitignore
│   └── database.sqlite           # デフォルトのSQLiteデータベースファイル
│
├── lang/                         # [+開発で追加] 多言語化・エラーメッセージの日本語化 (lang:publish)
│
├── public/                       # Web公開ディレクトリ（ブラウザから直接アクセス可能）
│   ├── build/                    # [+開発で追加] npm run build で生成される本番用CSS/JS
│   ├── storage/                  # [+開発で追加] storage:link で作成される公開ファイルへのリンク
│   ├── .htaccess
│   ├── favicon.ico
│   ├── index.php                 # すべてのリクエストが最初に通るエントリポイント
│   └── robots.txt
│
├── resources/                    # コンパイル前のフロントエンド資産・画面テンプレート
│   ├── css/
│   │   └── app.css               # ビルド前のCSSファイル
│   ├── js/
│   │   ├── app.js                # ビルド前のJavaScriptファイル
│   │   └── bootstrap.js          # AxiosなどのJS初期設定
│   └── views/                    # 画面表示用テンプレート（V：View）
│       ├── components/           # [+開発で追加] BladeコンポーネントのHTML側
│       ├── layouts/              # [+開発で追加] 共通レイアウト（ヘッダー・フッター等）※慣習的によく作る
│       └── welcome.blade.php
│
├── routes/                       # URLと処理（コントローラー等）を結びつけるルーティング
│   ├── api.php                   # [+開発で追加] API用ルーティング (install:api で追加)
│   ├── channels.php              # [+開発で追加] ブロードキャスト用 (install:broadcasting で追加)
│   ├── console.php               # Artisanコマンド・スケジュール定義
│   └── web.php                   # Webブラウザ向けのURLルーティング定義
│
├── storage/                      # アプリが生成する一時ファイル・ログ・アップロード画像など
│   ├── app/
│   │   ├── private/
│   │   │   └── .gitignore
│   │   └── public/
│   │       └── .gitignore
│   ├── framework/
│   │   ├── cache/
│   │   │   ├── data/
│   │   │   │   └── .gitignore
│   │   │   └── .gitignore
│   │   ├── sessions/
│   │   │   └── .gitignore
│   │   ├── testing/
│   │   │   └── .gitignore
│   │   └── views/
│   │       └── .gitignore
│   └── logs/
│       └── .gitignore            # ここに laravel.log（エラーログ）が自動生成される
│
├── tests/                        # 自動テスト（PHPUnit / Pest）
│   ├── Feature/                  # 機能テスト
│   │   └── ExampleTest.php
│   ├── Unit/                     # 単体テスト
│   │   └── ExampleTest.php
│   └── TestCase.php
│
├── vendor/                       # Composerパッケージ（自動生成）
├── node_modules/                 # npmパッケージ（自動生成）
│
├── .editorconfig
├── .env                          # 環境ごとの機密情報（DBパスワード、APIキーなど）
├── .env.example
├── .gitattributes
├── .gitignore
├── artisan                       # Laravel専用のCLIコマンド実行ファイル
├── composer.json                 # PHPの依存パッケージ管理
├── composer.lock
├── package.json                  # フロントエンドの依存パッケージ管理
├── phpunit.xml
├── README.md
└── vite.config.js                # フロントエンドビルドツール（Vite）の設定
```

### 押さえておきたい最新構成のポイント
* **`app/View/Components` と `resources/views/components` の違い**
  パーツ化したUI（ボタンやカードなど）を作るコマンド（`make:component`）を実行すると、データ処理のPHPクラスは `app/View/Components/` に、見た目のHTML（Blade）は `resources/views/components/` に分かれて生成されます。
* **Laravel 10の資料を読む際の読み替え**
  10の資料で `app/Http/Kernel.php` に書く指示が出てきたら、最新版では **`bootstrap/app.php`** に書く、と読み替えればスムーズに進められます。


# Laravel（11〜12系）初期ディレクトリ・ファイル構成

* プロジェクト作成直後（デフォルト状態）のディレクトリ・ファイル構成です。
* `vendor/` と `node_modules/` は膨大なファイル数になるため階層のみ記載しています。

```text
laravel-project/
├── app/                          # アプリケーションのコアロジック（MとCの本体）
│   ├── Http/
│   │   └── Controllers/
│   │       └── Controller.php    # すべてのコントローラーの基底クラス（C：Controller）
│   ├── Models/
│   │   └── User.php              # データベースのテーブルと紐づくモデル（M：Model）
│   └── Providers/
│       └── AppServiceProvider.php # アプリケーションの初期設定やサービス登録
│
├── bootstrap/                    # フレームワークの起動処理・キャッシュ
│   ├── cache/
│   │   └── .gitignore
│   ├── app.php                   # Laravelアプリの起動・ルーティング・ミドルウェア設定
│   └── providers.php             # 読み込むサービスプロバイダの一覧
│
├── config/                       # 各種設定ファイル群
│   ├── app.php                   # アプリ名、タイムゾーン、言語などの基本設定
│   ├── auth.php                  # 認証・ログイン関連の設定
│   ├── cache.php                 # キャッシュドライバの設定
│   ├── database.php              # MySQLやSQLiteなどのDB接続設定
│   ├── filesystems.php           # ファイル保存先（ローカル、S3など）の設定
│   ├── logging.php               # ログ出力の設定
│   ├── mail.php                  # メール送信の設定
│   ├── queue.php                 # キュー（非同期処理）の設定
│   ├── services.php              # 外部サービス（AWS、Stripeなど）のAPIキー設定
│   └── session.php               # セッション管理の設定
│
├── database/                     # データベースの構築・初期データ関連
│   ├── factories/
│   │   └── UserFactory.php       # テスト用のダミーデータ生成定義
│   ├── migrations/               # テーブル作成・変更の履歴ファイル
│   │   ├── 0001_01_01_000000_create_users_table.php
│   │   ├── 0001_01_01_000001_create_cache_table.php
│   │   └── 0001_01_01_000002_create_jobs_table.php
│   ├── seeders/
│   │   └── DatabaseSeeder.php    # 初期データ投入用クラス
│   ├── .gitignore
│   └── database.sqlite           # デフォルトのSQLiteデータベースファイル
│
├── public/                       # Web公開ディレクトリ（ブラウザから直接アクセス可能）
│   ├── .htaccess                 # Apache用のURL書き換え設定
│   ├── favicon.ico               # ファビコン
│   ├── index.php                 # すべてのリクエストが最初に通るエントリポイント
│   └── robots.txt                # 検索エンジンのクローラー制御
│
├── resources/                    # コンパイル前のフロントエンド資産・画面テンプレート
│   ├── css/
│   │   └── app.css               # ビルド前のCSSファイル
│   ├── js/
│   │   ├── app.js                # ビルド前のJavaScriptファイル
│   │   └── bootstrap.js          # AxiosなどのJS初期設定
│   └── views/
│       └── welcome.blade.php     # 画面表示用テンプレート（V：View）
│
├── routes/                       # URLと処理（コントローラー等）を結びつけるルーティング
│   ├── console.php               # Artisanコマンドの定義
│   └── web.php                   # Webブラウザ向けのURLルーティング定義
│
├── storage/                      # アプリが生成する一時ファイル・ログ・アップロード画像など
│   ├── app/
│   │   ├── private/
│   │   │   └── .gitignore
│   │   └── public/               # 公開用アップロードファイルの保存先
│   │       └── .gitignore
│   ├── framework/                # フレームワーク内部のキャッシュやセッションデータ
│   │   ├── cache/
│   │   │   ├── data/
│   │   │   │   └── .gitignore
│   │   │   └── .gitignore
│   │   ├── sessions/
│   │   │   └── .gitignore
│   │   ├── testing/
│   │   │   └── .gitignore
│   │   └── views/
│   │       └── .gitignore
│   └── logs/                     # エラーログなどの出力先（laravel.logがここにできる）
│       └── .gitignore
│
├── tests/                        # 自動テスト（PHPUnit / Pest）
│   ├── Feature/                  # 機能テスト（HTTPリクエストを通したテスト）
│   │   └── ExampleTest.php
│   ├── Unit/                     # 単体テスト（メソッド単位のテスト）
│   │   └── ExampleTest.php
│   └── TestCase.php              # テストの基底クラス
│
├── vendor/                       # ComposerでインストールされたPHPライブラリ群（自動生成）
├── node_modules/                 # npmでインストールされたJSライブラリ群（自動生成）
│
├── .editorconfig                 # エディタのインデントや改行コードの統一設定
├── .env                          # 環境ごとの機密情報（DBパスワード、APIキーなど）
├── .env.example                  # .envのテンプレートファイル
├── .gitattributes                # Gitの属性設定
├── .gitignore                    # Gitの管理対象外にするファイル一覧
├── artisan                       # Laravel専用のCLIコマンド実行ファイル
├── composer.json                 # PHPの依存パッケージ管理ファイル
├── composer.lock                 # PHPパッケージのバージョン固定ファイル
├── package.json                  # フロントエンド（JS/CSS）の依存パッケージ管理ファイル
├── phpunit.xml                   # 自動テストの実行設定
├── README.md                     # プロジェクトの説明ドキュメント
└── vite.config.js                # フロントエンドビルドツール（Vite）の設定
```

# Laravel（11〜12系）開発者が主に記述・編集するディレクトリ構成

* 実際の開発において**開発者が新規作成・コード記述・設定編集を行う部分**のみを抽出しています。
* `vendor/`、`node_modules/`、`storage/` 内のキャッシュ・ログ等の自動生成領域は除外しています。
* **`[★メイン開発領域]`**：日々の機能実装で最も頻繁にコードを書く場所です。

```text
laravel-project/
├── app/                          # ★メイン開発領域：バックエンドのビジネスロジック
│   ├── Console/Commands/         # バッチ処理・定期実行コマンド
│   ├── Events/                   # イベント定義（処理のトリガー）
│   ├── Exceptions/               # 独自の例外（エラー）処理
│   ├── Http/
│   │   ├── Controllers/          # 【C】画面やAPIのリクエストを受け取り処理を振り分ける
│   │   ├── Middleware/           # ログインチェックやアクセス制限などの共通処理
│   │   └── Requests/             # フォーム入力値のバリデーション（検証）ルール
│   ├── Jobs/                     # メール大量送信などの非同期（バックグラウンド）処理
│   ├── Listeners/                # イベント発生時に実行される処理
│   ├── Mail/                     # 送信メールの件名・本文データ定義
│   ├── Models/                   # 【M】DBテーブルとのデータやり取り・リレーション定義
│   ├── Notifications/            # メール・Slack・DBなどへの通知処理
│   ├── Policies/                 # 「自分の投稿だけ編集できる」等の権限認可ロジック
│   ├── Providers/
│   │   └── AppServiceProvider.php # アプリ全体の初期設定や依存性の注入（DI）設定
│   ├── Rules/                    # 独自のバリデーションルール
│   └── View/Components/          # UIコンポーネント（パーツ）の裏側のデータ処理
│
├── bootstrap/
│   └── app.php                   # ルーティング読み込み、ミドルウェア・例外処理の全体設定
│
├── config/                       # 各種設定ファイル（必要に応じて値を変更・追記）
│   ├── app.php                   # タイムゾーン（Asia/Tokyo）や言語（ja）などの変更
│   ├── auth.php                  # 認証方式やログインモデルの変更
│   ├── database.php              # DB接続設定の調整
│   ├── filesystems.php           # 画像保存先（local / public / s3）の設定
│   └── services.php              # 外部API（Stripe, Google等）のキー紐付け設定
│
├── database/                     # データベースの構造定義とテストデータ作成
│   ├── factories/                # テスト・開発用のダミーデータ生成ルール
│   ├── migrations/               # ★テーブル作成・カラム追加の設計図（SQLの代わり）
│   └── seeders/                  # マスタデータ等の初期データ投入処理
│
├── lang/                         # エラーメッセージや画面文言の日本語化ファイル
│
├── public/                       # ブラウザから直接アクセスされる静的ファイル置き場
│   └── favicon.ico               # ファビコンやOGP画像など、ビルド不要な静的画像
│
├── resources/                    # ★メイン開発領域：画面・フロントエンド実装
│   ├── css/
│   │   └── app.css               # スタイルシート（Tailwind CSS等）
│   ├── js/
│   │   └── app.js                # フロントエンドのJavaScript処理
│   └── views/                    # 【V】実際にブラウザに表示されるHTMLテンプレート（.blade.php）
│       ├── components/           # 再利用するUIパーツ（ボタン、入力欄、カード等）のHTML
│       ├── layouts/              # 全ページ共通の枠組み（ヘッダー、ナビゲーション、フッター）
│       └── （各画面フォルダ）/    # 機能ごとの画面ファイル（例: posts/index.blade.php）
│
├── routes/                       # ★メイン開発領域：URLと処理の紐付け
│   ├── api.php                   # API用のエンドポイントURL定義（/api/...）
│   ├── console.php               # 定期実行（スケジュール）のタイミング設定
│   └── web.php                   # Web画面のURL定義（ブラウザでアクセスするURL）
│
├── tests/                        # 自動テストコードの記述
│   ├── Feature/                  # 画面遷移やAPIの動作確認テスト（メインで書くテスト）
│   └── Unit/                     # 関数やクラス単体のロジックテスト
│
└── .env                          # ★環境設定（DB接続情報、APIキー、DEBUGモード切替など）
```

### 開発の基本フロー（コードを書く順番のイメージ）
機能を追加する際は、基本的に以下の順番でファイルを編集・作成していきます。

1. **`database/migrations/`** でテーブル（データの入れ物）を作る
2. **`app/Models/`** でデータの扱い方やテーブル同士の繋がりを書く
3. **`routes/web.php`** でURLを決める
4. **`app/Http/Requests/`** で入力チェック（バリデーション）を書く
5. **`app/Http/Controllers/`** でデータ取得・保存などの処理を書く
6. **`resources/views/`** で画面（HTML）を作る
