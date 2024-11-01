下文参考
https://post.smzdm.com/p/a90w8kz7/[什么值得买这篇文章]
，仅为方便也将涉及的代码贴出来。
需注意，当下PVE8.2使用6.8的内核貌似有问题，在进行此操作前，考虑要不切换内核至6.5。再进行后续操作

首先安装依赖
----
apt update
apt install build-essential dkms mdevctl pve-headers
----

一连装几个包可能会出现网络不好报错的情况中止安装，可以用这个命令接着装完
----
apt --fix-broken install
#安装完后顺手重启
reboot
#重启后检查header状态
dpkg -l |grep headers
----

结合
https://www.bilibili.com/video/BV1NM4m1R7R1[B站视频]
来操作的话接下来就到驱动安装环节，可以下载我仓库里的驱动文件，上传到/root文件目录，按照他所说的编译安装。我试过deb包安装折腾了好久都提示缺少Linux header，问题是我补齐了照样不让装，因此还是编译安装的好。
----
#安装前先赋权，在winSCP右键点击驱动文件，在属性里赋权更快，不用输入第一句。注意这里的文件名
chmod 755 NVIDIA-Linux-x86_64-535.161.05-vgpu-kvm.run
./NVIDIA-Linux-x86_64-535.161.05-vgpu-kvm.run
#安装完后检查是否挂上驱动
nvidia-smi
----
到这一步驱动安装已完成