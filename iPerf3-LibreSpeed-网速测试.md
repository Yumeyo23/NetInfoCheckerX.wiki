# iPerf3测速工具  LibreSpeed开服器

## iPerf3测速工具

iPerf是一款广泛使用的测速工具，相较于传统的网速测试，iPerf的额外开销更小，能跑出更高的速度，反映物理带宽极限。

查询器X为iPerf3编写了直观的GUI界面，你不再需要记忆复杂的命令和各种脚本，只需轻点鼠标即可发起测试。

<img width="549" height="299" alt="image" src="https://github.com/user-attachments/assets/5b5b5ab2-4fce-4db7-9ba8-061f33a820be" />

查询器X集成了服务端（Server）与客户端（Client），无论是想让本机作为“终点”还是“起点”都能轻松应对。

支持自由配置线程数、限速、协议、测试时长等核心参数，支持 TCP/UDP 协议切换。

> [!NOTE]
>
> 一个iPerf服务器同时只能处理一个客户端的测速请求。

## LibreSpeed服务端

LibreSpeed是一款开源轻量级测速项目，国内几乎所有大学测速网或个人搭建的测速服务都基于LibreSpeed。

<img width="478" height="242" alt="image" src="https://github.com/user-attachments/assets/c89bd495-1bff-4e39-ba5f-a7844f921a0f" />

查询器X已更新LibreSpeed一键开服功能，测速终端无需安装任何软件/插件，只需要使用浏览器访问服务器对应的地址，即可直接发起测速。

查询器X大幅简化了服务器搭建门槛，最快只需点击一次“开服”即可完成开服。你也可以绑定到特定网卡开服，只监听特定网卡的测速请求。

<img width="1332" height="825" alt="image" src="https://github.com/user-attachments/assets/8aac22f3-3218-4efb-b5d5-77fb1d40c39e" />



## 常见问题QA

### 为什么感觉LibreSpeed测速结果没有iPerf高？

这两款工具测速原理不同。

iPerf工作在传输层，数据包极其精简，极限性能更强； LibreSpeed基于应用层HTTP协议，还受限于浏览器性能和WebSocket封装等，极限性能比iPerf差一些，速度越快差距越大。**通常iPerf更接近硬件极限的速度，但5Gbps以内速度的情况下两者差距不大**。

如想测试更接近物理极限的速度，尽量测试iPerf；想模拟日常使用真实网速，LibreSpeed的参考价值更高。

### 是否可以公网使用查询器X的iPerf或LibreSpeed？

当然可以。查询器X大幅降低了这两个工具的开服难度，只要你愿意，你完全可以使用查询器X来开服。

**只需要将对应端口于公网放通即可实现公网使用，但请注意以下几个细节：**

1、iPerf服务端，需要防火墙放行程序目录下iperf3.exe的对应端口，查询器X只负责设置GUI，不干涉测试，核心测试逻辑由原版iperf3.exe完成。

2、LibreSpeed服务端，需要防火墙放行查询器X的对应端口，开服和后端等核心测试逻辑是查询器X负责完成。

查询器X的iperf使用的是[iperf3-win-builds](https://github.com/ar51an/iperf3-win-builds/releases)，LibreSpeed开服后端使用[EmbedIO](https://www.nuget.org/packages/EmbedIO)。

**开服稳定性、并发数等详细信息，请参考对应项目的介绍。查询器X不对稳定性等做任何保证。只建议在有需要情况使用这两个功能，长期稳定开服请选择更专业的软件。**


## 网速测试(上传/下载)

<img width="489" height="399" alt="image" src="https://github.com/user-attachments/assets/75efbded-57ab-45f2-966d-e6cf9904a9fa" />

本功能用于测试指定网卡的下载/上传速度。

不同于其他测速工具，**本工具不内置测速节点，需要你自行挑选喜欢的测速链接。具体要求请查看仓库中的Wiki `其他自定义配置编写指南.md`**

测速链接要求：

下载测试：必须放文件直链，也就是浏览器或者 IDM/NDM 打开能直接下载的链接

上传测试：必须放允许 POST 随机数据的链接。

上传测试原理：程序会从链接中无重复随机抽取指定数量的地址，生成指定大小的随机二进制数据，直接 POST 上传。每个节点独立执行设定循环次数；HTTP 状态码本身不算传输异常。





