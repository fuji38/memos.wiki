
## OS のインストール
以下から NOOBS の zip ファイルをダウンロードして、展開して、空の SDカードに書き込んで、Raspberry-Pi に差し込んで起動して、あとは適当に。

https://www.raspberrypi.org/downloads/noobs/

## IPアドレスを固定する【改訂版】
設定ファイルが /etc/network/interfaces ではなく、/etc/dhcpcd.conf に変わったらしい。以下が新しい設定。有線と無線でアドレスを１つ変えておく。

    /etc/dhcpcd.conf:
    (…)
    # A hook script is provided to lookup the hostname if not set by the DHCP
    # server, but it should not be run by default.
    nohook lookup-hostname
    # Static IP addresses
    interface eth0
    static ip_address=192.168.1.112/24
    static routers=192.168.1.1
    static domain_name_servers=192.168.1.1
    #
    interface wlan0
    static ip_address=192.168.1.113/24
    static routers=192.168.1.1
    static domain_name_servers=192.168.1.1