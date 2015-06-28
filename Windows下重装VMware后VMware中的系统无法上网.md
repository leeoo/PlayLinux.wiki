##系统环境
Windows 7 with SP1 x64, VMware 7.1.2
VMware中的虚拟机均设置为NAT模式上网

##问题描述
主机上网无任何问题，虚拟机内网络已经连接，但浏览器无法上网，终端下使用ping命令也ping不通任何外部网站！

##解决办法
在主机中依次
开始 > 运行 > services.msc > 找到VMware NAT Service和VMware DHCP Service，先右击VMware DHCP Service，点击“停止”，然后开启“VMware NAT Service”，再开启“VMware DHCP Service”。

#### PS: 如果还是不行，可能是VMware没有正确安装，考虑重装VMware。
