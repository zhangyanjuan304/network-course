# Trunk 链路与跨交换机 VLAN

<video controls width="100%"><source src="./assets/video/vlan-trunk.mp4" type="video/mp4"></video>

## 知识点小结

**为什么需要 Trunk**

一台交换机的端口有限，真要铺开就得几台一起干活。同一个 VLAN 的电脑被分到两台交换机上，最直接的办法是一个 VLAN 拉一根线过去——三根线、口不够、还容易接错。于是只留**一根线**，让它在同一条缆上承载所有 VLAN，这根线就叫 Trunk 链路。

**两种端口，一句话分清**

- **Access 接口**：接电脑的那个口，只属于一个 VLAN，出去的帧**不带标签**（普通电脑看不懂标签）。
- **Trunk 接口**：两台交换机之间的那个口，同时承载 VLAN 10、20、30，帧**必须带标签**。
- 记住：Access 一个 VLAN 不带标签；Trunk 多个 VLAN 必须带标签。

Trunk 像多车道：物理上只有一根线，逻辑上每个 VLAN 各走一条车道。

**标签是怎么加上去的**

帧从 Access 口进来，交换机要把它送进 Trunk，得先说明它属于哪个 VLAN——办法是在帧头插入 4 个字节的 VLAN 标签（802.1Q），把 VLAN ID 写进去。标签像快递面单一样贴在帧头，帧就变成了带标签的 Tagged 帧。

到了对端 Trunk 口，交换机先看标签里的 VLAN ID（而不是看线从哪来），查表找到属于这个 VLAN 的端口，再把标签剥掉，从 Access 口送出去。电脑收到的是干干净净的普通帧，压根不知道中间有标签。

整个循环就三步：**进 Access 打标签 → 带标签过 Trunk → 出 Access 去标签**。

**Trunk 的白名单**

Trunk 口不是来者不拒。**默认只放行 VLAN 1**，其他 VLAN 必须在白名单里写清楚：

```text
interface GigabitEthernet 0/0/24
 port link-type trunk
 port trunk allow-pass vlan 10 20
```

VLAN 30 没写进名单，它的帧到了 Trunk 口直接被丢掉，根本过不了这根线。配 Trunk 就两步：先 `link-type trunk`，再写 `allow-pass` 白名单。

**本征 VLAN（Native VLAN / PVID）**

Trunk 上所有 VLAN 的帧都带标签，**只有一个例外：本征 VLAN 的帧不打标签**。华为设备里它由 PVID 决定，默认是 VLAN 1，两端必须配成一样。

如果一端是 1、另一端是 10，那个没标签的帧就会被对端认成 VLAN 10，直接串线。

## 随堂自测

**Q1. Access 接口和 Trunk 接口，最本质的区别是什么？**

- A. 接口速率不同
- B. 一个只承载一个 VLAN，一个承载多个 VLAN
- C. 一个用光纤、一个用网线

<details><summary>👉 查看答案与解析</summary>

**答案：B**

Access 接口只属于一个 VLAN，Trunk 接口能同时承载多个 VLAN。标签只是手段：Access 出帧不带标签，Trunk 上除了本征 VLAN 都要带标签。

</details>

**Q2. 一个帧在 Trunk 链路上传输时，是什么样子？**

- A. 完全不带标签
- B. 带着 VLAN 标签
- C. 被拆成两半

<details><summary>👉 查看答案与解析</summary>

**答案：B**

Trunk 上必须带标签，对端才知道它属于哪个 VLAN。唯一的例外是本征 VLAN，它的帧不打标签。

</details>

**Q3. 关于本征 VLAN，下面哪个说法是正确的？**

- A. 在 Trunk 上也要带标签
- B. 只能是 VLAN 1
- C. 不打标签，而且两端必须一致

<details><summary>👉 查看答案与解析</summary>

**答案：C**

本征 VLAN 在 Trunk 上不打标签，两端的 PVID 必须一致。不一致的话，不带标签的帧会被对端认错 VLAN，也就是串线。

</details>

<a href="./assets/html-source/vlan-trunk.html" target="_blank">点击查看原始动画 HTML</a>
