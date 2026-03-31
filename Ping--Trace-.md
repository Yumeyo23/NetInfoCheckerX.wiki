# Ping+/Trace+

适度增强的高级Ping/Trace。

## Ping+

<img width="668" height="523" alt="image" src="https://github.com/user-attachments/assets/23874873-b607-411b-9952-94a67483fdf0" />

这是一个支持自选网卡出口的、支持IPv4/IPv6双栈、支持ICMP/UDP/TCP三协议的Ping测试器。相比系统Ping功能适度增强，更加实用，体积小巧。（UDP Ping是怎么Ping的？看后文QA）

Socket模拟测试时，精度为0.1ms，兼容模式精度为1ms。

每次Ping的延迟分层设色显示，一目了然；

提供简单的结果统计，显示最低/最高延迟及其所在位置，显示平均延迟和丢包率。

支持一键保存本次测试结果。

<img width="668" height="523" alt="image" src="https://github.com/user-attachments/assets/f45bfed4-e9d5-4f86-a938-e2d98f87f733" />

## Trace+

<img width="668" height="523" alt="image" src="https://github.com/user-attachments/assets/09c25658-9187-48bc-ba72-e2094077389d" />

这是一个支持自选网卡出口的、只支持IPv4、支持ICMP/UDP/TCP三协议的Trace测试器。相比系统Trace适度增强，相比其他第三方Trace软件更加轻量。

不像Win平台NextTrace那样依赖防火墙服务，Trace+无需任何防火墙服务即可正常测试UDP/TCP Trace且结果准确（当然测试过程中也需要关闭防火墙或放行ICMP协议，软件内已提供一键操作按钮）。

提供每跳归属地参考（IP2RG数据库精度有限，归属地仅供参考，有疑惑的建议还是单独查一下对应IP）

支持一键保存本次测试结果。

<img width="668" height="770" alt="image" src="https://github.com/user-attachments/assets/6b03f943-13c0-423a-96dd-cbeea3496695" />


## 常见问题QA

### Ping的时候时不时丢包？

可以看看是不是指定了网卡。只要选择的不是“系统默认 (ICMP兼容模式)”就是指定了网卡，C#的Socket就是这样有概率丢包的，俺也不知道为什么。

目前来说经过大量优化，丢包减少了很多。如果追求极限稳定的话，尽量还是使用“系统默认 (ICMP兼容模式)”，或者第三方更专业的Ping软件。

Ping+和Trace+的代码已开源，如果您有更好的修改建议，欢迎PR或Issue或者加群联系。

### UDP Ping的原理？

由于UDP协议是无连接的，很难去量化具体的延迟是多少。

**查询器X采用了一种新的思路：我们模拟了常见UDP应用的协议（DNS、NTP、STUN），测量本机向对应服务器发送请求 到 服务器发回数据 的全程耗时，作为这一次的UDP延迟。**

如果不是这些端口的话，会随机向目标发送一些数据，看目标是否会响应回来。

做都做了，目前看还是有一定意义的。Ping+和Trace+的代码已开源，如果您有更好的修改建议，欢迎PR或Issue或者加群联系。

### Trace过程全部丢包？

如果未使用管理员身份运行、未放行/关闭防火墙，测试TCP/UDP Trace时会全部丢包。

这不是查询器X的问题，即使是nmap、NextTrace这类专业软件，也要求管理员和关闭防火墙使用。

查询器X提供了一键提权管理员、一键关闭防火墙/加入放行规则，请操作后再试。

<img width="668" height="523" alt="image" src="https://github.com/user-attachments/assets/2f68730f-adc0-4fcb-bc36-9a32e0871ef5" />

<img width="668" height="523" alt="image" src="https://github.com/user-attachments/assets/150df753-00e2-441b-9d8d-1440fba3b8d9" />

### Ping/Trace过程被杀毒软件报毒？

由于采用的是手搓Socket模拟的，并不是标准的Ping、Trace网络测试，可能会被杀毒软件拦截，建议关闭杀毒软件使用。

相关源代码已开源，有条件的可以参阅了解测试原理。