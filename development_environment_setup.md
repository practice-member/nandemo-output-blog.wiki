### 環境構築

#### ■Dockerをインストールする

windows Proの場合  
https://qiita.com/ksh-fthr/items/6b1242c010fac7395a45  
記事内のHyper-Vのインストールは「3.[設定] で Hyper-V ロールを有効にする」で行ってください。  

Windows Homeの場合  
https://qiita.com/nakazawaken1/items/2646e0dac287952c3fd3  


#### ■Sourcetreeをインストールする  

※GitLab からプロジェクトソースコードを取得するのに必要です  
※git 操作が可能であれば他のツールでも構いません   
[SourceTree](https://www.atlassian.com/ja/software/sourcetree)  
SourceTree インストールには Bitbucket アカウントが必要です。(インストール時のみ必要)  
Bitbucket アカウントを持っていない人はコンサイズメールを使ってアカウント登録を行ってください。  


#### ■Github のリポジトリから SourceTree を使ってプロジェクトを Clone する

* SourceTree の「ファイル>新規/クローンを作成する」を選択して Clone タブに移動する   
  以下の情報を入力してクローンを実行する  

```
元のパス/URL : https://github.com/practice-member/nandemo-output-blog.git
保存先のパス : 下記の保存先パスの注意点を参考にしてフォルダを指定してください
詳細オプション>チェックアウトするブランチ : main
```
**保存先パスの注意点**   
- なるべくCドライブを指定してください。  
- 共有フォルダ(Dropbox,OneDriveなど)はなるべく指定しないようにしてください。
- 日本語が含まれるパスは避けてください。  



#### ■コンテナの起動確認をする
* クローンしたディレクトリへCDコマンドで移動し、以下のコマンドを実行してください
```
docker-compose build --no-cache
docker-compose up -d
```
* 以下のコマンドを実行し、コンテナのStatusがUPとなっているか確認してください
```
docker ps -a
```