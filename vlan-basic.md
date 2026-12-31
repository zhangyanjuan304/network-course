# VLAN 基础与单交换机划分

<video controls width="100%"><source src="./assets/video/vlan-basic.mp4" type="video/mp4"></video>

## 知识点小结

**不划 VLAN 会怎样**

一台交换机不配 VLAN，所有端口默认都在 VLAN 1，也就是同一个广播域。PC-1 发一个广播帧（目的 MAC 全 F），交换机会向其余每个端口各复制一份。四台还好，四百台就是成倍的副本，占带宽、耗 CPU，这就是广播风暴的隐患。

**VLAN 是什么**

VLAN 全称 Virtual LAN，虚拟局域网，关键在"虚拟"两个字：不是再买一台交换机，而是在一台交换机内部，逻辑上切出几个互不相干的小局域网。像用隔断把一个大房间分成几间——隔断是虚拟的，但隔离是真的。

- 一个 VLAN 就是一个广播域，广播帧只在所属 VLAN 内转发，绝不跨到别的 VLAN。
- VLAN 靠编号区分，范围 1～4094，这个上限来自帧头里 12 位的 VLAN ID 字段。
- VLAN 1 是默认 VLAN，出厂时所有端口都在里面。2～4094 可以自己规划，按整十编号更好记（10 教学、20 办公、30 财务）。

**配置就三步，顺序不能乱**

```text
system-view
vlan 10
 name teaching        # 名字是给人看的，不影响转发
quit
vlan 20
 name office
quit

interface GigabitEthernet 0/0/1
 port link-type access
 port default vlan 10
```

1. **建 VLAN**：`vlan 10` 之后，这个 VLAN 才真正存在交换机里；刚建好时里面一个端口都没有，只是个空壳。
2. **把接口加进去**：先 `port link-type access` 定类型，再 `port default vlan 10` 指定归属。顺序反了会报错。access 口的作用是：从这儿进来的帧一律打上本 VLAN 的标签。
3. **验证**：`display vlan`。输出里能看到每个 VLAN 的编号、名字和包含的端口。**Ports 那一栏是空的，说明端口根本没加进去**——这是新手最常见的坑。

**同 VLAN 通，跨 VLAN 不通**

- 同一个 VLAN 内，二层直接互通。
- 不同 VLAN 默认隔离：帧送到交换机，一问出口属于别的 VLAN，跨域不允许，直接丢弃。这是设计出来的行为，不是故障，别急着去查网线。
- 要互通只能往上走一层，靠路由器或三层交换机的 VLANIF 接口做一次转发。记住八个字：**VLAN 隔离在二层，互通靠三层**。

## 随堂自测

**Q1. 一台交换机没有划分 VLAN，它有几个广播域？**

- A. 一个
- B. 两个
- C. 每个端口一个

<details><summary>👉 查看答案与解析</summary>

**答案：A**

所有端口默认都在 VLAN 1，所以整台交换机只有一个广播域。划分 VLAN 之后才会出现多个域。

</details>

**Q2. 要把接口 1 划入 VLAN 10，正确的配置顺序是？**

- A. 直接 `port default vlan 10`
- B. 先 `port link-type access`，再 `port default vlan 10`
- C. 先指定默认 VLAN 再改类型

<details><summary>👉 查看答案与解析</summary>

**答案：B**

必须先把接口类型设成 access，才能指定默认 VLAN。顺序反了会报错；类型不改，端口根本认不了这个 VLAN。口诀：先定类型，再定 VLAN。

</details>

**Q3. PC-1 在 VLAN 10，PC-4 在 VLAN 20，互相 ping 不通，最可能的原因是？**

- A. 网线断了
- B. 交换机没上电
- C. 两个 VLAN 之间没有三层转发

<details><summary>👉 查看答案与解析</summary>

**答案：C**

二层默认隔离，跨 VLAN 必须经过路由器或三层交换机的 VLANIF 接口。如果连三层网关都还没配，ping 不通是正常现象，不是故障。排障第一步：先确认这两台机器是不是同一个 VLAN。

</details>

<a href="./assets/html-source/vlan-basic.html" target="_blank">点击查看原始动画 HTML</a>
