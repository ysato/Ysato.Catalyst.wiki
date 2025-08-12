# Catalyst

## 動作環境

* PHP（8.2〜8.4）
* Laravel（11、12）

### 推奨ツール（必須ではない）

| Tool | Description |
| --- | --- |
| [Just](https://github.com/casey/just) | コマンドランナー |
| [Docker](https://www.docker.com/ja-jp/) | 仮想環境 |
| [PhpStorm](https://www.jetbrains.com/ja-jp/phpstorm/) | IDE |

## 何ができるの？

### 静的解析

#### 静的解析とは

> 実行ファイルを実行することなく解析を行うこと [*1](#static-analysis) 

**→　PHPのコードに対して、プログラムを実行せずに解析を行い、問題点を洗い出すこと**

#### Catalystで取り扱う静的解析ツールの一覧

| Tool | Description |
| --- | --- |
| [PHPMD](https://github.com/phpmd/phpmd) | コードの複雑性を評価し、指摘してくれる |
| [PHPStan](https://github.com/phpstan/phpstan) | バグや非推奨コードの発見 |
| [Psalm](https://github.com/vimeo/psalm) | エラーやセキュリティの脆弱性を見つける |
| [PHP_CodeSniffer](https://github.com/squizlabs/PHP_CodeSniffer) | PHPのリンター [*2](#linter) |
| [Spectral](https://github.com/stoplightio/spectral) | OpenAPI Specのリンター [*2](#linter) |

### 動的解析

#### 動的解析とは

> プログラムを実行して解析を行うこと [*3](#dynamic-analysis)

#### Catalystで取り扱う動的解析ツールの一覧

| Tool | Description |
| --- | --- |
| [PHPUnit](https://github.com/sebastianbergmann/phpunit) | テスティングフレームワーク（主に単体テスト用） |
| [Laravel OpenAPI Validator](https://github.com/kirschbaum-development/laravel-openapi-validator) | OpenAPI Specに準拠しているか検証する |
| [Spectator](https://github.com/ysato/Ysato.Spectator) | OpenAPI Specのカバレッジ [*4](#coverage) を測定・可視化する |
| [PCOV](https://github.com/krakjoe/pcov) | コードカバレッジ [*4](#coverage) を測定・可視化する |
| [Xdebug](https://github.com/xdebug/xdebug) | ステップごとのデバッグやプロファイリングなどの開発支援 |


### 開発補助

#### Catalystで取り扱う動的解析ツールの一覧

| Tool | Description |
| --- | --- |
| [IDE Helper Generator for Laravel](https://github.com/barryvdh/laravel-ide-helper) | IDEが正確な補完機能を提供できるようにヘルパーファイルを生成する |
| [act](https://github.com/nektos/act) | ローカルでGithub Actionsを実行する |

### その他Catalystに含まれるもの

* GitHub ActionsによるCIのテンプレート
* GitHubルールセットのテンプレート
  * プルリクエストはレビューがないとマージ禁止、などの一般的なルールセットを用意

***


* <a name="static-analysis">*1</a> [静的コード解析（wikipedia）](https://ja.wikipedia.org/wiki/%E9%9D%99%E7%9A%84%E3%82%B3%E3%83%BC%E3%83%89%E8%A7%A3%E6%9E%90)
* <a name="linter">*2</a> [lint（wikipedia）](https://ja.wikipedia.org/wiki/Lint)
  * 構文エラーや潜在的なバグ、コーディングスタイルの違反などを検出する
* <a name="dynamic-analysis">*3</a> [動的プログラム解析（wikipedia）
](https://ja.wikipedia.org/wiki/%E5%8B%95%E7%9A%84%E3%83%97%E3%83%AD%E3%82%B0%E3%83%A9%E3%83%A0%E8%A7%A3%E6%9E%90)
* <a name="coverage">*4</a> [コード網羅率（wikipedia）
](https://ja.wikipedia.org/wiki/%E3%82%B3%E3%83%BC%E3%83%89%E7%B6%B2%E7%BE%85%E7%8E%87)