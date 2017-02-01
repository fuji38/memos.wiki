## Windows 10 で Vivado が起動できない（Visual C++ 云々で引っかかる）

ここを参考に、
https://forums.xilinx.com/t5/Installation-and-Licensing/Vivado-Xilinx-SDK-Error-Incorrect-Visual-C-Version/m-p/623852#M11610

インストールされているすべての Visual Studio 2012 Visual C++ Runtime を Uninstall して、C:\Xilinx\Vivado\2016.4\tps\win64\vcredist_x64.exe を実行してインストールすること。