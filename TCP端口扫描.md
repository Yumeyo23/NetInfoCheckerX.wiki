# TCP端口扫描

<img width="554" height="519" alt="image" src="https://github.com/user-attachments/assets/1bae3f78-9c97-4df9-9f57-ad7e9f3b4da5" />

查询器X提供了一个简单的TCP端口扫描器。

通过TcpClient尝试与被测目标的选定端口握手，以探测目标端口是否开启。

这个功能目前只支持扫描TCP端口，不支持扫描其他协议的端口。适合要求不高的时候使用，如有更高要求可以使用[[PortScan](https://www.the-sz.com/products/portscan/)](https://www.the-sz.com/products/portscan/)、[[Network Scanner](https://www.softperfect.com/products/networkscanner/)](https://www.softperfect.com/products/networkscanner/)等软件



## 常见问题QA

### 相比其他扫描器会扫漏一些端口？

1、建议看看他们的端口协议，我们的只用了TcpClient，只支持TCP端口的扫描

2、可以适当减少线程、加大超时，如果扫的是外网，超时太低线程太多确实可能会扫漏，别人的软件也会漏