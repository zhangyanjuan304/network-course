# OSPF路由协议

<video controls width="100%">
<source src="./assets/video/ospf.mp4" type="video/mp4">
</video>

## 知识点小结
OSPF是自治系统内部的链路状态路由协议，路由器之间交换链路状态信息（LSDB），各自以自己为根计算最短路径树；Hello参数必须全对，邻居才能升级为邻接关系。

## 自测习题

**1. Hello 参数对不上，邻居会怎样？**
- A. 正常建立邻接
- B. 停在邻居阶段
- C. 直接被选成 DR

<details>
<summary>👉 查看答案与解析</summary>
**答案：B**。参数必须全对才能升级为邻接，参数对不上会停在邻居阶段。
</details>

**2. 四台 LSDB 完全一致，路由表一定相同吗？**
- A. 不一定相同
- B. 一定相同
- C. 完全不同

<details>
<summary>👉 查看答案与解析</summary>
**答案：A**。地图一样，但每台路由器以自己为根计算最短路径树，路由表不一定相同。
</details>

**3. 五台同在一个广播网，不选 DR 要几条邻接？**
- A. 十五条
- B. 五条
- C. 十条

<details>
<summary>👉 查看答案与解析</summary>
**答案：C**。全互联邻接数为 n×(n-1)/2，即十条；选出 DR 后只需 8 条。
</details>

<a href="./assets/html-source/ospf.html" target="_blank">点击查看原始动画HTML</a>
