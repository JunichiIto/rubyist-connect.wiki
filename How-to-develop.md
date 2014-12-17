## 開発手順

このドキュメントではrubyist-connectの開発手順を説明します。

うまくいかない場合は [Issue](https://github.com/yuji-shimoda/rubyist-connect/issues) 等を利用して質問してください。  
また、手順の間違いや他の人も困りそうな補足事項があれば、このWikiを自由に編集してもらって構いません。

### TODO

- GitHub issueを使ったワークフローが未定。
- 着手済みや対応完了を他の人に知らせる方法はあるか？
- できればCIを入れてテストを自動的に回したい。
- 本家リポジトリのmasterにマージして良いのか？

### 本家リポジトリをリモートリポジトリとして登録する

本家リポジトリをupstreamという名前のリモートリポジトリとして登録します。  
なお、この作業を実施するのは最初の一回だけです。

````
git remote add upstream git@github.com:yuji-shimoda/rubyist-connect.git
````

### 本家リポジトリの最新状態を取り込む

以下の手順で本家リポジトリの最新状態を取り込みます。

````
git checkout master
git fetch upstream
git merge upstream/master
````

### 開発用ブランチを作成する

本家リポジトリの最新状態を取り込んだら、開発用ブランチを作成します。

````
git checkout -b (任意のブランチ名)
````

### 開発を実施する

開発用ブランチ内で開発を実施します。

仕様が変わった場合は原則としてテストコードの追加や変更も実施してください。

### テストを実行する

開発が終わったらテストを実行し、すべてパスすることを確認してください。

````
bin/rspec
````

### GitHubにpushする

テストがすべてパスすることを確認したら、GitHubにpushしてください。

````
git push -u origin (開発用ブランチ名)
````

### Pull requestを作成する

GitHubで自分のアカウントにフォークしたrubyist-connectを開き、pull requestを作成します。

pull requestの作成手順は以下のページの「3. GitHub上で、Pull Requestを作成する」以降を参考にしてみてください。

[GitHub初心者はForkしない方のPull Requestから入門しよう](http://blog.qnyp.com/2013/05/28/pull-request-for-github-beginners/)

なお、pull requestの送信先は「yuji-shimoda:master（本家リポジトリ）」になります。

開発手順は以上です。

**参考文献**

- [GitHubでFork/cloneしたリポジトリを本家リポジトリに追従する](http://qiita.com/xtetsuji/items/555a1ef19ed21ee42873)