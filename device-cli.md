# 网络设备与命令行基础

<video controls width="100%"><source src="./assets/video/device-cli.mp4" type="video/mp4"></video>

## 知识点小结

**交换机与路由器的分工**

- 交换机工作在**二层**，认的是 MAC 地址。同一个网段内转发（邻居串门）由它完成：查 MAC 地址表，从对应端口送出去，不出局域网。
- 路由器工作在**三层**，认的是 IP 地址，手里握着一张路由表。跨网段、出公网必须经过它。
- 一句话记住：交换机是分发员，路由器是关口。

**华为设备的三层视图**

| 视图 | 提示符 | 能干什么 | 怎么进 |
|---|---|---|---|
| 用户视图 | `<Huawei>` | 只能查看，改不了配置 | 登录后默认 |
| 系统视图 | `[Huawei]` | 改全局配置：设备名、VLAN、路由 | `system-view` |
| 接口视图 | `[Huawei-GigabitEthernet0/0/1]` | 配置单个接口 | `interface GigabitEthernet 0/0/1` |

退一层用 `quit`，一步回到最顶层用 `return` 或 `Ctrl+Z`。提示符的形状就是你现在所在的位置，敲命令前先看它。

**两个必做动作**

- `sysname R1`：给设备改名，不然一屋子 Huawei 分不清谁是谁。
- `save`：把配置写进 flash，断电不丢。不保存，重启就回到出厂状态。

**排障顺序：先看状态，再猜原因**

1. `display interface brief` —— 两个 up 才是真的好。物理 up、协议 down，说明线通了但对端没开，或者速率/双工协商不一致、端口被 shutdown。这一步能把故障范围直接砍一半。
2. `display mac-address` —— 谁挂在哪个口一目了然。表项默认 300 秒不刷新就老化；同一个 MAC 在两个端口之间跳，八成有环路。
3. `display ip interface brief` 看自己有没有地址 → `ping` 网关测直连 → `arp` 看 IP 有没有解析成 MAC → `tracert` 看断在第几跳。
4. `display current-configuration` 核对配置，改完记得 `save`。

## 随堂自测

**Q1. 从用户视图进入系统视图，用哪条命令？**

- A. `enable`
- B. `system-view`
- C. `interface GigabitEthernet 0/0/1`

<details><summary>👉 查看答案与解析</summary>

**答案：B**

用户视图只能看，`system-view` 才进系统视图。`enable` 是思科的说法；`interface` 是再往下一层的接口视图。

</details>

**Q2. 交换机转发数据帧，查的是哪张表？**

- A. 路由表，按 IP 网段找出口
- B. MAC 地址表，按目的 MAC 找端口
- C. ARP 表，把 IP 换成 MAC

<details><summary>👉 查看答案与解析</summary>

**答案：B**

交换机在二层，查 MAC 地址表之后只从一个口送出去。路由表是路由器用的；ARP 表只负责地址解析。

</details>

**Q3. 看到 PHY up、Protocol down，最可能是？**

- A. 线没插好，物理层断了
- B. 线通了，但对端没开，或者协商不匹配
- C. 交换机没配 IP 地址

<details><summary>👉 查看答案与解析</summary>

**答案：B**

PHY up 说明物理层是通的，问题出在协商和对端。物理断了 PHY 就是 down；二层口本身不需要 IP 地址。

</details>

<a href="./assets/html-source/device-cli.html" target="_blank">点击查看原始动画 HTML</a>
