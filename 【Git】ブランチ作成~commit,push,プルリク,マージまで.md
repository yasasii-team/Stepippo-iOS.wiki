
1. ブランチを切る（作る）

2. 作業開始

3. コミットしたいファイルをgit add する

4. git commit -m “コミットメッセージ”

5. git push

※masterを最新の状態にしておき、毎回新しいブランチを生やしてから作業を始める

---

例）作業ブランチ変えるなら

`$ git checkout add-new-file`

ディレクトリがStepippoではなくてユーザフォルダ(katouayana)はダメ

StepippoをCloneしたフォルダに移らないといけない

MacのFinderでStepippoの位置を確認してみる



**■流れ**

1. cdコマンドで Stepippoディレクトリまで移動（入力時、Tabキーで補完できる）

実際にStepippoをクローンしてきたディレクトリ名は、皆それぞれ異なる

2. `$ git checkout -b 新しいブランチの名前`

で新しいブランチが作れる

3. `$ git branch`

今あるブランチが見れられる

今使っているブランチには「*」が付いている

作業ブランチが移ったことがわかる

4. `$ git checkout`

作業ブランチ変える

※StepippoをCloneしたフォルダに移らないといけない

---

※MacのFinderでStepippoの位置を確認

5. `$ cd ../`

一つ上の階層へ移動

6. `$ git status`

編集されているファイル、 git addされたファイルを一覧することができる

※git addはブランチ単位ではなく、ファイルorフォルダ単位で行うもの

※git addができていないからコミットするファイルもないよと出てしまう

（ git commitはaddされたファイルだけをコミットする） 

例）

`$ git checkout -b add-mvc-folders`

現在のブランチをコピーして新しいブランチを作るという意味

※cdと打った状態でTabキーを２回押す

候補が出てくるので入りたいフォルダを入力してTabキーを押す、

の繰り返しでStepippo-iOSフォルダまで潜っていける

※ターミナルを開いたときに最初にいるディレクトリは「ホームディレクトリ」で~（チルダ）で表される

ホームディレクトリ = 今Macにログインしているユーザーのホームディレクトリ

katouayananoMacBook-Air:Stepippo-iOS katouayana$

最後のkatouayanaは、位置じゃなくて単にログインしているユーザー名が表示されてるだけ


[https://gyazo.com/aee1a5358da50a7da34c2bd8aeb236c2]

7. `$ git add フォルダ/ファイル名`

※git add の後に赤く表示されているファイル名を全部コピペ

もう一度git statusして緑色になっていればaddできたということ

[https://gyazo.com/61177f91cdb207f641e6ff7d3d9c6e1d]

8. `$ git push〜`

を1行全部コピぺして実行

今後このブランチでgit pushしたら、

リモートリポジトリの同じ名前のブランチにpushしてね！という設定も兼ねたpushになる

（2回目以降は git pushのみで良くなる）

[https://gyazo.com/71d46dc851c000109e5e00d15d6a75db]


9. 下から6行目のURLを選択して右クリックしてURLを開くと、

プルリクエストを作成するGitHubのページが開く

10. GitHubでプルリクエストする

11. レビュワーに承認してもらい、マージする。

- END -

⬇︎ファイル・フォルダのリンク切れを直す方法
[http://zutto-megane.com/app/post-849/]

⬇️GitHub用語解説
https://qiita.com/nnahito/items/565f8755e70c51532459
