# Ping+/Trace+

适度增强的高级Ping/Trace。

## Ping+

<img width="694" height="529" alt="image" src="https://github.com/user-attachments/assets/c990ddc9-51da-4a94-acd1-e8c3fc9c8420" />

这是一个支持自选网卡出口的、支持IPv4/IPv6双栈、支持ICMP/UDP/TCP三协议的Ping测试器。

相比系统Ping功能适度增强，更加实用，体积小巧。（UDP Ping是怎么Ping的？看后文QA）

****10.2607.1.0本功能更新了频率设置（Tickrate）、10.2607.1.1版本更新了测试结果折线图显示。****

Tickrate设置支持1、2、4、8、16、32、64、128tick。

****现在你可以以自己喜欢的tick来发起连续Ping测试，以测试特定网络稳定性****

Socket模拟测试时，精度为0.1ms，兼容模式精度为1ms。

每次Ping的延迟分层设色显示，一目了然；提供简单的结果统计，显示最低/最高延迟及其所在位置，显示平均延迟和丢包率。

支持一键保存本次测试结果。

<img width="694" height="529" alt="image" src="https://github.com/user-attachments/assets/d45e8543-aa4d-47c5-bb10-6ec1580a61fe" />

<img width="694" height="349" alt="image" src="https://github.com/user-attachments/assets/9f7f520b-f2c3-42a5-b0ea-3d0d2dc61a8d" />

## Trace+

<img width="694" height="529" alt="image" src="https://github.com/user-attachments/assets/a1587a29-f057-44e4-af2b-abab847ed717" />

这是一个支持自选网卡出口的、支持IPv4/IPv6、支持ICMP/UDP/TCP三协议的Trace测试器。相比系统Trace适度增强，相比其他第三方Trace软件更加轻量。

不像NextTrace那样依赖防火墙服务和驱动，**查询器X内置两种方法实现**：

**原生方法无需任何防火墙服务即可正常测试IPv4 UDP/TCP Trace且结果准确**（当然测试过程中也需要关闭防火墙或放行ICMP协议，软件内已提供一键操作按钮）。

**10.2607.2.0版本后也加入了NextTrace同款网络驱动，支持同样的高精度测试**（ICMP协议不使用本驱动，TCP/UDP协议下IPv4优先使用、有问题则回退原生实现，IPv6必须使用本驱动）

提供每跳归属地参考（IP2RG数据库精度有限，归属地仅供参考，有疑惑的建议还是单独查一下对应IP）

**Trace+于10.2607.1.1版开始支持了MTR测试模式，欢迎使用**

支持一键保存本次测试结果。

<img width="694" height="780" alt="image" src="https://github.com/user-attachments/assets/f7a8a89a-09f6-43ce-83ae-1d01ff5b2bde" />

<img width="694" height="784" alt="image" src="https://github.com/user-attachments/assets/cb9f577c-8910-4144-8b0b-b94fc090efef" />

## 常见问题QA

### 抖动是怎么计算的？

抖动是计算最近1秒内的抖动情况。

抖动计算举例：

[测试设置] 网卡10.23.0.15 (以太网) / 协议ICMP / 超时500ms / 字节32 / Tick4

...

[18:38:21.811] (5) ICMP成功: 202.38.64.246 =18.213ms TTL=51

[18:38:22.056] (6) ICMP成功: 202.38.64.246 =19.237ms TTL=51

[18:38:22.311] (7) ICMP成功: 202.38.64.246 =26.360ms TTL=51

[18:38:22.556] (8) ICMP成功: 202.38.64.246 =14.293ms TTL=51

[18:38:22.806] (9) ICMP成功: 202.38.64.246 =9.212ms TTL=51

[18:38:23.060] (10) ICMP成功: 202.38.64.246 =17.302ms TTL=51

[18:38:23.080] 正在停止上次测试

[停止时间] 2026-06-29 18:38:23

 ■ 用户手动停止测试

低 9.212ms(9)

高 26.360ms(7)

均 16.542ms

抖 -8.090ms(0.0%)

最近 1 秒内窗口中有 4 次跳变（第 6→7→8→9→10 跳）

│ 19.237→26.360 │ +7.123  │

│ 26.360→14.293 │ -12.067 │

│ 14.293→9.212  │ -5.081  │

│ 9.212→17.302  │ +8.090  │

幅度 = (7.123 + 12.067 + 5.081 + 8.090) / 4 = 8.090ms（这一秒内每跳平均波动约 8ms）

符号 = 总和 7.123 - 12.067 - 5.081 + 8.090 = -1.935 → 负号（延迟整体下行）

### Ping的时候时不时丢包？

可以看看是不是指定了网卡。只要选择的不是“系统默认 (ICMP兼容模式)”就是指定了网卡，C#的Socket就是这样有概率丢包的，俺也不知道为什么。

目前来说经过大量优化，丢包减少了很多。如果追求极限稳定的话，尽量还是使用“系统默认 (ICMP兼容模式)”，或者第三方更专业的Ping软件。

Ping+和Trace+的代码已开源，如果您有更好的修改建议，欢迎PR或Issue或者加群联系。

### UDP Ping的原理？

由于UDP协议是无连接的，很难去量化具体的延迟是多少。

**查询器X采用了一种新的思路：我们模拟了常见UDP应用的协议（DNS、NTP、STUN），测量本机向对应服务器发送请求 到 服务器发回数据 的全程耗时，作为这一次的UDP延迟。**

如果不是这些端口的话，会向目标发送填0数据，看目标是否会响应回来。

做都做了，目前看还是有一定意义的。Ping+和Trace+的代码已开源，如果您有更好的修改建议，欢迎PR或Issue或者加群联系。

### Trace过程全部丢包？

如果未使用管理员身份运行、未放行/关闭防火墙，测试TCP/UDP Trace时会全部丢包。

**特定端口测试如UDP53等也会全部丢包，**

**这不是查询器X的问题，即使是nmap、NextTrace这类专业软件也会丢、也要求管理员和关闭防火墙使用。**

查询器X提供了一键提权管理员、一键关闭防火墙/加入放行规则，请操作后再试。

<img width="668" height="523" alt="image" src="https://github.com/user-attachments/assets/2f68730f-adc0-4fcb-bc36-9a32e0871ef5" />

<img width="668" height="523" alt="image" src="https://github.com/user-attachments/assets/150df753-00e2-441b-9d8d-1440fba3b8d9" />

### Ping/Trace过程被杀毒软件报毒？

**由于采用的是手搓Socket模拟的，并不是标准的Ping、Trace网络测试，**

**10.2607.2.0以后版本还内置了专业网络驱动，该驱动也有风险被拦截**

可能会被杀毒软件拦截，建议关闭杀毒软件使用。

相关源代码已开源，有条件的可以参阅了解测试原理。