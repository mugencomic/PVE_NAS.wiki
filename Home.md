本次一体NAS欲实现功能：
1. 虚拟机windows打游戏
2. 另一张计算卡使用vGPU分散来用，分别用于解码、AI人脸识别、TTS语音服务器等等
3. 下挂NAS系统选择TrueNAS，因为PVE原生没有硬盘休眠且挂载非空盘麻烦，必然需要额外的NAS系统
4. BT下载、相册、影音docker放NAS系统里

配置
* CPU：QTJ1，八核带核显
* 主板：Z170 M8H，8SATA口，1个M.2，具备VT-D，Above 4G decoding功能
* 内存：32G
* 网络：板载千兆口作为管理口，插一个2.5G网卡作为虚拟机共用
* 显卡1：2080S
* 显卡2：Tesla P4
 