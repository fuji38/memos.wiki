## Git の設定
~/.gitconfig で各人のデフォールト設定をすることができる。例えば、

    [user]
        name = hoge
        email = hoge@hogehoge.com
    [core]
        preloadindex = true
        autoCRLF = false

## インストール後の設定例
	git config --global user.name "???"
	git config --global user.email ???@gmail.com
	git config --global core.editor vim
	git config --global merge.tool tkdiff
	git config --global alias.st status
設定は git config --list で確認できる。

## 共有リポジトリの新規作成
% git init --bare <directory>

作業ディレクトリを持たない空の Git リポジトリを作成して初期化します。共有リポジトリは必ず --bare フラグを指定して作成しなければなりません。--bare フラグを指定して作成したリポジトリの名称の最後には習慣的に .git を付加します。ただし、git init コマンドは中央リポジトリを作成する際に一度だけ使用するものであり、個々の開発者がローカルリポジトリを作成する際にはgit init は使用しません。開発者は通常、git clone コマンドを使用して既存リポジトリのコピーをローカルマシーン上に作成します。

例） git init --bare hoge.git

## リポジトリをコピーする
既存の Git リポジトリのコピーを作成する。同時に、元のリポジトリをポイントする origin という名称のリモート接続を自動的に作成します。

% git clone <repo>

例） git clone /media/yfuji/Git/hoge.git

## ステージングエリアの省略
git commit コマンドに -a オプションを指定すると、追跡対象となっているファイルを自動的にステージしてからコミットを行います。つまり git add を省略できるというわけです。
	git commit -a

## GUI 版
git-cola を apt または yum でインストールする。

## バイナリファイルが壊れないように設定
CR/LF 自動変換をしない

    % git config --global core.autocrlf false

バイナリファイルを設定する

プロジェクト直下に .gitattributes を作成して、バイナリファイルを登録する。

    *.jpg binary
    *.png binary

## Origin の場所を変更する
コマンドで、

    % git remote set-url origin <URL>