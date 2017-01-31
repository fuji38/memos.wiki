## USB 経由の serial terminal

サンプルコード：

    Serial pc(SERIAL_TX, SERIAL_RX);
    int main()　{
        int i = 1;
        pc.printf("Hello World !\n");
        while(1) {
            wait(1);
            pc.printf("This program runs since %d seconds.\n", i++);
        }
    }

[[Ubuntu]] ホストと通信するには、python-serial をインストールして、

`miniterm.py /dev/ttyACM0 `
