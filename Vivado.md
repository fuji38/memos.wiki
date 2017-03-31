## Windows 10 で Vivado が起動できない（Visual C++ 云々で引っかかる）

ここを参考に、
https://forums.xilinx.com/t5/Installation-and-Licensing/Vivado-Xilinx-SDK-Error-Incorrect-Visual-C-Version/m-p/623852#M11610

インストールされているすべての Visual Studio 2012 Visual C++ Runtime を Uninstall して、C:\Xilinx\Vivado\2016.4\tps\win64\vcredist_x64.exe を実行してインストールすること。

## Linux でのインストール権限
root でインストールすると、後でアップグレードするのが大変。
管理者が sudo しないでインストールしたほうがいい。
/opt は wheel グループが書き込めるようにすること。

## CentOS7 の環境変数
以下の行を ~/.bash_profile に追加する。

    # Xilinx Vivado
    source  /opt/Xilinx/Vivado/2016.4/settings64.sh

## CentOS7 で FPGA をプログラムするには
最初はデバイスドライバーがインストールされていないようで、プログラマが認識されない。
以下のコマンドで、ドライバーをインストールすれば、プログラムできるようになる。

    /opt/Xilinx/Vivado/2016.4/data/xicom/cable_drivers/lin64/install_script/install_drivers
    sudo ./install_drivers 


## CentOS7 で docnav を動かすには
以下を追加インストールすればOK

    sudo yum install ld-linux.so.2
    sudo yum install libstdc++.so.6
    sudo yum install libfontconfig.so.1
    sudo yum install libXext.so.6
    sudo yum install libXrender.so.1
    sudo yum install libgthread-2.0.so.0
    sudo yum install libpng12.so.0
    sudo yum install libSM.so.6

## Linux OS の Flex-ID USB ドングルのサポート
ライセンスの認証は MAC アドレスでなければならない。
ザイリンクスでは、Linux オペレーティング システムのライセンスで USB ドングルの使用をサポートするようなドライバーは配布していません。

https://japan.xilinx.com/support/answers/35027.html

##  Vivado License Manager (VLM) shows my machine HostID as "000000000000"
eth0, eth1, eth2 以外のネットワーク名に対応していないらしい。詳細はここに、

https://www.xilinx.com/support/answers/60510.html

さらに、以下のファイルを追加した。

    [yfuji@shouki]% cat /etc/udev/rules.d/70-persistent-net.rules
    SUBSYSTEM=="net", ACTION=="add", ATTR{address}=="4c:cc:6a:d0:5f:5c", NAME="eth0"


