为了让个应用可以调用N卡的驱动正常工作，不仅要安装依赖和对应vGPU驱动，还要改好IOMMU等设置实现vGPU的硬件直通
主要参考
[什么值得买这篇文章](https://post.smzdm.com/p/a90w8kz7/)
，仅为方便也将涉及的代码贴出来

#用winSCP打开/etc/default/grub修改如下设置
>GRUB_CMDLINE_LINUX_DEFAULT="quiet"

#intel cpu 改为：
>GRUB_CMDLINE_LINUX_DEFAULT="quiet intel_iommu=on iommu=pt"

#amd cpu改为：
>GRUB_CMDLINE_LINUX_DEFAULT="quiet amd_iommu=on iommu=pt"
