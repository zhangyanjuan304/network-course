# IS-IS路由协议

<video controls width="100%">
<source src="./assets/video/isis.mp4" type="video/mp4">
</video>

## 知识点小结
IS-IS（中间系统到中间系统）是链路状态路由协议，用于自治系统内路由；广播网中选举的指定中间系统称为DIS，没有备用BDR；L1路由器通过L1/L2通告的ATT位生成去往其他区域的默认路由。

## 自测习题

**1. 广播网上被选出的代表叫什么？**
- A. DR
- B. DIS
- C. BDR

<details>
<summary>👉 查看答案与解析</summary>
**答案：B**。IS-IS选举的指定中间系统为DIS，没有备用的BDR。
</details>

**2. L1 路由器去其他区域，靠什么生成默认路由？**
- A. 手工配置静态默认路由
- B. L1/L2 通告的 ATT 位
- C. 广播网选出的 DIS

<details>
<summary>👉 查看答案与解析</summary>
**答案：B**。L1/L2在LSP中置位ATT位，L1路由器据此生成去往其他区域的默认路由。
</details>

**3. 多台 LSDB 完全一致，路由表一定相同吗？**
- A. 不一定相同
- B. 一定相同
- C. 完全不同

<details>
<summary>👉 查看答案与解析</summary>
**答案：A**。地图一样，但每台路由器以自己为根计算最短路径树，路由表不一定相同。
</details>

<a href="./assets/html-source/isis.html" target="_blank">点击查看原始动画HTML</a>
