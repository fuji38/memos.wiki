## Gnome Desktop の Applications メニューを編集する
Alacarte をインストールする。すると、Sundry の下に Main Menu が追加される。

`yum install alacarte`

## yumリポジトリにEPELを追加
この辺を参考に、

http://www.kakiro-web.com/linux/epel-install.html

    % yum install epel-release

そうすると、以下のようなコマンドが使えるようになる。
* git-cola
* meld

## CentOS 7 で mp3 を聞く
GStreamer をアンインストールして、nuxリポジトリを追加して、nux版のGStreamerをインストールする。

http://blog.livedoor.jp/r1fb/archives/29137945.html


## Rhythmbox で m4a を聞く
gstreamer-plugins をあれこれインストールしたが、mp3 ファイルは再生できても、m4a ファイルが開けなかったりした。
こういう場合は、キャシュデータが悪さをしているらしい。
~/.local/share/rhythmbox/ の下を空にしたら、一旦 Rhythmbox のライブラリが空になり、Import し直すことで m4a も開けるようになった。


## encfs をインストールする
epel リポジトリからインストールできる。

    % sudo yum --enablerepo=epel install fuse-encfs

## Tomboy から Gnote へのデータの引越し
~/.local/share/tomboy の下のファイルを ~/.local/share/gnote にコピーする。

## git-cola, gitk をインストールする
eple リポジトリをインストールした後に、

    % sudo yum install git-cola
    % sudo yum install gitk

【参考】https://git-cola.github.io/downloads.html
から source の tar.gz をダウンロードする。解答して "make install" で ~/bin に git-cola がインストールされる。
ただし、このままでは動かなかったりするので、CentOS の software で PyQt4 を追加インストールする。


## miniterm.py をインストールする
pyserial をインストールしたら、miniterm.py も一緒にインストールされる。
yum でインストールするバージョンは古いので、pip でインストールしたほうがいい。
それから /dev/ttyUSB* にアクセスできるように、group にユーザーを追加しておく。

    % sudo pip install pyserial
    % sudo usermod -a -G dialout $USER

## 漢字入力をインストールする
ibus-kkc （Japanese Kana Kanji）をインストールするには、

     % yum groupinstall -y "Input Methods"


## VNC Server をインストールする
TigerVNC (Tiger Virtual Network Computing) は、グラフィカルデスクトップシェアリングのシステムで、他のコンピューターのリモート制御を可能にします。

ここを参考に、

https://access.redhat.com/documentation/ja-JP/Red_Hat_Enterprise_Linux/7/html/System_Administrators_Guide/ch-TigerVNC.html

    % sudo yum install tigervnc-server

firewall-config で、Configration を Permanent にして、vnc-server にチェックを入れて、Options --> Reload firewalld

/etc/systemd/system にユーザ毎の .serve ファイルを作る。例えば、vncserver-yfuji@.service
で、その .serve ファイルを編集して <USER> を実際のユーザ名に置き換える。-geometry で画面のサイズを指定してもいい。

    ExecStart=/usr/sbin/runuser -l USER -c "/usr/bin/vncserver %i -geometry 1280x1024"


vncserver からの接続で、IP_address::Port を入れる。Port番号は ~/.vnc/???.log に書かれている。



## Microsoft Font をインストールする
以下から RPM がダウンロードできる。

https://sourceforge.net/projects/mscorefonts2/

## Python パッケージ管理
まず、yum で pip をインストールする。そして、パッケージをインストールする。 pyserial などは pip から最新版をインストールしたほうがい。

    % sudo yum install python-pip
    % sudo pip install pyserial


