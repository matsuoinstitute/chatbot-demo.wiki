# 概要

# インストール方法

READMEより再掲

> 参考リンク
>
> - [【入門】Docker Desktop とは何ができるの？インストールと使い方](https://www.kagoya.jp/howto/cloud/container/dockerdesktop/)
> - [Windows 11 に Docker Desktop を入れる手順（令和 5 年最新版）](https://qiita.com/zembutsu/items/a98f6f25ef47c04893b3)
> - [Docker for Mac をインストールする方法は？導入手順や使い方を初心者向けに解説](https://www.kagoya.jp/howto/cloud/container/dockerformac/)

# コマンド

## MUSTで覚えておきたいもの

- `docker-compose up`：コンテナを作成/起動します。-dオプションを付けると、バックグラウンドで実行できます。

- `docker-compose down`：実行中のコンテナを停止し、リソースを削除します。

- `docker-compose ps`：実行中のコンテナの一覧を表示します。

- `docker-compose logs`：コンテナのログを表示します。

## 覚えておくと良いもの

- `docker-compose build`：Docker イメージをビルドします。

- `docker-compose restart`：実行中のコンテナを再起動します。

- `docker-compose stop`：実行中のコンテナを停止します。

- `docker-compose start`：停止しているコンテナを起動します。

- `docker-compose pull`：サービスに関連付けられたイメージの最新版をプルします。

- `docker-compose config`：現在の Docker Compose ファイルの構成を表示します。

- `docker-compose exec`：実行中のコンテナ内でコマンドを実行します。

Docker Compose は、複数のコンテナをまとめて扱えるツールです。これらのコマンドを覚えておくと、開発環境の構築やアプリケーションのデプロイが容易になります。

