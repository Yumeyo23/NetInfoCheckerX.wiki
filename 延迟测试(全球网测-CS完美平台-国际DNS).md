# 延迟测试

通过测试到全国骨干网/游戏服务器/国外DNS服务器的延迟，直观的显示出网络国内/国外/游戏性能。

测试界面支持选择网卡出口测试。全部测试采用32字节 ICMP Ping，显示格式: 延迟ms(TTL)

指定网卡时使用自建Socket实现，偶尔会延迟猝增（表现为突然爆红或者丢包一下）

可切换网卡为"系统默认(ICMP兼容模式)"使用原生Ping更稳定，但不能指定网卡出口。

<img width="524" height="536" alt="image" src="https://github.com/user-attachments/assets/b63a354d-dfdc-4282-9d5c-fe69c2391cd5" />
<img width="766" height="445" alt="image" src="https://github.com/user-attachments/assets/acdae5bd-99ae-4a65-9ee3-1f24333b867a" />
<img width="524" height="628" alt="image" src="https://github.com/user-attachments/assets/674337c4-0108-465c-a391-b29f954c1867" />

### 延迟测试-全球网测：是“全球网测”App的“北上广成武”五个地区的三网节点。

<img width="524" height="536" alt="image" src="https://github.com/user-attachments/assets/1c11332b-9869-43d1-a123-c3d43368e4d5" />

这些IP的纯净度与优先级均非常高，部分地区甚至和当地DNS同一个段，基本可以代表当地最优网络水平。测试本机到全国核心地区顶级IP的延迟水平，可以体现出当前网络的最佳状态。

当前仅支持ipv4测试，后续有计划增加ipv6测试。

### 延迟测试-CS完美平台：是cs2完美世界竞技平台的天梯匹配服务器。

<img width="766" height="445" alt="image" src="https://github.com/user-attachments/assets/6e642aa3-4400-4c5f-921c-41bc95e279d9" />

挑选了几个地区不同段的IP制成测试。是作者每次游戏时抓取并保存的，是真实的游戏服务器CDN的IP。到这些服务器IP的延迟，大体可以反映实际游戏的延迟体验。

注：游戏采用udp协议，本测试采用icmp协议，故不能完全代表游戏延迟，只做大致参考。

### 延迟测试-国际DNS：是选择的一批对应国家主流的、国内能Ping通的DNS服务器。

<img width="524" height="628" alt="image" src="https://github.com/user-attachments/assets/cf86620b-08e1-481d-a2d8-da86cd997cd0" />

挑选了一批全球各地的主流的DNS，测试本机网络ICMP出国性能

注：游戏采用udp协议，本测试采用icmp协议，故不能完全代表游戏延迟，只做大致参考。

## 常见问题QA

#### 这个测试可以说明什么？

可以反映当前选择网卡**到全国主要节点的几乎最低的延迟**/CS完美世界平台的延迟/ICMP出国延迟：

全球网测的这些节点IP都是非常高优先级的，有些甚至就是当地DNS同一个段。能被设为全省默认DNS的IP段，你可以思考一下其含金量。测试你到他们的延迟，基本上就是当前到对应地区最低的延迟。

CS2完美平台则是到CS2这款游戏实际服务器的ICMP延迟。至于为什么不做别的游戏，原因1：个人只打CS；2：瓦在游戏内不能查看服务器，后台因为ACE反作弊的问题也不可以开调试软件；3：其他游戏太多不好做，做一个个人常用的够了

#### 默认超时是多少？

本部分超时被定义为1秒，不可修改，Ping国际DNS超时是2秒。

请注意前文提示，由于Socket自身的原因，如果指定网卡测试（选择的不是“系统默认ICMP兼容模式”），有概率就会出现偶尔丢几个包，这是正常的，不一定是真实丢包

目前还没研究出来这是为什么，后面有空再看，极度追求稳定的，建议使用ICMP兼容模式，使用系统原生Ping方法这种不稳定因素会减少很多