## MSなんとかのフォントをインストールする
表示の互換性のために MSなんとかというフォントをインストールしたほうがいい場合もある。以下のコマンドでフォントをインストールできる。

`sudo apt-get install ttf-mscorefonts-installer`


## 「音楽」とかの日本語フォルダー名を英語に変換する
Ubuntu で新規にユーザーを作ると、ホームに日本語のフォルダーが作られたりする。そのままだとキーボードで入力するとき困ることもある。そういう場合は、以下のコマンドで英語のフォルダー名に変換できる。

`LANG=C xdg-user-dirs-gtk-update`


## Ubuntu 16.10 で DVD にデータを焼く
デフォールトでは Brasero がインストールされていないので、
`sudo apt install brasero`
でインストールする。
あとは、brasero (Brasero Disc Burner) を起動して、iso イメージから DVD に書き込む。
