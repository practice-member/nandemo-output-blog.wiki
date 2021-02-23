## 環境構築

#### ■Dockerをインストールする

windows Proの場合  
https://qiita.com/ksh-fthr/items/6b1242c010fac7395a45  
記事内のHyper-Vのインストールは「3.[設定] で Hyper-V ロールを有効にする」で行ってください。  

Windows Homeの場合     
https://qiita.com/KoKeCross/items/a6365af2594a102a817b   


#### ■Sourcetreeをインストールする  

※GitLab からプロジェクトソースコードを取得するのに必要です  
※git 操作が可能であれば他のツールでも構いません   
[SourceTree](https://www.atlassian.com/ja/software/sourcetree)  
SourceTree インストールには Bitbucket アカウントが必要です。(インストール時のみ必要)  
Bitbucket アカウントを持っていない人はコンサイズメールを使ってアカウント登録を行ってください。  

#### ■Githubのアカウント作成を行う  
https://qiita.com/okumurakengo/items/848f7177765cf25fcde0  
 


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

* 以下のコマンドを実行し、起動したコンテナ内へ入ります
```
docker exec -it hugo /bin/bash
```

* コンテナ内で以下のコマンドを実行しローカルサーバーを起動してください (-D はドラフトも表示するオプション)
```
hugo server -D --bind="0.0.0.0"
```
* 以下のURLへアクセスし表示を確認してください  
http://localhost:1313/nandemo-output-blog/



## 記事作成手順

#### Kawaken555へissue作成を依頼する

#### issueを開き、担当記事番号を確認する

#### ボードへ自分のissueを追加する  

* projectsタブを押下し「或いはバグでいっぱいのコード」プロジェクトを選ぶ
* 「ToDo」にある自分のissueをドラッグし、「In progress」へ移動させる  
  「ToDo」にissueがない場合は、「+ Add cards」から自分のissueを選択し、「In progress」へ移動させる

#### Hugoを起動する 

* コンテナを起動していない場合は、クローンしたディレクトリへCDコマンドで移動し、以下のコマンドを実行してください 
```
docker-compose up -d
```

* コンテナ内に入っていない場合は以下のコマンドを実行し、起動したコンテナ内へ入ります
```
docker exec -it hugo /bin/bash
```

#### 記事ファイルを作成する 
* content/blogフォルダを確認し、担当する記事番号のついたファイルが存在するか確認してください

* なかった場合は以下のコマンドを実行し、記事を作成してください
```
hugo new content/blog/post-n.md
```

#### サムネイル用画像を用意する
* static/image/postフォルダへサムネイルようの画像を格納してください
* 画像名は「post-記事番号.jpg」のように、担当記事名にしてください。
* 記事内で画像を使う場合は、static/imaga/post内に「post-記事番号」フォルダを作り、  
  その中にサムネイル及び使用予定画像を格納してください。

#### ローカルでブランチを作成する

* ブランチ名は「post-記事番号」としてください


#### 記事の編集をする
* content/blogから担当の記事を開く
* title: を適切なものに編集する
* draft: をfalseへ書き換える
* author: に自分のGithubアカウント名を記載する
* image: へ使用するサムネイル画像へのパスを記載する
* meta description: へ簡潔に記事の説明を記載する
* categories: と tags: へ適切なワードを記載する
* feature記事の場合は、 type: を"featured"へ編集する(通常はデフォルトの"post"でOK)
* 最下部の「---」の下から記事を書き始めてください
* 記事中で画像を使用したい時は以下のコードを自分用に補完し、使用してください。

```
![代替テキスト](../../images/post/post-記事番号/画像名.jpg)
```


#### 書き終えた記事の表示を確認する
* コンテナ内で以下のコマンドを実行しローカルサーバーを起動してください (draftがfalseになっているか確認するため -D は外す)
```
hugo server --bind="0.0.0.0"
```
* 以下のURLへアクセスし表示を確認してください  
http://localhost:1313/nandemo-output-blog/

#### マージリクエストを提出する
* Githubの当レポジトリページを開き、pull requestタブをクリックする
* 「New pull request」ボタンを押下する
* 「compare」が自分の作成した記事ブランチであることを確認し、「Create pull request」を押下する
* コメントを適宜追加する  
* 「Assignees」を「Kawaken555」とする
* 「Reviewers」を「Kawaken555」とする
* プルリクエストを提出する
* 勉強会グループのDMへ、プルリクエストを提出した旨を報告する。
* issueはKawaken555がcloseします。対応は必要ありません


#### ボードのissueをDoneへ移動させる

* projectsタブを押下し「或いはバグでいっぱいのコード」プロジェクトを選ぶ
* 「In progress」にある自分のissueをドラッグし、「Done」へ移動させる  

