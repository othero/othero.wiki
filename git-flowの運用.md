# ブランチ

git flowでは、

- main
- release
- develop
- feature
- hotfix

というように、ブランチを分けて開発を進める[*](#参考)。

## ブランチ名

新しい機能を追加するときには、featureブランチを切る。その時のブランチ名は、`feature/<機能名>`とすると分かりやすい。

機能の追加時以外にも、issueに対処するときにもfeatureブランチを切る。その時のブランチ名は、`feature/<issue id>`とする。また、一つのfeatureブランチで複数のissueに対応する時には、`feature/<issue id1>,<issue id2>_...`とする。例えば、`feature/#7,#8`など。こうすることで、GitHub上でブランチ名がissueへのリンクとなる。

issueに対処するためにブランチを切った場合は、切ったその場でGitHubにpushする。これは、他の人に自分がissueに対処していることを知らせるためである。こうすることで、仕事の重複を防ぐことができる。

releaseにバグが見つかった場合には、hotfixブランチを切るのだが、この場合にも先ほどと同じ命名規則を適応する。つまり、ブランチ名は、`hotfix/<issue id>`とする。

## featureブランチの新規作成

### 手順

1. ローカルで、featureブランチをdevelopブランチから切る
2. featureブランチをGitHubに上げ、featureブランチのupstreamブランチ[*](#upstreamブランチ)を設定する

## ブランチの取り込み

既にfeatureの開発ブランチがリモートにあり、それに参加する場合などに行う。

### 手順

1. リモートブランチをfetchして、リモートトラッキングブランチを作る
2. リモートトラッキングブランチから、ローカルブランチを切る
3. ローカルブランチのupstreamブランチ[*](#upstreamブランチ)を設定する

## ブランチ間操作

新しい機能を追加する時には、

1. developブランチからfeatureブランチを切る
2. featureブランチで開発をする
3. developブランチにmergeする
4. releaseブランチにmergeする
5. mainブランチにmergeする

という流れが普通だ。

ここで、feature/Aブランチで開発している時にfeature/Bブランチで開発中の機能を使いたいと思った時、どうするかが問題になる(なった)。

まず前提として、featureの開発は他のfeatureとは独立して行うのが基本だ。この場合は、feature/Aブランチとfeature/Bブランチの間に、出来るだけ結合を作りたくないということだ。

対処法は、以下の優先順位で決定すると良い。

### 1. feature/B -> develop -> feature/A

![feature_B->develop->feature_A.png](https://qiita-image-store.s3.amazonaws.com/0/126131/9eaaf276-0a16-80f4-8caf-d8975140c503.png)

#### 手順

1. feature/Bブランチをdevelopブランチにmergeする
2. developブランチをfeature/Aブランチにmergeする

#### 備考
feature/Bブランチは、developブランチにmergeした後に開発を続けても良いし、止めても良い。


### 2. feature/B -> feature/A

![feature_B->feature_A.png](https://qiita-image-store.s3.amazonaws.com/0/126131/6b641e8f-9ee7-19a6-f2fa-688a0e37b3fe.png)

#### 手順

1. feature/Bブランチをfeature/Aブランチにmergeする

#### 備考
feature/Bブランチは、feature/Aブランチにmergeした後に消しては<em>ならない</em>。というのも、そこで消してしまうと、feature/Bブランチはfeature/Aブランチに取り込まれたことになり、feature同士の独立性が保たれないからだ。

feature/Bブランチは、開発を続けるかdevelopにmergeしてから消す。とはいえ、developにmergeしてから消す、すなわち開発が終わっているなら、feature/B -> develop -> feature/Aの方法で対処する方が良い。こちらの方が意味的に自然。また、merge commitのコメントでは、feature/Bのどの機能が必要だったのかを特に詳しく書く。

絶対にやってはいけないのは、rebaseを使うことだ。rebaseを使うと、commitのネットワークは以下のようになる。

![feature_B->feature_A(rebase).png](https://qiita-image-store.s3.amazonaws.com/0/126131/75496834-ba55-2e09-ec80-70d280c85792.png)

見てわかるように、feature/Aはdevelopから切られたブランチではなくなっている。featureブランチは、あくまでdevelopブランチから別れたブランチでなければならない。

### 注意
この他にも、feature/Bブランチの内容をfeature/Aブランチにコピーすることが考えられるが、これは避けた方が良い。というのも、feature/Aブランチの内容とfeature/Bブランチの内容が混ざったcommitをfeature/Aブランチにすることになりかねないからだ。こうなると、feature同士の独立性が破綻する。

# Commit

commitは、意味的なまとまりと構造的なまとまりの両方を考えて、実行単位を決める。細かすぎるとlogが見にくくなるし、荒すぎるとバージョン管理する意味がない。最近は、エディターなどの機能で、自動でcommitを探してくれるので、細かくする弊害は取り除かれつつあるかも。なので、少し細かめと思うくらいにすると良い。

## Commitの署名

commitにはgpg鍵で署名をする[*](#参考)。署名がきちんとできているかは、GitHubの画面でVerifiedと表示されるかで判断できる。

**[重要] gpg鍵で署名していないcommitはmasterやdevelopへのpull requestで弾かれる。**

## Commitメッセージ

commitメッセージの一行目はタイトルとする。タイトルは、

- Add:
- Delete:
- Replace:
- Fix:
- Refactor:

のどれかで始める。AddとFixを両方やった場合はどうするのかと思うかもしれないが、その場合は、commitを分けるべきである。

タイトルの`xxx: `以降は大文字で始め、終わりにはピリオド(.)をつける。例えば、`Refactor: Optimize the sort algorithm.`など。そして、二行目は空行にし、メッセージの本文は三行目から書く。

commitが何らかのissueに対処するものであるなら、タイトルは通常通り書き、二行目は空行、commitメッセージの三行目に`Issue: <issue id>,[<issue id>,... ].`と書き、四行目も空行、メッセージの本文は五行目から書く。例えば、三行目には`Issue: #7,#8.`と書く。

例えば、

```
Refactor: Optimize the sort algorithm.

Issue: #7,#8

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua.

Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. 
```

というようなメッセージを書く。

## Commitの取り消し

GitHubに上げる前であれば、

```shell
git reset --soft <commit id>
```

で取り消せる。

GitHubに上げた後なら、

```
git revert <commit id>
git push
```

でcommitを打ち消すcommitを作ることによって、擬似的にcommitを取り消す。

# Pull request

リクエストが何らかのissueへの対処なら、タイトルには`Issue: <issue id>,[<issue id>,...].`と書き、メッセージの一行目にも`Issue: <issue id>,[<issue id>,... ].`と書く。その後一行あけて、メッセージの本文を書く。

タイトルの方は、pull requestの時点ではリンクにならない。だが、pull requestをmergeするときのメッセージの一行目になり、そこではリンクとなるのでこうしている。

masterやdevelopへのpull requestをmergeするには、一人以上の人の承認(approveなreview)が必要なので、誰かにお願いする。

# 自動テスト

CircleCIを導入しているが、これはあくまでセーフティーネットとしての利用にとどめる。つまり、push前には必ずテストを実行するようにする。

# 参考
- git flow
    - [Git-flowって何？](https://qiita.com/KosukeSone/items/514dd24828b485c69a05)
    - [git-flow cheatsheet](https://danielkummer.github.io/git-flow-cheatsheet/)
- commitの署名
    - [Signing commits](https://help.github.com/en/articles/signing-commits) (GitHub公式)
    - [githubで使うGPG鍵の作成](https://qiita.com/kanatatsu64/items/85104644d1599c244f35)
- refspecs
    - [Git - 参照仕様](https://git-scm.com/book/ja/v1/Gitの内側-参照仕様（Refspec）)