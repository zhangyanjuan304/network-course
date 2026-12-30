# ARP协议原理

<video controls width="100%">
<source src="./assets/video/arp.mp4" type="video/mp4">
</video>

## 知识点小结
ARP（地址解析协议）用于根据已知IP地址查询对应的MAC地址；ARP请求在广播域内广播，应答单播回发起请求的主机。

## 自测习题

**1. ARP协议的作用是？**
- A. 分配IP地址
- B. 把IP地址解析为MAC地址

<details>
<summary>👉 查看答案与解析</summary>
**答案：B**。ARP负责根据已知IP地址查找对应的MAC地址。
</details>

**2. ARP请求报文用哪种方式发送？**
- A. 单播发给目标MAC
- B. 广播发给全网

<details>
<summary>👉 查看答案与解析</summary>
**答案：B**。ARP请求广播给全网，应答才单播给提问者。
</details>

<a href="./assets/html-source/arp.html" target="_blank">点击查看原始动画HTML</a>
