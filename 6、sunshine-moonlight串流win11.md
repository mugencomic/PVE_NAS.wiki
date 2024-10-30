前面第二章讲过ipv6的基础部署。下文部署ipv6访问内网串流需要基于目前网络已经跑通ipv6。目前国内有民间推出的
**皎月连**
已经可以较低成本实现内网穿透，年费36元几乎赶上买域名的钱；此外还有网易Game Viewer这样的串流服务暂时还未收费。但参考Todesk，未来都将难逃收费命运。结合自身折腾的水平，考虑是否使用这些收费的服务。（收费也不代表完全不用折腾，甚至有的不兼容个别设备）

考虑到会有手机串流的需求，这就会涉及虚拟分辨率的问题。sunshine原版不支持，国内有基地版sunshine能够满足，因此建议部署之前了解下（但未必对虚拟机有效）
[国内版本](https://github.com/qiin2333/Sunshine-Foundation)
，直接安装，省去卸载普通版本的麻烦。

同时配套的还有加强的
[Moonlight](https://github.com/qiin2333/moonlight-android/releases/tag/shortcut)
，监控面板更加迷你，多一些好用的功能，也能单独使用，强烈推荐

1. 网络设置

* DDNS方法一

一般教程会在路由器wan地址做DDNS，然后本质外网访问域名跳到路由器（通过ipv6协议），然后路由器做端口转发、或socat做IP6-IP4转发。软路由基本是必须的，openwrt下使用
[DDNS-GO](https://github.com/jeessy2/ddns-go)
或者
[Lucky大吉插件](https://github.com/gdy666/lucky)
（后者是socat+DDNS+webhook+证书管理综合插件）
，结合
>INTERF=br-lan; SUFFIX="6dcb:1863:2bd1:b28f"; ip -6 addr show dev $INTERF | awk '/inet6/ && !/fe80::|deprecated/ {print $2}' | cut -d':' -f1-4 | sed "s/$/:$SUFFIX/"

命令获取局域网内win虚拟机的地址，其中
`6dcb:1863:2bd1:b28f`
为虚拟机ipv6地址后缀，是由mac地址固定生成。使用此方法DDNS的前提条件是
**路由的IPV6后缀（于lan口高级设定中）设定为eui64**
，如此设置时设备获得的ipv6地址仅前缀会变动，后缀固定为各自网卡MAC生成的64位地址。

若不想如此设置，通过命令获得局域网ipv6地址是行不通的。


* DDNS方法二

**更简捷的方式，直接在win上部署DDNS-GO，设好参数开机运行即可。**
外网设备直访本机ipv6地址，不需要路由器IP6-4转发了。

* 端口转发一：uPnp

在win11虚拟机安装好sunshine后，network设置里打开upnp。路由也要开启upnp功能否则BT等服务跑不动。

运气好的状况下，通过ipv6访问win11主机，能看到路由upnp界面活动的端口出现数个新端口。upnp不受防火墙限制，不用额外设置防火墙是最舒服的

* 端口转发二：手动设置转发

之后要在socat，做IPV6协议到IPV4协议的转发，转到win11固定的ipv4内网地址。

在路由器还要把防火墙对应的端口都打开，**如果没有为win虚拟机单独做DDNS，访问的是路由器，防火墙应该是接受入站。而如果访问的是win虚拟机的域名，则防火墙类型应该设为接受转发。**

![使用端口](https://github.com/mugencomic/PVE_NAS/blob/wiki_image/sunshine_port.jpg?raw=true)
> sunshine需要用到3个UDP端口分别传音视频和控制信号，还有一个TCP控制对接握手。
>
>UDP 47998, 47999, 48000, 48002
>
>TCP 47984, 47989, 48010

2. moonlight端设置

本地的其他电脑可以先试下局域网内串流，moonlight只要打开就可以自动搜到局域网内的host端（即本文的win11虚拟机）。首次对接需要在host提交pin码因此在此之前仍需要接上显示屏和键鼠在host端操作。有第一台电脑能实现串流之后，就可以用串流来帮其他新添加的终端（如手机、平板）填pin码。

手机配对host建议断开wifi，用移动网络来测试远程的连通性。在内网即便是用ipv6域名来访问host，本质也是不通过wan口，也就是不受防火墙影响的。反过来说如果手机在内网能用域名连上，但外网连不上，则说明防火墙不通。