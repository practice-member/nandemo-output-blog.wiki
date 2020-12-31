##  レポジトリをクローンし、Docker環境作成後の記事作成手順

#### Hugoを起動する 

* クローンしたディレクトリへCDコマンドで移動し、以下のコマンドを実行してください 
```
docker-compose build --no-cache
docker-compose up -d
```

* 以下のコマンドを実行し、起動したコンテナ内へ入ります
```
docker exec -it hugo /bin/bash
```

#### 記事ファイルを作成する 
* content/blogフォルダを確認し、担当する記事番号のついたファイルが存在するか確認してください

* なかった場合は以下のコマンドを実行し、記事を作成してください
```
hugo new content/blog/ファイル名.md
```

#### サムネイル用画像を用意する
* image/postフォルダへサムネイルようの画像を格納してください

#### 記事の編集をする
* content/blogから担当の記事を開く
* title: を適切なものに編集する
* draft: をfalseへ書き換える
* image: へ使用するサムネイル画像へのパスを記載する
* meta description: へ簡潔に記事の説明を記載する
* categories: と tags: へ適切なワードを記載する
* feature記事の場合は、 type: を"featured"へ編集する(通常はデフォルトの"post"でOK)
* 最下部の「---」の下から記事を書き始めてください


#### 書き終えた記事の表示を確認する
* コンテナ内で以下のコマンドを実行しローカルサーバーを起動してください (-D はドラフトも表示するオプション)
```
hugo server -D --bind="0.0.0.0"
```
* 以下のURLへアクセスし表示を確認してください  
http://localhost:1313/nandemo-output-blog/

#### 書き終えた記事の表示をコンパイルする

* コンテナ内で以下のコマンドを実行し作成した記事をコンパイルしてください  
```
hugo
```

* リモートレポジトリへ差分をコミットし、以下のURLから表示を確認してください  
https://practice-member.github.io/nandemo-output-blog/  
