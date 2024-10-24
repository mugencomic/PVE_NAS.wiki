24.10.RC（RC为抢先体验版）开始docker回归，这里简单记录以下部署TrueNAS的要点

**1. IP设置**

在TrueNAS管理界面，网络。用户修改配置后无法通过新IP访问保存配置的话，就会自动回退这点比较友好，怕你改错了登不上管理界面。安装时先在PVE控制台看DHCP获得的地址，进入管理界面后固定IP，再用新的IP登录界面保存配置。顺便此时勾上自动配置IPV6，这样公网和内网IPV6的地址也有了。
此外由于是固定IPV4的地址，DNS这些也要手动填写否则无法上网。

**2. 配置第一个存储池以及将应用储存位置指向这个存储池**

TrueNAS的应用数据并不存放在所谓的系统盘，因此系统盘不需要划分多大。此时正好用以前淘汰下的小容量SATA SSD作为TrueNAS的应用储存。GPU驱动也在此时配置上。

**3. 安装NVidia的vGPU驱动**

24.10起系统就不再预装NVidia驱动，而是在UI界面让用户选择安装。在24.10以后，进行第二步时即可勾选NVidia支持，自动下载驱动。24.4以前则是自带驱动。
在我的首次测试时，24.10分配vGPU显卡给trueNAS无法安装驱动，只能留给之后再做验证。

**4.创建角色与角色组**

创建一个角色和角色组，勾选SMB共享，这样才能开启储存池的SMB共享。

**5.剩余的硬盘创建剩余存储池**

**6.安装qBittorent**

transmission嫌他界面太粗糙，truenas改GUI又有点麻烦，方便点选择了qBittorent作为下载软件。这里有三个坑。

1. QB的默认账号是admin，但初始密码是在部署时打在logs日志里的，得自己去找（应用界面找日志点查看），英语不好的话找得可能就痛苦了。登录进webUI后在里面改好密码。

2. 应用设置里最好网络类型选Host，这样udnp转发最容易成功，BT下载才会有速度

3. 默认没有tracker，建立任务之前先在webUI加好tracker。参考
[普通tracker](https://github.com/ngosang/trackerslist)
、
[ipv6tracker](https://raw.githubusercontent.com/miyurusankalpa/IPv6Data/master/bittorrent/trackers.txt)