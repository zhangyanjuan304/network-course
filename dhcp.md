# DHCP协议原理

<video controls width="100%">
<source src="./assets/video/dhcp.mp4" type="video/mp4">
</video>

## 知识点小结
DHCP用于自动为主机分配IP地址、子网掩码、网关、DNS等参数；完整过程分为发现（Discover）、提供（Offer）、请求（Request）、确认（Ack）四个阶段。客户端刚入网时以广播寻找服务器，租期过半后改用单播续租。

## 自测习题

**1. 客户端刚入网时，DISCOVER 报文采用哪种通信方式？**
- A. 广播发给整个广播域内的所有设备
- B. 单播发给已知的 DHCP 服务器
- C. 组播发给指定的一组服务器
- D. 任播随机发送给任意一台在线设备

<details>
<summary>👉 查看答案与解析</summary>
**答案：A**。初始无IP，客户端不知道服务器在哪，只能广播寻找DHCP服务器。
</details>

**2. 租期过半后，客户端续租时使用什么方式与服务器通信？**
- A. 再次广播，询问网络里所有服务器
- B. 以组播方式发给网关转发给服务器
- C. 单播直接发给为自己分配地址的 DHCP 服务器
- D. 不需要发送报文，等待服务器自动续期

<details>
<summary>👉 查看答案与解析</summary>
**答案：C**。已有IP后续租走单播，不再广播；若单播续租失败，到87.5%再改为广播重求。
</details>

<a href="./assets/html-source/dhcp.html" target="_blank">点击查看原始动画HTML</a>
