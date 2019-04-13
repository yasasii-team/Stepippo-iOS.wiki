## ■Issues
一つの課題のことでバグ報告書や機能追加の単位で起票（Issueを作成すること）
コメント欄があり、そこで議論をやりとりしたりもする


***


## ■Wiki
「用語」ページ、「使用カラー」ページ etc..

用途によってページが分かれているとわかりやすい

例）チーム開発での共通言語の確定・共通認識の統一を測る

***


## ■Milestone
主に「期間」を管理する機能

期間でIssueを振り分ける

例①: v1.0.0のmilestoneを作って、v1.0.0のバージョンまでに入れる機能やバグ修正を入れる

例②: 2週間ごとに区切って(Sprintと呼ぶ)、その期間で完了させるタスクをまとめる…

※今回は「例①」のバージョンを基準とする

***


## ■Project
Issueやプルリクエストをカテゴリ分けし、進捗を視覚化するもの
（この機能はカンバンとも呼ばれている）

どの課題がTODOでどの課題が進捗中・完了しているかが見やすくなる

### ①Projectを作成する

Project作成時のTemplateで、Automated Kanbanを選択すれば、
Issueを進捗具合に応じて自動で[In Progress]や[Done]に移動してくれるのでオススメ。

**▶︎Do（やること）,In Pogress（進行中）,Done（完了）**

**進捗ゲージは「•••」の"Manage automation"から追加できる**

### ②それに当てはまるIssueを振り分ける

**※Project作成後Add cardsでIssuesを追加することで分類されていく。**

### ③完了したProjectはCloseできる

***


## ■Pull requests

開発者のローカルリポジトリでの変更を他の開発者に通知する機能

***


## ■Merge

gitで平行して開発していたものを一つにまとめる作業のこと


***

▼GitHub公式

https://github.com/

--

▼GitHubの使い方と実践

https://qiita.com/nnahito/items/565f8755e70c51532459

--

▼GitHub - Pull Requestのマージ方法について

https://www.agent-grow.com/self20percent/2019/01/21/github-pull-request-marge-3-type/

--

▼GitHub Flow（使用するブランチや一連の流れ）

https://gist.github.com/Gab-km/3705015