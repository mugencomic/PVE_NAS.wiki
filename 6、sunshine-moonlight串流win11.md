现在绝大多数家庭都没有ipv4公网，只有ipv6公网。手机移动网络（包括手机发出的热点）也有ipv6。IPV6方便、低成本为串流建立了良好的基础。使用上述两款软件进行串流并使用openwrt设置网络。皎月连更快捷方便但已经开始收费，倒也不贵可以作为以下搞不定时的一个备选

考虑到会有手机串流的需求，这就会涉及虚拟分辨率的问题。sunshine原版不支持，国内有基地版sunshine能够满足，因此建议部署之前了解下
[国内版本](https://github.com/qiin2333/Sunshine-Foundation)
，直接安装，省去卸载普通版本的麻烦。

同时配套的还有加强的
[Moonlight](https://github.com/qiin2333/moonlight-android/releases/tag/shortcut)

1. 网络设置

一般教程会在路由器wan地址做DDNS，然后本质外网访问域名跳到路由器（通过ipv6协议），然后路由器做端口转发、或socat做IP6-IP4转发。软路由基本是必须的，openwrt下使用
[DDNS-GO](https://github.com/jeessy2/ddns-go)
，结合
>INTERF=br-lan; SUFFIX="6dcb:1863:2bd1:b28f"; ip -6 addr show dev $INTERF | awk '/inet6/ && !/fe80::|deprecated/ {print $2}' | cut -d':' -f1-4 | sed "s/$/:$SUFFIX/"

命令获取局域网内win虚拟机的地址，其中
`6dcb:1863:2bd1:b28f`
为虚拟机ipv6地址后缀，是由mac地址固定生成。

更简捷的方式，直接在win上部署DDNS-GO，设好参数开机运行即可。外网设备直访本机ipv6地址，不需要路由器IP6-4转发了。

在win11虚拟机安装好sunshine后，network设置里打开upnp。

至于打不打开ipv6，在这里应该不重要。毕竟没有为虚拟机的地址单独做DDNS，我们无法直接访问到win11的ipv6地址。回到openwrt，找到socat设置下ip4to6的转发。默认需要的端口如下

我的openwrt还要额外地在防火墙把对应的端口都打开，如果没有为win虚拟机单独做DDNS，访问的是路由器，防火墙应该是接受入站。而如果访问的是win虚拟机的域名，则防火墙类型应该设为接受转发。
> sunshine需要用到3个UDP端口分别传音视频和控制信号，还有一个TCP控制对接握手。
>
>UDP 5353, 47998, 47999, 48000, 48002, 48010
>
>额外还有两个端口应该是对应webUI的，这些不开启转发也不影响。
>
>TCP 47984, 47989, 48010

2. moonlight端设置

本地的其他电脑可以先试下局域网内串流，moonlight只要打开就可以自动搜到局域网内的host端（即本文的win11虚拟机）。首次对接需要在host提交pin码因此在此之前仍需要接上显示屏和键鼠在host端操作。有第一台电脑能实现串流之后，就可以用串流来帮其他新添加的终端（如手机、平板）填pin码。

手机配对host建议断开wifi，用移动网络来测试远程的连通性。在内网即便是用ipv6域名来访问host，本质也是不通过wan口，也就是不受防火墙影响的。反过来说如果手机在内网能用域名连上，但外网连不上，则说明防火墙不通。