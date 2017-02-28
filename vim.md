## 設定ファイル
* Cygwin の vim の設定は、~/.vimrc に書く
* Cygwin から起動する gvim の設定は、~/.gvimrc に書く
* Windows explore 起動する gvim の設定は、C:\Users\<user_name>\\_gvimrc に書く

## お気に入りのコマンド
* zz: 現在のカーソル位置を中央に持って来る
* *: 現在のカーソル位置の単語を探す
* ^n: 入力中の単語を補完する

## Windows版 gvim の IME をデフォルトでオフにする
いきなり、日本語の入力モードになって煩わしいことがある。
その場合、以下の2行を _vimrc 追加するといい。
iminsertは挿入モードのデフォルト値、imsearchは検索時のデフォルト値。

    set iminsert=0
    set imsearch=0
