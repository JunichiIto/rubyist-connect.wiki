## デプロイ手順

このドキュメントではrubyist-connectをHerokuにデプロイする手順を説明します。

うまくいかない場合は [Issue](https://github.com/yuji-shimoda/rubyist-connect/issues) 等を利用して質問してください。  
また、手順の間違いや他の人も困りそうな補足事項があれば、このWikiを自由に編集してもらって構いません。

## 最初のセットアップ

すでに完了している人は読み飛ばしてもらって構いません。

### Heroku Toolbeltのインストール

Heroku Toolbeltをインストールします。

https://toolbelt.heroku.com/

### Git remoteの登録

以下のコマンドでGit remoteを登録します。

````
$ bin/rake all heroku:remotes

# 確認（productionとstagingが追加されていればOK）
$ git remote         
origin
production
staging
upstream
````

remoteを登録しておくと、Heroku関連のコマンドを実施する場合にインスタンス名ではなく、productionやstagingという名前で参照できます。

#### 備考

このコマンドはheroku_san gemが提供しているコマンドです。  
productionとstagingが追加されたのは、config/heroku.ymlでそのような設定を記述しているためです。

## rubyist-connectのデプロイ手順

セットアップが完了したら以下の手順でデプロイします。

### 最新コードのコードを取得する

GitHubから最新のコードを取得します。

````
git checkout master
git pull
````

### テストを実行する

テストを実行し、すべてパスすることを確認します。

````
bin/rspec
````

### デプロイを実行する

デプロイを実行します。

````
# stagingにデプロイする場合
bin/rake staging deploy

# productionにデプロイする場合
bin/rake production deploy
````

### 動作確認する

デプロイが完了したら動作確認してください。

http://rubyist-connect-staging.herokuapp.com/

http://kobe.rubyist.co/nnect

## Heroku Tips集

`staging`になっている部分は必要に応じて`production`に置き換えてください。

### consoleを開く

データの更新を行わない場合

````
heroku run rails c --sandbox -r staging
````

データの更新を行う場合

````
heroku run rails c -r staging
````

### config/heroku.ymlに設定されている環境変数を反映する

````
bin/rake staging heroku:config
````

Secret baseやAPI token等、クレデンシャルな情報はheroku.ymlに保存せず、個別に登録してください。

````
heroku config:set SECRET_KEY_BASE=xxxx -r staging
````

### Heroku上の環境変数を確認する

````
heroku config -r staging
````