# git管理について

## リモートの最新状態を取得する

`git fetch -p`

## リモートの状態をローカルに取り込む

`git rebase origin/master`

ローカルの `master` に取り込む場合

`git pull`

## リモートの最新からローカルに新しいブランチを作成する場合

`git checkout -b 新しいブランチ名 origin/master`

## ローカルの変更を一時的に確定する

`git add .`  
`git add ファイルパス`

## ローカルの変更をコミットする

`git commit -m"メッセージだよ"`

## ローカルの変更をリモートにpushする

`git push origin ブランチ名`

## コンフリクトした場合

`git add .`

`git rebase --continue`