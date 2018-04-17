１、git branch 機能の名前＿自分の名前　←ブランチを切る
２、git branch                     ←現在いるブランチを確認する
３、git checkout ブランチ名         ←masterから作ったブランチへの切り替え
４、書き加え（ただし、この時点ではブランチの方でしか内容は変更されていない）

（補足：git checkout -b ブランチ名　作成とともに切り替えてくれる）

５.あげるディレクトリまで移動
６.git add  -A ←変更ファイルを全部あげれる　git add *でも可　（変更した内容をindexへ送るため）
７.git commit -m “ファイル名” ←無理やりあげるには[-f]  # m=messgeなので変更した内容を書いてあげてもいいかも
８.git status で確認
９.git push origin ブランチ名　（リモートにあげる）

10、リモートリポジトリ上でpull request（上げた内容をmasterへmargeして大丈夫かコードを確認してもらう）
11、margeされたらメールが届く
12、リモート上のmasterが最新化される。
13、git checkout master（ローカル上でブランチをmasterに切り替える）
14、git pull origin master でローカル上のmasterも最新化させる。
　　(originはリモートのurlを表してる。originじゃなくても何でも可)
15、次のブランを切って、また新しい作業に移る。
