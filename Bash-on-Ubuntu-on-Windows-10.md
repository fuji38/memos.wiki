## USB memory など
/media にマウントされてもよさそうなものだが、HDD 以外のドライブにはアクセスできないようだ。
ちなみに、Cドライブは /mnt/c にマウントされている。
(2017年1月現在)

## X window
apt-get で xserver-xorg, xinit をインストールすることはできるが、startx コマンドがエラーになって起動できない。
(2017年1月現在)

## Windows の exe は実行できない
どうやら、Ubuntu のバイナリしか実行できないようだ。
例えば、Windows/System32 に移動して、
% ./find.exe
bash: ./find.exe: cannot execute binary file: 実行形式エラー
(2017年1月現在)