![image](https://github.com/matsuoinstitute/chatbot-demo/assets/86289417/e69a5266-863f-4fae-bb4a-6794921a7d55)


# インストール方法

READMEより再掲

> 参考リンク
>
> - [【入門】Docker Desktop とは何ができるの？インストールと使い方](https://www.kagoya.jp/howto/cloud/container/dockerdesktop/)
> - [Windows 11 に Docker Desktop を入れる手順（令和 5 年最新版）](https://qiita.com/zembutsu/items/a98f6f25ef47c04893b3)
> - [Docker for Mac をインストールする方法は？導入手順や使い方を初心者向けに解説](https://www.kagoya.jp/howto/cloud/container/dockerformac/)

# そもそもDockerとは

Dockerは、アプリケーションをコンテナ化するためのオープンソースのプラットフォームです。コンテナとは、仮想化技術の一種で、アプリケーションとその実行環境をまとめて隔離された空間に閉じ込めることができます。これにより、開発環境と実行環境の違いによる"動作が違う"という問題を解決できます。

Dockerコンテナは以下のような特徴があります。

- `軽量・高速`：仮想マシンよりも軽量で、起動が高速
- `可搬性`：どの環境でも同じ動作が保証される
- `隔離性`：コンテナ間はリソースを分離して実行される

Dockerを使うことで、開発者はアプリケーションの実行環境を作り出す必要がなくなり、効率的な開発が可能になります。

# Docker-composeとは

Docker-composeは、複数のDockerコンテナをまとめて管理するためのツールです。1つのアプリケーションを構築するのに、Webサーバー、データベースサーバー、キャッシュサーバーなど、複数のコンテナが必要になることがあります。その場合、個別にコンテナを作成して起動するのは面倒です。

Docker-composeでは、YAMLファイルにコンテナの設定を記述します。そのYAMLファイルを使って、関連するコンテナを一括で作成・起動・停止できます。複数コンテナをまとめて扱えるので、開発環境の構築が簡単になります。

Docker-composeは、YAMLファイル(docker-compose.yml)を使って設定します。YAMLの記述例を見ながら、構造を確認しましょう。

```yaml
version: '3'
services:
  web:
    build: .
    ports:
     - "5000:5000"
  redis:
    image: "redis:alpine"
```

- `version`：docker-composeのバージョンを指定します
- `services`：コンテナの設定をサービスとしてまとめます
  - `web`：サービス名(コンテナ名の接頭辞になる)
    - `build`：このサービスのDockerイメージをビルドするディレクトリを指定
    - `ports`：ホストのポートとコンテナのポートをマッピング
  - `redis`：サービス名
    - `image`：使用するDockerイメージを指定

このように、YAMLにサービス(コンテナ)の設定を記述します。設定ファイルを使って、`docker-compose up`コマンド一発で、複数のコンテナを構築・起動できます。

Docker-composeを使えば、開発環境の構築が簡単になり、複数人での開発でも同じ環境を共有できるようになります。本番環境との違いも少なくなるので、アプリケーションの動作が安定します。

# コマンド

## 1. MUSTで覚えておくべきコマンド

- `docker-compose up`：コンテナを作成/起動します。-dオプションを付けると、バックグラウンドで実行できます。

- `docker-compose down`：実行中のコンテナを停止し、リソースを削除します。

- `docker-compose ps`：実行中のコンテナの一覧を表示します。

- `docker-compose logs`：コンテナのログを表示します。

## 2. 覚えておくと便利なコマンド

- `docker-compose build`：Docker イメージをビルドします。

- `docker-compose restart`：実行中のコンテナを再起動します。

- `docker-compose stop`：実行中のコンテナを停止します。

- `docker-compose start`：停止しているコンテナを起動します。

- `docker-compose pull`：サービスに関連付けられたイメージの最新版をプルします。

- `docker-compose config`：現在の Docker Compose ファイルの構成を表示します。

- `docker-compose exec`：実行中のコンテナ内でコマンドを実行します。

Docker Compose は、複数のコンテナをまとめて扱えるツールです。これらのコマンドを覚えておくと、開発環境の構築やアプリケーションのデプロイが容易になります。

# 公式ドキュメント
- [Docker-docs-ja](https://docs.docker.jp/get-started/overview.html)

  ┗ 公式リファレンス。コマンドに関するドキュメントは[こちら](https://docs.docker.jp/engine/reference/index.html)から

- [Docker Getting Started Tutorial](https://github.com/docker/getting-started/tree/6190776cb618b1eb3cfb21e207eefde511d13449)

  ┗ 公式のGithubレポジトリ。内容が網羅されている。

  ┗ [和訳された記事（Qiita）](https://qiita.com/Michinosuke/items/5778e0d9e9c04038903c)

