## MSなんとかのフォントをインストールする

`sudo apt-get install ttf-mscorefonts-installer`

## 「音楽」とかの日本語フォルダー名を英語に変換する
Ubuntu で新規にユーザーを作ると、ホームに日本語のフォルダーが作られたりする。そのままだとキーボードで入力するとき困ることもある。そういう場合は、以下のコマンドで英語のフォルダー名に変換できる。
`LANG=C xdg-user-dirs-gtk-update`