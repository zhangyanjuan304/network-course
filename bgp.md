# BGP边界网关协议

<video controls width="100%">
<source src="./assets/video/bgp.mp4" type="video/mp4">
</video>

## 知识点小结
BGP是自治系统之间的路径矢量路由协议，基于TCP 179端口建立邻居会话；AS_PATH中包含本AS号说明路由绕回形成环路，直接丢弃；Local Preference用于自治系统内选路，数值越大越优先，默认100。

## 自测习题

**1. BGP 邻居基于哪个 TCP 端口建立会话？**
- A. 179 端口
- B. 520 端口
- C. 89 端口

<details>
<summary>👉 查看答案与解析</summary>
**答案：A**。BGP基于TCP 179端口建立邻居会话。
</details>

**2. 收到 AS_PATH 里包含本 AS 号的路由，怎么处理？**
- A. 调高优先级后再使用
- B. 继续转发给其他邻居
- C. 直接丢弃，防止环路

<details>
<summary>👉 查看答案与解析</summary>
**答案：C**。路径绕回自己AS说明形成环路，直接丢弃，防止环路扩散。
</details>

**3. Local Preference 的比较规则是什么？**
- A. 越小越优先
- B. 越大越优先
- C. 不参与选路

<details>
<summary>👉 查看答案与解析</summary>
**答案：B**。Local Preference越大越优先，默认值为100。
</details>

<a href="./assets/html-source/bgp.html" target="_blank">点击查看原始动画HTML</a>
