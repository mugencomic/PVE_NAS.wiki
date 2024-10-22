如今IPV6方便、低成本为串流建立了良好的基础。使用上述两款软件进行串流并使用openwrt设置网络。皎月连更快捷方便但已经开始收费，倒也不贵可以作为以下搞不定时的一个备选

考虑到会有手机串流的需求，这就会涉及虚拟分辨率的问题。sunshine原版不支持，国内有基地版sunshine能够满足，因此建议部署之前了解下国内版本。

1. 网络设置

一般教程会在路由器wan地址做DDNS，然后本质外网访问域名跳到路由器（通过ipv6协议），然后路由器做端口转发、或socat做IP6-IP4转发。

这一篇
[博客](https://www.dolingou.com/article/configure-openwrt-ipv6-ddns-lan-devices)
则在DDNS-GO中，使用
`ip -6 neigh | awk '/客户端mac地址/{print $1}' | awk '/240/'`
语句，增添配置让路由器对内网设备也进行DDNS。不过路由器和win11防火墙的通信规则依然要打开sunshine需要的端口