
## 2通りのやり方。
---

①

### 1. Pull Requestの ID を BRANCHNAME にfetchする

`$ git fetch origin pull/ID/head:BRANCHNAME`

例） $ git fetch origin pull/51/head:update-MiscVC-without-behavior



### 2. ブランチをcheckoutする
 
`$ git checkout BRANCHNAME`

例） $ git checkout update-MiscVC-without-behavior

remote add する必要はない。

---

②

1. PRを提出している側の状態を手元に再現することができる

`$ git checkout <pull request URL>`

例） $ git checkout https://github.com/yasasii-team/Stepippo-iOS/pull/51



▼リモートブランチなどの紐付きもやってくれる。

`$ cat .git/config`

---
### 参考記事

**GitHubのPull Requestを簡単にチェックアウトするたった1つの方法**

https://sinsoku.hatenablog.com/entry/2016/01/05/124957

**他人のPull requestを手元で動作確認するための便利なやり方**

https://hiroki.jp/hub-checkout