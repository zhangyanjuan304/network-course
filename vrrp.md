# VRRP虚拟路由冗余协议

<video controls width="100%">
<source src="./assets/video/vrrp.mp4" type="video/mp4">
</video>

## 知识点小结
VRRP将多台网关组成一个备份组，由虚拟路由器对外提供服务；虚拟MAC中最后两位对应备份组号VRID；备用设备默认3个通告间隔（3秒）收不到通告即认为Master故障；优先级相同时比较接口IP，地址大者当选。

## 自测习题

**1. 虚拟 MAC 0000-5E00-0101 里的 01，表示什么？**
- A. 备份组号 VRID
- B. 设备的优先级
- C. 接口编号

<details>
<summary>👉 查看答案与解析</summary>
**答案：A**。虚拟MAC最后两位就是备份组号VRID。
</details>

**2. Backup 多久收不到通告，就认为 Master 故障？**
- A. 1 秒
- B. 3 秒
- C. 10 秒

<details>
<summary>👉 查看答案与解析</summary>
**答案：B**。3个通告间隔，默认3秒收不到通告即判定Master故障。
</details>

**3. 两台优先级都是 100，谁当 Master？**
- A. 先配置的那台
- B. 接口 IP 大的那台
- C. 随机选一台

<details>
<summary>👉 查看答案与解析</summary>
**答案：B**。优先级相同时比较接口IP，地址较大者当选Master。
</details>

<a href="./assets/html-source/vrrp.html" target="_blank">点击查看原始动画HTML</a>
