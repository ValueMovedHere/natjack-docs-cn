# 一类针对网络基础设施设备的新型攻击

**A NEW ATTACK CLASS AGAINST NETWORK INFRASTRUCTURE DEVICES**

| | |
|---|---|
| **作者** | Malcolm Stagg（独立研究员，Independent Researcher） |
| **机构** | SODIUM-24, LLC |
| **文档** | NatJack White Paper（NatJack 白皮书） |
| **版本** | Revision 1.0（2026 年 8 月） |
| **版权** | © 2026 SODIUM-24, LLC · www.sodium24.com |

> *因为耶和华赐人智慧，知识和聪明都由他口而出。*
> *——《箴言》2:6（Proverbs 2:6）*

---

## 致谢

我从未打算从事这一领域的研究。四年前，也就是 2022 年 3 月，出于上帝的恩典，我似乎是偶然间观察到一种异常的路由器行为，从此开始了这段研究之旅。

在我研究并发展这套攻击方法的过程中，非常感谢家人与朋友的支持。我特别感谢我的母亲 Vicki Stagg 和弟弟 Andrew Stagg，感谢你们无条件的支持。衷心感谢 Neil Graves 帮我购置路由器、查找冷门的协议文档，并就如何处理一次复杂的漏洞披露给出建议。

感谢所有参与本次研究的厂商，以及 CERT/CC。

Summer Moon 的朋友们：我很享受在店里和你们一起度过、喝着美味咖啡完成这个项目大部分工作的时光。别担心，我没黑你们的路由器！

愿荣耀归给上帝。

---

## 1. 执行摘要（Executive Summary）

**NatJack** 是一类新披露的网络地址转换（NAT, Network Address Translation）表操纵攻击，对当今绝大多数执行 NAT 的虚拟与物理网络基础设施均有效。受影响的系统包括目前无处不在的、基于 Linux Netfilter 的路由器。利用这类攻击，攻击者可以劫持穿越 NAT 的既有 TCP 连接、截获并恶意篡改 UDP DNS 响应，以及发起拒绝服务攻击。

NatJack 攻击类影响的是整个虚拟与物理网络基础设施设备生态。首轮协同披露通过 CERT/CC 案例 **VU#268870** 向 13 家受影响的厂商进行。研究者在 **23 款产品、32 种配置**上完成了深入测试，形成 **95 份漏洞报告**，将本文描述的问题对应到各个具体产品实现，并已披露给相关厂商。该攻击类于 **2026 年 8 月 6 日在 Black Hat USA** 上公开披露。

所有经过测试的、执行任何形式网络地址转换的路由器与网络基础设施设备，都被发现存在部分或全部 NatJack 攻击的脆弱性，其中包括许多采用完全不同代码库、并不基于 Netfilter 的硬件与软件设备。现代网络基础设施大多依赖一些自其最初设计以来数十年未曾受到挑战的设计假设。尽管这些假设在协作式的网络环境中历史上成立，但其中一部分已无法承受对抗性条件。

Linux 内核的 NAT 行为多年来未曾改变，如今在用的几乎所有基于 Linux 的路由器似乎都受影响。此外，Docker 和 Kubernetes 等系统通常使用 Netfilter 实现其网络桥接，因此同样受此攻击类影响。许多面向容器化与虚拟化的公有云服务也受到类似影响。

这类攻击可能被用于针对 workplace（办公场所）、酒店、手机网络，以及任何其他由多名用户共享路由器或 CGNAT（运营商级 NAT）的网络环境。运行不可信容器或虚拟机的本地与云环境同样可能成为目标。在某些情况下，这些攻击可能难以被发现，因为攻击者可以在攻击报文上操纵 TTL（time-to-live，生存时间）值，使报文恰好只到达目标 NAT 就不再继续传播。诸如 HTTP、DNS、各类基于 Telnet 的专有实现，以及 SMTP、IMAP 等邮件协议，在未经强加密使用时都可能受到劫持攻击的影响。

其中影响最大的或许是 **TCP 劫持攻击**：位于 NAT 下游（downstream）¹ 的攻击者可以覆写 NAT 表中的条目，将本应发往另一台下游主机的 TCP 流量重定向到攻击者自己。劫持一条 TCP 连接后，攻击者便能以受害者身份与目标服务器直接通信，从而可能访问敏感数据、绕过认证机制，并发送恶意构造的数据。在特定条件下，本文所演示的行为使得针对真实 HTTP 连接实施中间人（MITM, man-in-the-middle）攻击成为可能。

这些 NAT 表攻击中有许多与 ARP 毒化（ARP poisoning）攻击的影响类似，却能绕过现有的一切缓解措施。在 ARP 攻击会失效的场景下，NatJack 仍可能实施变体攻击，包括存在多级 NAT 的场景，以及攻击者与受害者位于完全不同的子网和广播域、仅有同一个 NAT 作为共同点的场景。

这是一个超越任何单一实现的系统性问题，已发现大量各不相同的 NAT 实现存在脆弱性。本报告主要聚焦于 Netfilter 这一具有代表性的开源实现。测试与首轮披露面向以下厂商进行：

- Amazon AWS
- Apple
- Cisco
- Docker
- FreeBSD
- Google / Google Cloud
- Kubernetes
- Linux Kernel
- Microsoft / Azure
- NETGEAR
- OpenBSD
- OpenWRT
- SpaceX Starlink

受测产品的补丁状态更新将发布在 https://natjack.io。

> **脚注 1**：Downstream（下游）指路由器的 LAN 侧，终端在此被分配来自 RFC 1918 私有地址空间的 IP。Upstream（上游）指路由器的 WAN 侧，其可能是私有地址空间，也可能是公有地址空间，具体取决于网络配置。

---

## 2. 攻击影响（Impact of Attacks）

本白皮书描述了五类漏洞，其严重程度与影响如下：

### 2.1. 漏洞 1：拒绝服务（Denial of Service）

- **典型严重性评分**²：7.4（High，高危）
- **向量字符串**：`CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:N/I:N/A:H`

攻击者可以有效阻止所有其他用户创建任何新连接，或访问任何网络与互联网资源，严重影响可用性。

### 2.2. 漏洞 2：受害者 IP 与端口信息泄露（Victim IP and Port Information Disclosure）

- **典型严重性评分**：4.7（Medium，中危）
- **向量字符串**：`CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:L/I:N/A:N`

攻击者获知受害者的子网 IP 与临时端口（ephemeral port），一般不被视为严重的信息泄露（少数情况例外，例如任何关于"与某特定目标服务器存在连接"这一事实的信息都可能被视为敏感信息）。然而，这类知识使攻击者能够针对该连接发起其他攻击，而这些后续攻击对机密性、完整性和可用性的影响可能要大得多。

### 2.3. 漏洞 3：UDP DNS 劫持（UDP DNS Hijacking）

- **典型严重性评分**：10.0（Critical，严重）
- **向量字符串**：`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:L`

攻击者可以以一定概率取得本应发往受害者的 UDP DNS 响应的完整内容，包括所请求的主机名，影响机密性。取得 DNS 响应后，攻击者可以利用其中包含的参数和端口构造恶意 DNS 响应并返回给受害者。这可被用于把受害者重定向到攻击者控制的网页，严重影响完整性。攻击者还可以使受害者的 DNS 请求开始失败，从而阻止其访问网络或互联网资源。

### 2.4. 漏洞 4：TCP/IP 劫持（下游欺骗）（TCP/IP Hijacking — Downstream Spoofing）

- **典型严重性评分**：9.6（Critical，严重）
- **向量字符串**：`CVSS:3.1/AV:A/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H`

劫持一条 TCP 连接后，攻击者便能以受害者身份与目标服务器直接通信，从而可能访问敏感数据、绕过认证机制，并发送恶意构造的数据。

攻击者可以接收到目标服务器发往另一客户端的有效 TCP 数据，严重影响机密性。攻击者还可以移除任何既有 TCP 连接，严重影响可用性；并可以冒充受害者向目标服务器发送任意数据，严重影响完整性。在特定条件下，本文所演示的行为使得针对真实 HTTP 连接实施中间人（MITM）攻击成为可能。

### 2.5. 漏洞 5：TCP/IP 劫持（上游欺骗）（TCP/IP Hijacking — Upstream Spoofing）

- **典型严重性评分**：10.0（Critical，严重）
- **向量字符串**：`CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:C/C:H/I:H/A:H`

当攻击者与受害者位于完全不同的子网与广播域、仅有同一个 NAT 作为共同点，且攻击者拥有一个外部可控服务器时，该攻击变体仍能实现 TCP 连接劫持。

劫持一条 TCP 连接后，攻击者便能以受害者身份与目标服务器直接通信，从而可能访问敏感数据、绕过认证机制，并发送恶意构造的数据。该攻击要成功，需要事先知道受害者所使用的外部临时端口。不过，当使用漏洞利用链（exploit chain）时，该端口可以被快速确定，攻击复杂度因而大幅降低。

攻击者可以接收到目标服务器发往另一客户端的有效 TCP 数据，严重影响机密性。攻击者还可以移除任何既有 TCP 连接，严重影响可用性；并可以冒充受害者向目标服务器发送任意数据，严重影响完整性。在特定条件下，本文所演示的行为使得针对使用 HTTP keepalive 的真实 HTTP 连接实施劫持与欺骗攻击成为可能。

> **脚注 2**：每个漏洞的严重程度可能因各家厂商的具体实现而略有差异。

---

## 3. 勘误与修订历史（Errata and Revision History）

**Revision 1.0（2026 年 8 月 24 日）：**

- 首次公开发布。

---

## 4. 目录（Contents）

| 章节 | 页码 |
|---|---|
| 1. 执行摘要（Executive Summary） | 2 |
| 2. 攻击影响（Impact of Attacks） | 3 |
| 　2.1. 漏洞 1：拒绝服务 | 3 |
| 　2.2. 漏洞 2：受害者 IP 与端口信息泄露 | 3 |
| 　2.3. 漏洞 3：UDP DNS 劫持 | 4 |
| 　2.4. 漏洞 4：TCP/IP 劫持（下游欺骗） | 4 |
| 　2.5. 漏洞 5：TCP/IP 劫持（上游欺骗） | 4 |
| 3. 勘误与修订历史 | 5 |
| 4. 目录 | 5 |
| 5. 背景（Background） | 7 |
| 　5.1. 现代网络信任边界 | 7 |
| 　　5.1.1. ARP 欺骗缓解措施 | 7 |
| 　　5.1.2. IP 地址耗尽 | 8 |
| 　　5.1.3. NAT 安全边界 | 8 |
| 　5.2. 网络地址转换 | 9 |
| 　5.3. Linux 内核 Netfilter | 10 |
| 　　5.3.1. NAT 表大小 | 10 |
| 　　5.3.2. 端口分配行为 | 10 |
| 　　5.3.3. 表满行为 | 10 |
| 　5.4. TCP 连接处理 | 11 |
| 　　5.4.1. 报文过滤 | 11 |
| 　　5.4.2. TCP 状态机 | 12 |
| 　　5.4.3. 连接创建 | 13 |
| 　　5.4.4. 连接终止 | 13 |
| 　　5.4.5. RFC 793 半开连接 | 14 |
| 　　5.4.6. RFC 1337 TIME-WAIT 暗杀 | 15 |
| 　5.5. 域名系统（DNS） | 16 |
| 　5.6. 术语 | 16 |
| 　5.7. 相关研究 | 16 |
| 6. 漏洞 1：拒绝服务 | 17 |
| 　6.1. 攻击配置 | 17 |
| 　6.2. 厂商/产品差异 | 18 |
| 7. 漏洞 2：受害者 IP 与端口信息泄露 | 19 |
| 　7.1. 攻击配置 | 19 |
| 　　7.1.1. 端口泄露 | 19 |
| 　　7.1.2. IP 与端口泄露 | 20 |
| 　7.2. 漏洞细节 | 20 |
| 　　7.2.1. Netfilter 端口分配算法 | 20 |
| 　　7.2.2. 端口冲突检测 | 21 |
| 　　7.2.3. 搜索受害者客户端 IP | 21 |
| 　7.3. 厂商/产品差异 | 22 |
| 8. 漏洞 3：UDP DNS 响应劫持 | 23 |
| 　8.1. 攻击配置 | 23 |
| 　　8.1.1. 下游欺骗 | 23 |
| 　　8.1.2. 上游欺骗 | 24 |
| 　8.2. 漏洞细节 | 24 |
| 　　8.2.1. 移除既有条目 | 24 |
| 　　8.2.2. 替换为新条目 | 25 |
| 　　8.2.3. 恶意篡改 DNS 响应 | 25 |
| 　8.3. 厂商/产品差异 | 26 |
| 9. 漏洞 4：TCP/IP 劫持（下游欺骗） | 27 |
| 　9.1. 攻击配置 | 27 |
| 　9.2. 漏洞细节 | 28 |
| 　　9.2.1. 移除既有条目 | 28 |
| 　　9.2.2. 替换为新条目 | 28 |
| 　　9.2.3. 确定受害者端口与序列号 | 29 |
| 　9.3. 厂商/产品差异 | 29 |
| 10. 漏洞 5：TCP/IP 劫持（上游欺骗） | 30 |
| 　10.1. 攻击配置 | 30 |
| 　10.2. 漏洞细节 | 31 |
| 　　10.2.1. 漏洞利用链：确定受害者端口 | 31 |
| 　　10.2.2. 移除既有条目 | 31 |
| 　　10.2.3. 替换为新条目 | 32 |
| 　　10.2.4. 确定序列号 | 32 |
| 　10.3. 厂商/产品差异 | 33 |
| 11. 面向客户的缓解建议 | 34 |
| 　11.1. 加密 | 34 |
| 　11.2. 容器与虚拟化 | 34 |
| 　11.3. Kubernetes | 34 |
| 　11.4. 云 | 34 |
| 　11.5. 路由器与防火墙 | 35 |
| 　11.6. 监控与检测 | 35 |
| 12. CVE、补丁与公告 | 35 |
| 13. 结论 | 37 |

---
## 5. 背景（Background）

### 5.1. 现代网络信任边界（Modern Network Trust Boundaries）

早期的以太网通常只包含可信任的对端设备，实际上就是用一根共享线缆在所有连接的机器之间传输报文；而现代网络已经演进为普遍将连接的对端视为**敌对**而非协作的一方，并采用了严格的二层流量隔离策略，甚至细化到容器或虚拟机级别（图 1）。这些策略通常包括：

- 在路由器层面通过 VLAN 与 VRF 实现的广播域隔离（broadcast domain isolation）
- 通过交换机端口隔离实现的主机隔离（host isolation）
- 通过虚拟交换机（vSwitch）隔离实现的租户/工作负载隔离（tenant/workload isolation）

![图 1：从广播域层级到共享宿主机上单个虚拟机的现代网络二层流量隔离](images/fig01.png)

*图 1（Figure 1）：Modern network layer 2 traffic isolation from the broadcast domain level to individual virtual machines on a shared host —— 从广播域层级到共享宿主机上单个虚拟机的现代网络二层流量隔离。图中自上而下依次为：路由器隔离（VLAN + VRF，广播域隔离）、交换机端口隔离（主机隔离）、vSwitch 隔离（租户/工作负载隔离），最底层为虚拟机/容器。*

#### 5.1.1. ARP 欺骗缓解措施（ARP Spoofing Mitigations）

地址解析协议（ARP, Address Resolution Protocol）欺骗是一种早期攻击：当一台不可信的、受攻击者控制的设备与受害者设备被放在同一个本地网络中时，攻击便成为可能。攻击者可以向受害者发送伪造的 ARP 报文，声称自己是路由器；同时向路由器发送伪造报文，声称自己是受害者。结果是路由器与受害者之间的所有流量都会流经攻击者，使攻击者得以充当中间人，观察并操纵流量（图 2）。

尽管这种攻击要求攻击者与受害者处于同一广播域才能成功，现代网络仍然高度重视 ARP 欺骗攻击的威胁，并采用了多种缓解技术，包括：

- 交换机端口隔离（switch port isolation）
- 动态 ARP 检测（DAI, Dynamic ARP Inspection）
- DHCP 侦听（DHCP snooping）
- ARP 访问控制列表（ARP ACLs, Access Control Lists）
- 限制每端口的 MAC 地址数量（limiting MAC addresses per port）

这些缓解技术能有效阻止大多数常见的二层攻击。

![图 2：ARP 欺骗攻击的攻击配置](images/fig02.png)

*图 2（Figure 2）：Attack setup for an ARP spoofing attack —— ARP 欺骗攻击的攻击配置。攻击者对受害者宣称"我是路由器（I am router）"，对路由器宣称"我是受害者（I am victim）"。*

#### 5.1.2. IP 地址耗尽（IP Address Exhaustion）

TCP/IP 由 Vint Cerf 与 Bob Kahn 于 1974 年作为一个实验性协议开发，采用 32 位（43 亿个）IP 地址空间、65536 个源/目的端口，以及 32 位序列号，用以提供可靠的数据排序，同时防止盲注数据攻击（blind data injection）。从 1990 年代开始，IP 地址耗尽问题逐渐显现，全球 IP 地址池约在 2011 年前后宣告耗尽。

解决 IP 地址耗尽的根本方案是用 IPv6 增加更多地址。遗憾的是，新标准的推进十分缓慢，于是网络地址转换（NAT）被提出作为一种"临时"方案，使内部网络可以共享一个外部 IP。支持 NAT 的路由器在 1990 年代末到 2000 年代初被广泛部署；自那以后，NAT 的普及早已超出路由器与内部可信网络的范畴。如今，在企业网络、云基础设施、虚拟机与容器平台中，把各不相同的工作负载和租户放在同一个 NAT 设备之后，已经十分常见。

#### 5.1.3. NAT 安全边界（NAT Security Boundary）

尽管 NAT 最初并非被设计为一种安全边界，但今天它提供了一个三层/四层共享基础设施层，在本地网络中强有力的二层流量隔离与来自共享 IP 地址的合并互联网流量之间架起了桥梁（图 3）。如今有一个隐含假设：NAT 在其路由决策中会尊重网络隔离边界。然而不幸的是，NAT 在设计层面的假设很大程度上仍基于本地网络的传统信任边界，而这些网络隔离边界是相当容易被打破的。

![图 3：NAT 安全边界，显示共享的三层/四层基础设施与二层流量隔离之间的关系](images/fig03.png)

*图 3（Figure 3）：NAT security boundary showing the relation between shared layer 3/4 infrastructure and layer 2 traffic isolation —— 上方为合并流量（Merged traffic）与共享的三层/四层 NAT 基础设施（Layer 3/4 shared NAT infrastructure），下方为二层隔离流量（Layer 2 isolated traffic）。*

### 5.2. 网络地址转换（Network Address Translation）

为了在内部网络中的本地计算机与远端服务器之间路由数据，路由器通常会对两台机器之间发送的流量执行网络地址转换（NAT）³。每当内部网络某台计算机发出的出站 TCP 或 UDP 报文穿越路由器时，路由器会把该报文的本地 IP 与端口转换为路由器的外部 IP，并为该连接分配一个未使用的外部端口（图 4）。

当来自远端服务器的入站报文到达路由器时，路由器会执行必要的报文校验，然后把报文转发回内部网络上发起该连接的计算机。为了维持这种转发，路由器必须保存一张活动连接列表，即 **NAT 表**。连接事件会被监控，并配合相应的超时机制，以便在条目不再使用时将其从 NAT 表中清除。

如果没有 NAT 带来的这些好处，约 43 亿个 IP 的有限 IPv4 地址空间将很快被耗尽。NAT 设备还可以通过有效充当防火墙、过滤不属于已知连接的报文，从而增加一层额外的安全防护。

![图 4：访问网站时的一次 NAT 转换示例](images/fig04.png)

*图 4（Figure 4）：An example NAT translation when retrieving a website —— 访问网站时的一次 NAT 转换示例。*

> **脚注 3**：https://datatracker.ietf.org/doc/html/rfc2663#section-3
> **脚注 4**：图片来自 Yangliy at English Wikibooks，公有领域（Public domain），via Wikimedia Commons

### 5.3. Linux 内核 Netfilter（Linux Kernel Netfilter）

引用 Netfilter 源码中的一句话：**"We are the man in the middle. All the packets go through us."（我们就是中间人，所有报文都从我们这里经过。）**

Netfilter 是 Linux 内核内置的、能够执行 NAT 的模块。它使用一个名为 **Conntrack** 的连接监视器来监控所有 TCP、UDP 及其他连接/流，并在需要时在 NAT 表中添加和移除这些连接。市面上许多商用路由器都基于 Linux，并使用 Netfilter 执行 NAT。

#### 5.3.1. NAT 表大小（NAT Table Size）

Netfilter 的 NAT 表默认根据可用系统内存（RAM）分配。如果系统至少有 4 GB 内存，将分配 262144 个条目的 NAT 表；如果系统有 1 GB 内存，NAT 表将包含 65536 个条目；如果只有 32 MB 内存，则仅有 4096 个条目。

#### 5.3.2. 端口分配行为（Port Assignment Behavior）

Netfilter 的外部端口分配行为通常是使用**端口保持**（port preservation，见表 1）。也就是说，本地计算机用于发起连接的端口，只要可能，也会被 NAT 选作外部端口。如果该端口不可用，NAT 会任意选择另一个可用端口。

**表 1：展示端口保持的 NAT 表示例（Table 1: NAT table example showing port preservation）**

| Internal IP:Port（内部 IP:端口） | External IP:Port（外部 IP:端口） | Destination IP:Port（目的 IP:端口） |
|---|---|---|
| 10.0.0.2:12345 | 1.2.3.4:12345 | Server 1（5.6.7.8:80） |

Netfilter 还使用了**端点无关映射**（endpoint-independent mapping）行为（见表 2）：一旦建立了内部到外部的端口映射，从该内部端点向任何目的端点发送报文时都会使用同一个端口映射。这种行为在无法进行端口保持的情况下可以被观察到。在本例中，由于端口冲突，端口 22334 被分配给与服务器 1 的通信，随后在与服务器 2 通信时也使用了同一个端口。

**表 2：展示端点无关映射的 NAT 表示例（Table 2: NAT table example showing endpoint-independent mapping）**

| Internal IP:Port（内部 IP:端口） | External IP:Port（外部 IP:端口） | Destination IP:Port（目的 IP:端口） |
|---|---|---|
| 10.0.0.3:12345 | 1.2.3.4:22334 | Server 1（5.6.7.8:80） |
| 10.0.0.3:12345 | 1.2.3.4:22334 | Server 2（8.7.6.5:8080） |

#### 5.3.3. 表满行为（Full Table Behavior）

当 NAT 表变满时，Netfilter 会尝试随机驱逐（evict）条目。但是，它不会驱逐任何对应于已建立连接（established connection）的条目。对于无连接的 UDP，Conntrack 会检查在一段 2 秒的时间内是否在两个方向上都收到过报文。在这种情况下，超时会被延长，该条目也不会被从 NAT 表中驱逐。处于这种状态的条目被称为**"已确认"（assured）**条目；与之相对的是**"未确认"（unassured）**条目，即只观察到出站报文的条目。

对于 TCP，完成了 SYN、SYN+ACK、ACK 三次握手（见下文）的连接会被标记为"已确认"，在 Conntrack 检测到它被关闭之前不会被驱逐。Netfilter 会进行 `NF_CT_EVICTION_RANGE`（定义为 8）次尝试，以找到一个可驱逐的条目来为新条目腾出空间，之后才放弃。如果无法通过驱逐腾出空间来容纳新条目，那么与该新条目对应的所有报文都将被丢弃。

### 5.4. TCP 连接处理（TCP Connection Handling）

传输控制协议（TCP, Transmission Control Protocol）允许在两个端点之间建立可靠连接。连接通过三次握手建立：一端发送 SYN（synchronization，同步）报文，第二端回复 SYN+ACK 报文，第一端再回应 ACK（acknowledge，确认）报文（图 5）。TCP 报文包含一个 32 位序列号（SEQ, sequence number）和一个 32 位确认号（ACK, acknowledge number），二者在三次握手期间被设定，之后随着流量发送而递增。一个报文要被端点成功接收，其 SEQ 与 ACK 都必须被设置为能指示该报文在数据流中位置的有效数值，否则该报文将被丢弃。这一机制有助于防止错误或恶意的数据被注入 TCP 连接。

![图 5：TCP 三次握手](images/fig05.png)

*图 5（Figure 5）：TCP 3-way handshake —— TCP 三次握手。*

> **脚注 5**：图片来自意大利语维基百科，CC BY-SA 3.0，via Wikimedia Commons

#### 5.4.1. 报文过滤（Packet Filtering）

除了维护 SEQ 与 ACK 值之外，每条 TCP 连接还维护一个用于流量控制的**窗口**（window）。窗口大小定义了在收到确认之前可以发送多少数据。通过窗口缩放（window scaling），可以定义最大 2³⁰（即 1 GiB）的窗口大小。

Conntrack 会跟踪每条连接所观察到的最大窗口大小，Netfilter 则使用该窗口来判断一个 TCP 报文的序列号是否有效。Netfilter 对可接受报文的过滤与 TCP 连接自身的过滤类似，但更加宽松，以确保不会阻塞任何有效报文。如果收到的报文其 SEQ 或 ACK 落在窗口之外，该报文将被 Netfilter 丢弃，而不是转发给目的地。

#### 5.4.2. TCP 状态机（TCP State Machine）

Conntrack 为每条连接维护一个状态机，每个 TCP 连接状态都有默认超时时间，超时后该连接将被从 NAT 表中移除，如表 3 所示。

**表 3：Conntrack 默认 TCP 状态超时（Table 3: Conntrack default TCP state timeouts）**

| TCP State（TCP 状态） | Timeout（超时时间） |
|---|---|
| SYN_SENT（SS） | 2 minutes（2 分钟） |
| SYN_RECV（SR） | 60 seconds（60 秒） |
| ESTABLISHED（ES） | 5 days（5 天） |
| FIN_WAIT（FW） | 2 minutes（2 分钟） |
| CLOSE_WAIT（CW） | 60 seconds（60 秒） |
| LAST_ACK（LA） | 30 seconds（30 秒） |
| TIME_WAIT（TW） | 2 minutes（2 分钟） |
| CLOSE（CL） | 10 seconds（10 秒） |
| SYN_SENT2（S2） | 2 minutes（2 分钟） |

Conntrack 另外定义了两个状态，用于 IGNORED（IG，被忽略）与 INVALID（IV，无效）报文：前者被接受但不产生任何效果，后者不被接受。对于不存在的连接，则使用无状态（NO）。Conntrack 按照表 4 所示的状态机处理出站报文，按照表 5 所示的状态机处理入站报文。

**表 4：Conntrack 出站报文状态机，显示在每种状态下收到报文后迁移到的新状态（Table 4: Conntrack's outgoing packet state machine）**

| Packet \ State（报文 \ 状态） | NO | SS | SR | ES | FW | CW | LA | TW | CL | S2 |
|---|---|---|---|---|---|---|---|---|---|---|
| **SYN** | SS | IG | IG | IG | IG | IG | IG | SS | SS | S2 |
| **SYN+ACK** | IV | IV | SR | IV | IV | IV | IV | IV | IV | SR |
| **FIN** | IV | IV | FW | FW | LA | LA | LA | TW | CL | IV |
| **ACK** | ES | IV | ES | ES | CW | CW | TW | TW | CL | IV |
| **RST** | IV | CL | CL | CL | CL | CL | CL | CL | CL | CL |

**表 5：Conntrack 入站报文状态机，显示在每种状态下收到报文后迁移到的新状态（Table 5: Conntrack's incoming packet state machine）**

| Packet \ State（报文 \ 状态） | NO | SS | SR | ES | FW | CW | LA | TW | CL | S2 |
|---|---|---|---|---|---|---|---|---|---|---|
| **SYN** | IV | S2 | IV | IV | IV | IV | IV | SS | IV | S2 |
| **SYN+ACK** | IV | SR | IG | IG | IG | IG | IG | IG | IG | SR |
| **FIN** | IV | IV | FW | FW | LA | LA | LA | TW | CL | IV |
| **ACK** | IV | IG | SR | ES | CW | CW | TW | TW | CL | IG |
| **RST** | IV | CL | CL | CL | CL | CL | CL | CL | CL | CL |

#### 5.4.3. 连接创建（Connection Creation）

通常，Conntrack 会在发送出站 SYN 时开始监控一条新的 TCP 连接。如表 4 所示，这将使其进入 SYN_SENT（SS）状态。如果收到 SYN+ACK 报文作为回复，连接将如表 5 所示进入 SYN_RECV（SR）状态。最后，当发送出站 ACK 作为回应时，连接将进入 ESTABLISHED（ES）状态。这三个报文正是 TCP 三次握手（SYN / SYN+ACK / ACK）的一部分。

仔细观察表 4 可以发现，还有另一种方式可以让连接在未被观察到三次握手的情况下进入 Conntrack 的 ESTABLISHED（ES）状态：在一条 **未被跟踪（untracked）** ⁶ 的连接上发送出站 ACK。这属于 Conntrack 的"宽松（loose）"TCP 连接处理行为，且默认启用。这种行为的一个合理性依据是：在 NAT 表构建之前可能已经存在一条有效的 TCP 连接，例如路由器重启或网络路径发生变化的情况。回应这个 ACK 的入站报文不会被 Netfilter 过滤，因为此时用于过滤的窗口尚未建立。

#### 5.4.4. 连接终止（Connection Termination）

如表 4 和表 5 所示，只要报文通过了基于被跟踪 TCP 连接窗口的所有过滤检查，那么在任何状态下收到任何入站或出站的 RST⁷ 报文，Conntrack 都会将 TCP 连接迁移到 CLOSE（CL）状态。进入 CLOSE 状态后，该连接默认会在 NAT 表中再保留 10 秒，然后被移除。

任何不包含 ACK 标志的 TCP 报文，只要其 SEQ 落在被跟踪的窗口之内，都会被视为有效，无论其 ACK 号是否有效、甚至是否被设置：

```c
if (!(tcph->ack)) {

    /*
     * If there is no ACK, just pretend it was set and OK.
     */

    ack = sack = receiver->td_end;
```

因此，任何入站或出站的 RST 报文都会被 Netfilter 接受，使连接进入 CLOSE 状态，并在 10 秒内被从 NAT 表中移除——只要该报文的 SEQ 落在被跟踪窗口之内的某个位置。

> **脚注 6**：未被跟踪的连接（untracked connection）指观察到的、不属于 Conntrack 当前正在跟踪的任何 TCP 连接的 TCP 报文，且可能不对应任何既有的 NAT 表条目。
> **脚注 7**：TCP RST（reset，重置）报文通常在发生意外错误、连接的一方请求强制关闭时发送。这与在正常协议状态下优雅关闭时发送的 FIN（finish，结束）报文不同。

#### 5.4.5. RFC 793 半开连接（RFC 793 Half-Open Connections）

对于出站报文（源自 NAT 下游），可以利用 Conntrack 的一个行为，使一个 RST 报文即使其 SEQ 不在被跟踪窗口之内、也能被 Netfilter 处理：

```c
if (((test_bit(IPS_SEEN_REPLY_BIT, &ct->status)
      && ct->proto.tcp.last_index == TCP_SYN_SET)
     || (!test_bit(IPS_ASSURED_BIT, &ct->status)
         && ct->proto.tcp.last_index == TCP_ACK_SET))
    && ntohl(th->ack_seq) == ct->proto.tcp.last_end) {

    /* RST sent to invalid SYN or ACK we had let through
     * at a) and c) above:
     *
     * a) SYN was in window then
     * c) we hold a half-open connection.
     *
     * Delete our connection entry.
     * We skip window checking, because packet might ACK
     * segments we ignored. */

    goto in_window;
}
```

正如上面代码注释所述，加入这一分支是为了正确处理 RFC 793 中描述的**"半开"（half-open）**连接，即端点之间已经失去同步，或某一端在另一端不知情的情况下关闭了连接的情形。该判断语句会检查：在一条已建立连接（`IPS_SEEN_REPLY_BIT`）中，最后处理的报文（`ct->proto.tcp.last_index`）是否为 SYN 报文；然后检查 RST 报文的 ACK 号（`th->ack_seq`）是否匹配前一个 SYN 报文的 SEQ（`ct->proto.tcp.last_end`）。

尽管这一分支的设计意图很可能是用于处理"作为出站 SYN 报文之回应"的入站 RST 报文，但当 SYN 与 RST 报文在同一方向上连续发送时，同样会命中这一分支。

在 Netfilter 的 IGNORE 状态下，`tcp.last_index` 与 `tcp.last_end` 的值可以被设置如下：

```c
case TCP_CONNTRACK_IGNORE:

    /* Ignored packets:
     *
     * Our connection entry may be out of sync, so ignore
     * packets which may signal the real connection between
     * the client and the server.
     *
     * a) SYN in ORIGINAL
     * b) SYN/ACK in REPLY
     * c) ACK in reply direction after initial SYN in original.
     *
     * If the ignored packet is invalid, the receiver will send
     * a RST we'll catch below.
     */

    ...

    ct->proto.tcp.last_index = index;

    ct->proto.tcp.last_dir = dir;
    ct->proto.tcp.last_seq = ntohl(th->seq);

    ct->proto.tcp.last_end =
        segment_seq_plus_len(ntohl(th->seq), skb->len, dataoff, th);

    ct->proto.tcp.last_win = ntohs(th->window);
```

综上，通过在 TCP 连接处于 ESTABLISHED 状态时执行以下步骤，可以绕过出站 RST 报文的 SEQ 过滤：

- 从下游端点发送一个 SEQ=x 的出站 SYN 报文。该报文将由 IGNORE 状态处理，并导致 `tcp.last_index` 与 `tcp.last_end` 的值被更新。
- 从下游端点发送一个 ACK=x+1 的出站 RST 报文。该报文将由 CLOSE 状态处理，并绕过窗口校验检查。

连续发送这两个报文，将使 TCP 连接立即进入 CLOSE 状态，无论 SEQ=x 是否真的落在被跟踪窗口之内。经过 10 秒超时后，该条目被移除。

**注意**：2026 年 6 月已通过 CVE-2026-63913 应用补丁，但复杂度更高的攻击仍然可行。

#### 5.4.6. RFC 1337 TIME-WAIT 暗杀（RFC 1337 TIME-WAIT Assassination）

RFC 1337 描述了一种不良的 TCP 行为，称为 TIME-WAIT 暗杀（TWA, TIME-WAIT Assassination）：一系列报文可以导致某条 TCP 连接的 TIME-WAIT 状态被"暗杀"，即在 TIME-WAIT 超时（对 Netfilter 而言是 2 分钟）到期之前就被提前移出 TIME-WAIT 状态。如果发生这种情况，就可能在旧连接的重传报文仍然存在时创建一条新的替代连接，从而可能导致端点接受无效数据，或彼此失去同步。

实际上，Netfilter 中也有一个类似行为可被利用，用来在不等待 10 秒超时的情况下，有意地把一条 TCP 连接从 CLOSE 状态中移除。在 Netfilter 中发现了如下一个简单的 TWA 原语（primitive）：

```c
case TCP_CONNTRACK_SYN_SENT:

    ...

    if (((ct->proto.tcp.seen[dir].flags
          | ct->proto.tcp.seen[!dir].flags)
         & IP_CT_TCP_FLAG_CLOSE_INIT)
        || (ct->proto.tcp.last_dir == dir
            && ct->proto.tcp.last_index == TCP_RST_SET)) {

        /* Attempt to reopen a closed/aborted connection.
         * Delete this connection and look up again. */

        spin_unlock_bh(&ct->lock);

        /* Only repeat if we can actually remove the timer.
         * Destruction may already be in progress in process
         * context and we must give it a chance to terminate.
         */

        if (nf_ct_kill(ct))
            return -NF_REPEAT;

        return NF_DROP;
    }
```

利用这一原语行为，可以非常容易地实施 TWA：

- 从下游端点发送一个 RST 报文，使连接进入 CLOSE 状态。
- 从下游端点发送一个 SYN 报文，由 SYN-SENT 状态处理。

当这两个报文被连续发送时，既有连接会通过 `nf_ct_kill` 函数被立即从 Conntrack 的连接跟踪中移除，从而可以立即被一条新连接无延迟地替换。不过，这一行为只能从 NAT 的下游一侧加以利用。

### 5.5. 域名系统 DNS（Domain Name System）

计算机通常通过域名系统（DNS, Domain Name System）在 URL 与 IP 地址之间进行转换。客户端机器可以向 DNS 服务器的 53 端口发送一个 UDP 报文，发起一次 DNS 请求。请求报文中指定了要查询的 URL、一个唯一标识符，以及所请求的信息（例如用于 IPv4 或 IPv6 查询的 A 记录或 AAAA 记录）。

DNS 服务器会用另一个 UDP 报文回复每一个请求，发回原始端口，其中包含该唯一标识符以及所请求的响应数据（例如检索到的 IP 地址）。Linux 会校验 DNS 响应，以验证它既来自正确的 DNS 服务器端点，又包含正确的唯一标识符。

当发送一个出站 UDP 报文时，Netfilter 会在其 NAT 表中添加一个"未确认"条目，以便 UDP 响应被转发回正确的客户端机器。该未确认的 UDP 条目默认会在 NAT 表中保留 30 秒，但如果 NAT 表变满，它可能被提前驱逐。

### 5.6. 术语（Terminology）

在描述本攻击方法的各个组成部分时，本文通篇使用以下术语：

- **Target NAT（目标 NAT）**：被攻击的、执行 NAT 的路由器或物理/虚拟设备。
- **Downstream（下游）**：位于目标 NAT 面向 LAN 的一侧，使用 RFC 1918 私有地址段。
- **Upstream（上游）**：位于目标 NAT 面向 WAN 或互联网的一侧。
- **Target connection/stream（目标连接/流）**：被攻击的 TCP 连接或 UDP 请求/响应流。
- **Attack client（攻击客户端）**：由攻击者控制的、位于下游的物理或虚拟机。
- **Victim client（受害者客户端）**：发起目标连接/流的、位于下游的物理或虚拟机。
- **Attack server（攻击服务器）**：由攻击者控制的、位于上游的物理或虚拟机。
- **Target server（目标服务器）**：服务于目标连接/流的、位于上游的物理或虚拟机。
- **Port preservation（端口保持）**：NAT 把一个内部端口映射到相同的外部端口。
- **Endpoint-independent mapping（端点无关映射）**：一旦建立了内部到外部的端口映射，从该内部端点向任何目的地发送报文时都会使用同一个端口映射。
- **Assured entry（已确认条目）**：一条不会被从 NAT 表中驱逐的已建立连接或流。
- **Unassured entry（未确认条目）**：一条未建立的连接或流，当 NAT 表变满时可以被驱逐。
- **Ephemeral port（临时端口）**：分配给客户端应用程序用于网络通信的临时端口，通常随机分配。

### 5.7. 相关研究（Related Research）

尽管本攻击类是独立研究发展出来的，我仍要感谢 Yang 等人此前在 NAT 表操纵攻击方面的贡献。他们的小组专注于涉及支持 WiFi 的路由器的攻击场景，发现许多路由器启用了非默认的不安全选项，从而允许 TCP 连接劫持。该研究为多款路由器带来了 CVE-2023-30305 至 CVE-2023-30314。NatJack 研究则主要聚焦于其他攻击场景，以及在**默认配置**下可能被利用的内容。

---
## 6. 漏洞 1：拒绝服务（Vulnerability 1: Denial of Service）

位于下游的攻击者可以利用该漏洞发起一次极其简单的拒绝服务（DoS, denial-of-service）攻击，阻止来自其他下游机器的任何新流量穿越目标 NAT 到达上游网络。这一攻击之所以可行，是因为 NAT 表的大小是有限的，而当 NAT 表变满时，已确认条目无法被驱逐。

通过在攻击客户端与攻击服务器之间、跨越大量源端口与目的端口往返发送伪造的 TCP 三次握手报文，攻击者可以创建数量惊人的 NAT 表条目；而从 Conntrack 的视角看，这些条目都是有效的、并且处于 ESTABLISHED 状态的已确认条目。

如果 NAT 表被已确认条目完全填满，就不会再有任何新条目被加入 NAT 表，与这些新条目对应的所有出站报文都将被丢弃（见第 5.3.3 节）。这实际上对所有下游机器造成了完全的拒绝服务：它们无法创建任何新的 TCP 连接，也无法发送穿越 NAT 的 UDP 报文。默认情况下，ESTABLISHED TCP 连接的超时被定义为 5 天。该 NAT 设备可能长达 5 天无法使用，或者直到重启才恢复。

### 6.1. 攻击配置（Attack Setup）

该攻击的网络配置如图 6 所示。

![图 6：拒绝服务攻击的网络配置](images/fig06.png)

*图 6（Figure 6）：Network setup for the Denial-of-Service attack —— 拒绝服务攻击的网络配置。图中上方为目标服务器（Target Server(s)）与攻击服务器（Attack Server），中间为目标 NAT（Target NAT）与潜在连接（Potential Connections），下方为受害者客户端（Victim Client(s)）与攻击客户端（Attack Client），分处两个子网（Subnet）。*

### 6.2. 厂商/产品差异（Vendor/Product Variations）

部分受测产品表现出以下差异：

- **未确认连接（Unassured connections）**：某些产品的 NAT 表可以被 UDP 流或 SYN 泛洪（SYN floods）填满，而不只是被已建立的 TCP 连接填满，同样会导致拒绝服务（DoS）。
- **每客户端最大条目数（Maximum entries per client）**：某些产品启用了每个客户端的最大条目数限制。在其中部分产品上，仍然可以针对攻击者指定的目标服务器发起端口耗尽型 DoS。

---

## 7. 漏洞 2：受害者 IP 与端口信息泄露（Vulnerability 2: Victim IP and Port Information Disclosure）

位于下游的攻击者可以利用该漏洞，检测是否存在从任意下游客户端机器发起、穿越 NAT、通往某个已知目标服务器的连接。举例来说，该目标服务器可能是一个在 80 端口上提供 TCP 服务的特定 Web 服务器。通常情况下，攻击者并不知道受害者客户端用于与该服务器建立连接的临时端口。

临时端口的取值范围可能相当大。在一台 Linux 机器上，该范围通常定义为端口 32768–60999；而在 Windows 机器上则是端口 49152–65535（定义于 RFC 6335）。

由于 Netfilter 端口分配算法中存在一处弱点，攻击者可以自动检测出受害者客户端建立连接时使用的是哪个临时端口，并把该端口泄露给攻击服务器。确定临时端口之后，攻击者可以再次利用同一行为，扫描整个子网，以确定发起该连接的受害者客户端的 IP 地址。

获知该端口可以让包括漏洞 5（TCP/IP 劫持—上游欺骗，第 10 节）在内的其他攻击更快、更有效地实施。

### 7.1. 攻击配置（Attack Setup）

#### 7.1.1. 端口泄露（Port Disclosure）

端口泄露攻击的网络配置如图 7 所示。

![图 7：端口泄露攻击的网络配置](images/fig07.png)

*图 7（Figure 7）：Network setup for the port disclosure attack —— 端口泄露攻击的网络配置。图中目标服务器（Target Server，IP:port 已知）与攻击服务器（Attack Server）位于上游，受害者客户端（Victim Client）与攻击客户端（Attack Client）位于下游两个子网中，二者之间为"目标连接（Target Connections）"。*

#### 7.1.2. IP 与端口泄露（IP and Port Disclosure）

受害者客户端 IP 泄露攻击有一个额外要求：攻击客户端必须能够伪造自己的 IP 以匹配受害者客户端，如图 8 所示。为使攻击生效，在大多数情况下，攻击客户端与受害者客户端机器需要位于同一个内部子网⁸。

![图 8：IP 与端口泄露攻击的网络配置](images/fig08.png)

*图 8（Figure 8）：Network setup for the IP and port disclosure attack —— IP 与端口泄露攻击的网络配置。受害者客户端（子网已知）与攻击客户端（支持 IP 伪造）位于同一内部子网，目标服务器（IP:port 已知）与攻击服务器位于上游。*

### 7.2. 漏洞细节（Vulnerability Details）

#### 7.2.1. Netfilter 端口分配算法（Netfilter Port Assignment Algorithm）

Netfilter 使用下述算法把内部端口映射到外部端口，同时避免端口冲突。如果所选的外部端口已被另一台机器映射到同一个远端端点，就会发生冲突。

- **情形 1（Case 1）**：内部 IP/内部端口的组合是否已经存在于 NAT 表中？如果存在，则尝试使用相同的外部端口，除非它会造成冲突。这就是"端点无关映射"（endpoint-independent mapping）行为。
- **情形 2（Case 2）**：否则，尝试使用"外部端口 = 内部端口"，除非它会造成冲突。这就是"端口保持"（port preservation）行为。
- **情形 3（Case 3）**：如果以上都不行，则任意分配一个未使用的外部端口。

#### 7.2.2. 端口冲突检测（Port Conflict Detection）

该算法之所以会泄露信息，是因为攻击者可以利用端口保持行为，对目标服务器进行扫描，直到发现一次端口冲突——这表明该内部端口已经被某个受害者客户端占用。随后，端点无关映射行为可被用来把这些扫描结果泄露给攻击者，使攻击者得以获知该端口的身份。

攻击者可以通过枚举从 0 到 65535 的全部端口来执行这一扫描，即使用攻击客户端从每一个端口向目标服务器发送一个报文。这可以是一个 TCP SYN 报文（用于泄露既有 TCP 连接的信息），也可以是一个 UDP 报文（用于泄露 UDP 流的信息）。

如果 NAT 并未将该端口用于某个既有连接，Netfilter 会使用默认的端口保持行为（情形 2）选择端口，即报文发出时其外部源端口被设为与攻击者所选的内部端口相同的端口。然而，如果 NAT 已经将该端口用于某个既有连接，端口保持行为将导致冲突，于是 Netfilter 会为这条连接选择另一个任意的外部端口（情形 3）。

攻击者随后可以利用 Netfilter 的"端点无关映射"端口分配行为，检测出究竟分配了哪个外部端口。如果一个下游端点先与某个上游服务器建立连接，然后用相同的内部端口与另一个上游服务器建立连接，Netfilter 总是会尝试为两条连接使用相同的外部端口（情形 1）。

通过用相同的内部端口从攻击客户端向上游的攻击服务器发送一个报文，上游攻击服务器就能检测出 Netfilter 此前是否检测到了端口冲突。如果检测到冲突，攻击者实际上就得知了该内部端口已被一条从受害者客户端到目标服务器的连接所占用，如表 6 所示。

**表 6：展示受害者客户端内部端口泄露给攻击服务器的 NAT 表示例（Table 6: NAT table example showing the leak of the victim client's internal port to the attack server）**

| Internal IP:Port | External IP:Port | Destination IP:Port | Port Assignment Behavior（端口分配行为） |
|---|---|---|---|
| victim-client:12345 | external-ip:12345 | target-server:80 | Case 2: Port preservation (default)（情形 2：端口保持，默认） |
| attack-client:12345 | external-ip:22334 | target-server:80 | Case 3: Conflict (arbitrary port)（情形 3：冲突，任意端口） |
| attack-client:12345 | external-ip:22334 | attack-server:80 | Case 1: Endpoint-independent mapping（情形 1：端点无关映射） |

#### 7.2.3. 搜索受害者客户端 IP（Searching for the Victim Client IP）

一旦确定了该内部端口，攻击者就可以更进一步，扫描整个子网以确定哪个子网 IP 属于受害者客户端。攻击客户端需要把自身的源 IP 伪造成子网中的每一个 IP。然后，可以从被伪造的 IP 与先前确定的内部端口向目标服务器发送一个报文，随后向攻击服务器发送一个相同的报文。如果攻击服务器没有检测到冲突（即内部端口与外部端口一致），那么攻击者就成功确定了受害者客户端的 IP，因为这是唯一一个在向目标端点发送报文时不会引起端口冲突的下游 IP。

### 7.3. 厂商/产品差异（Vendor/Product Variations）

部分受测产品表现出以下差异：

- **有端点无关映射但无端口保持**：攻击通常会耗时显著变长，但仍常常可以通过枚举攻击者可用于连接目标服务器的所有端口来完成。任何缺失的端口很可能正被某个受害者使用。子网 IP 搜索仍然可以完成。
- **有端口保持但无端点无关映射**：攻击通常仍然可行，方法是让攻击服务器向攻击客户端发回伪造报文以检测端口冲突。但在这种情况下，受害者 IP 无法被探测到。
- **既无端口保持也无端点无关映射**：攻击通常会耗时显著变长，但仍常常可以通过攻击服务器向攻击客户端发回伪造报文、枚举攻击者可用于连接目标服务器的端口来完成。任何缺失的端口很可能正被某个受害者使用。在这种情况下，受害者 IP 无法被探测到。

> **脚注 8**：通常情况下，当 uRPF（单播反向路径转发）被正确配置时，路由器会丢弃并忽略任何源自其他子网的伪造报文。

---

## 8. 漏洞 3：UDP DNS 响应劫持（Vulnerability 3: UDP DNS Response Hijacking）

位于下游的攻击者可以利用该漏洞打破原本设定的信任边界，截获本应发往另一台下游客户端机器的 UDP DNS 响应，然后自行构造一个响应作为替代。

当一台下游客户端机器发送一个穿越 NAT 的 UDP 报文到上游 DNS 服务器时，NAT 表中会被添加一个新的"未确认"条目。当响应从 DNS 服务器返回 NAT 时，该条目将被检查，用以把响应导向正确的下游客户端机器。

攻击者有可能以一定概率移除并替换这个条目，换成一个把响应导向攻击客户端的条目。攻击者随后即可取得该 DNS 响应，并用它为受害者客户端构造恶意响应。

### 8.1. 攻击配置（Attack Setup）

#### 8.1.1. 下游欺骗（Downstream Spoofing）

如图 9 所示的"下游欺骗"（downstream spoofing）网络配置是首选方案，因为它允许攻击客户端在劫持之后立即把伪造的 DNS 响应发送给受害者客户端。攻击客户端必须能够把自己的 IP 伪造成与 DNS 服务器一致，并向受害者客户端发送流量。为使攻击生效，在大多数情况下，攻击客户端与受害者客户端机器需要共享同一个二层广播域（通常等同于三层子网）⁹。

![图 9：DNS 响应劫持攻击的网络配置（下游欺骗配置）](images/fig09.png)

*图 9（Figure 9）：Network setup for the DNS response hijacking attack (downstream spoofing configuration) —— DNS 响应劫持攻击的网络配置（下游欺骗配置）。DNS 服务器（IP 已知、端口 53 已知）位于上游，受害者客户端（IP 已知）与支持 IP 伪造的攻击客户端同处一个广播域（Broadcast Domain）。*

#### 8.1.2. 上游欺骗（Upstream Spoofing）

如图 10 所示的"上游欺骗"（upstream spoofing）攻击配置是一种可替代的网络配置，可用于从攻击服务器向受害者客户端发送伪造的 DNS 响应。该伪造响应只有在受害者客户端下一次重试、重复失败的 DNS 请求之后才会被投递。攻击服务器必须能够把自己的 IP 伪造成与 DNS 服务器一致，并把流量发回目标 NAT。为使攻击生效，上游服务器的放置通常有两种选择：

1. 攻击服务器与目标服务器共享同一个内部子网。
2. 攻击服务器与目标服务器都位于互联网上。

![图 10：DNS 响应劫持攻击的网络配置（上游欺骗配置）](images/fig10.png)

*图 10（Figure 10）：Network setup for the DNS response hijacking attack (upstream spoofing configuration) —— DNS 响应劫持攻击的网络配置（上游欺骗配置）。攻击服务器支持 IP 伪造，与目标服务器同处上游；受害者客户端与攻击客户端位于下游两个子网中。*

### 8.2. 漏洞细节（Vulnerability Details）

#### 8.2.1. 移除既有条目（Removing an Existing Entry）

Netfilter 有一个行为：当 NAT 表变满时，它会尝试从 NAT 表中随机驱逐既有的未确认条目，以便加入新条目。攻击者可以利用这一行为，通过用新条目把 NAT 表完全填满来移除既有的未确认条目（图 11）。例如，攻击客户端可以向大量上游端点发送许多 UDP 报文。这将创建大量新条目，从而导致既有的未确认条目被随机驱逐。

![图 11：受害者条目被攻击者用新条目填满 NAT 表而移除](images/fig11.png)

*图 11（Figure 11）：A victim entry is present in the NAT table from an outgoing DNS request (left). The victim's entry is removed by the attacker filling up the NAT table with new dummy entries (right). —— 左图：一次出站 DNS 请求使 NAT 表中存在一条受害者条目（ENTRY: VICTIM）；右图：攻击者用大量新的虚拟条目（ENTRY: DUMMY 1/2/3 …）填满 NAT 表，使受害者条目被移除。*

#### 8.2.2. 替换为新条目（Replacing with a New Entry）

一旦既有条目被驱逐，攻击客户端就可以创建一条新条目，它除了源自攻击客户端而非受害者客户端之外，与被移除的条目完全相同。当 DNS 响应返回 NAT 时，该报文将被送回攻击客户端，而不是受害者客户端（图 12）。这使得攻击者能够劫持本应发往受害者客户端的 DNS 响应。攻击者可以通过向 DNS 目标服务器发送 UDP 报文来创建这些替代条目，并可选择使用较小的 TTL（time-to-live，生存时间）值，使每个出站报文在到达服务器之前就被销毁。

![图 12：攻击者发送 UDP 报文创建新的 NAT 表条目，使 DNS 服务器的响应被重定向到攻击者](images/fig12.png)

*图 12（Figure 12）：The attacker sends UDP packets to create new NAT table entries (left), causing the DNS server's response to be redirected to the attacker (right). —— 左图：攻击者发送 UDP 报文创建新的 NAT 表条目（ENTRY: ATTACKER）；右图：DNS 响应（DNS Response）被重定向到攻击者。*

#### 8.2.3. 恶意篡改 DNS 响应（Maliciously Altering DNS Responses）

在取得 DNS 响应及其唯一标识符之后，攻击者不仅获知了受害者客户端所请求的 URL，还获得了为该 URL 构造自己的恶意 DNS 响应的能力。这个恶意响应可以由攻击客户端或攻击服务器把自己的 IP 伪造成 DNS 服务器的 IP，再投递给受害者客户端（图 13）。如果从攻击服务器投递，攻击者需要等待受害者的下一次 DNS 请求重试。

![图 13：伪造的替代响应从攻击者投递给受害者](images/fig13.png)

*图 13（Figure 13）：Spoofed replacement response delivered from the attacker to the victim —— 伪造的 DNS 响应（Spoofed DNS Response）由攻击者投递给受害者。*

### 8.3. 厂商/产品差异（Vendor/Product Variations）

部分受测产品表现出以下差异：

- **拒绝服务**：在几乎所有未使用 Netfilter 的受测设备中（有一两个例外），UDP DNS 劫持攻击都不可行。这些设备大多允许 UDP 条目填满 NAT 表，直到它们自然超时。虽然这成功阻止了劫持攻击，但取而代之的是拒绝服务（DoS）攻击变得可行，正如第 6 节前述。

> **脚注 9**：这使得伪造的 DNS 响应可以被直接发送给受害者，从而绕过 uRPF 与路由器过滤。

---

## 9. 漏洞 4：TCP/IP 劫持（下游欺骗）（Vulnerability 4: TCP/IP Hijacking — Downstream Spoofing）

本攻击类中最严重的攻击大概就是 TCP 劫持攻击。位于下游的攻击者可以利用该漏洞打破原本设定的信任边界，劫持一台下游受害者客户端机器上既有的、穿越 NAT 通往上游目标服务器的 TCP 连接。攻击者随后可以通过被劫持的连接与目标服务器交换数据，冒充受害者。

在劫持连接之后，攻击者还可能发起中间人（MITM）攻击，修改从目标服务器发往受害者客户端的数据。目标服务器既可以位于某公司内部网络中，也可以位于互联网上。TCP 劫持攻击有两种变体：第一种即本节所述的下游欺骗变体，由于其执行速度极快而影响最大；第二种上游欺骗变体（第 10 节）则支持跨子网劫持。

### 9.1. 攻击配置（Attack Setup）

攻击客户端与受害者客户端都位于 NAT 下游，如图 14 所示。攻击客户端必须能够把自己的源 IP 伪造成与受害者客户端一致。为使攻击生效，在大多数情况下，攻击客户端与受害者客户端机器需要共享同一个内部子网¹⁰。无需上游攻击服务器。

![图 14：TCP 劫持攻击的网络配置（下游欺骗）](images/fig14.png)

*图 14（Figure 14）：Network setup for the TCP hijacking attack (downstream spoofing) —— TCP 劫持攻击的网络配置（下游欺骗）。受害者客户端（IP 已知）与攻击客户端（支持 IP 伪造）位于同一个内部子网，目标服务器（IP:port 已知）位于上游，二者之间为目标 TCP 连接（Target TCP Connection）。*

### 9.2. 漏洞细节（Vulnerability Details）

TCP 劫持攻击的工作原理与 UDP 劫持攻击大不相同，但遵循同样的基本模式：必须先把受害者客户端的既有条目从 NAT 表中移除，然后替换成一条指向攻击客户端的新条目。

#### 9.2.1. 移除既有条目（Removing an Existing Entry）

攻击客户端把自己的源 IP 伪造成与受害者客户端一致，然后只需通过目标 NAT 发送三个报文，即可把一条既有的 TCP 连接从 NAT 表中彻底、立即地移除。利用前述的 RFC 793 半开连接行为（第 5.4.5 节），攻击客户端可以发送一个 SEQ=x 的 SYN 报文，紧接着发送一个 ACK=x+1 的 RST 报文。此时该条目将进入 CLOSE 状态，并在默认情况下于 10 秒后被从 NAT 表中移除（图 15）。

随后，可以利用 RFC 1337 TIME-WAIT 暗杀行为（第 5.4.6 节），通过让攻击客户端再发送一个 SYN 报文，把这条已关闭的连接条目从 NAT 表中立即移除。该报文将导致条目被立即从 NAT 表中移除，绕过 10 秒的延迟。

![图 15：受害者通过 TCP 连接到目标服务器并在 NAT 表中存在条目；攻击者通过发送伪造报文序列移除受害者条目](images/fig15.png)

*图 15（Figure 15）：A victim is connected over TCP to the target server with an entry in the NAT table (left). The victim's entry is removed by the attacker sending a spoofed SYN, RST (or SYN, RST, SYN) packet sequence (right). —— 左图：受害者通过 TCP 连接到目标服务器，NAT 表中存在条目（ENTRY: VICTIM）；右图：攻击者发送伪造的 SYN、RST（或 SYN、RST、SYN）报文序列，使受害者条目被移除。*

#### 9.2.2. 替换为新条目（Replacing with a New Entry）

正如"连接创建"一节（第 5.4.3 节）所述，Conntrack 有一种默认启用的"宽松（loose）"TCP 连接处理行为：可以在一条未被跟踪（untracked）¹¹ 的连接上发送出站 ACK，从而立即把该连接加入 NAT 表，绕过对有效 TCP 握手的需要。

为了利用这一行为，可以从攻击客户端向目标服务器发送一个包含任意序列号的 ACK。这将导致 NAT 表中被添加一条新条目，对应于攻击客户端与目标服务器之间的连接，从而替换掉被移除的那条连接（图 16）。

![图 16：攻击者发送 ACK 报文创建新的 NAT 表条目，劫持受害者的 TCP 连接](images/fig16.png)

*图 16（Figure 16）：The attacker sends an ACK packet to create a new NAT table entry (left), hijacking the victim's TCP connection (right). —— 左图：攻击者发送 ACK 报文创建新的 NAT 表条目（ENTRY: ATTACKER）；右图：被劫持的连接（Hijacked Connection）与伪造的响应数据（Spoofed Response Data）。*

#### 9.2.3. 确定受害者端口与序列号（Determining the Victim Port and Sequence Numbers）

一般来说，受害者客户端用于该 TCP 连接的临时端口对攻击者而言是未知的。然而，由于该攻击变体执行速度极快，只需要四个报文，因此完全可以在整个端口范围内跑一遍攻击。当命中正确的端口时，一个包含无效序列号的 ACK 报文将通过被劫持的连接被发送到目标服务器。目标服务器会回应一个挑战 ACK（challenge ACK）报文，其中包含正确的序列号（SEQ）与确认号（ACK）。收到该报文后，攻击客户端就同时得到了受害者客户端的临时端口，以及该 TCP 连接的 SEQ 与 ACK。

### 9.3. 厂商/产品差异（Vendor/Product Variations）

部分受测产品表现出以下差异：

- **TIME-WAIT 暗杀（TWA）**：只有基于 Netfilter 与 Packet Filter 的产品表现出 TWA 原语，允许条目被立即移除、无需空闲等待时间。其他产品可能也有类似原语，但本次未发现。
- **TIME-WAIT 延迟**：不同产品对"从已关闭状态移除条目"所需的空闲时间要求各异，通常在最短 10 秒到最长约 5 分钟之间。TCP 连接必须保持空闲这么久，才能被移除并遭到劫持。
- **条目移除序列**：不同产品进行条目移除所需的报文序列各不相同。在某些产品中，仅用一个任意序列号的伪造 RST 报文就能移除条目；其他产品则要求特定的报文序列，或一轮伪造 RST 报文泛洪。
- **无需伪造**：某些产品允许在无需源 IP 伪造的情况下移除条目——攻击者可以填满 NAT 表，或者在较长的空闲延迟之后自动移除，或者两者兼有。在这些产品上，攻击者与受害者可以位于不同子网。
- **端口探测步骤**：如果移除条目需要报文泛洪，较高的攻击复杂度使得"端口探测步骤"成为在可行时间内执行攻击的必要环节。
- **宽松模式（loose mode）**：某些产品禁用了"宽松模式"（即在无需有效 TCP 握手的情况下把条目加入 NAT 表）。在其中部分产品上，连接劫持仍然可行，只是改用另一种 TCP 状态，例如 SYN-SENT 或 CLOSED 状态，而非 ESTABLISHED 状态。

> **脚注 10**：通常情况下，当 uRPF 被正确配置时，路由器会丢弃并忽略任何源自其他子网的伪造报文。不过，某些产品确实允许在无需 IP 伪造的情况下实施劫持攻击。
> **脚注 11**：未被跟踪的连接（untracked connection）指观察到的、不属于 Conntrack 当前正在跟踪的任何 TCP 连接的 TCP 报文，且可能不对应任何既有的 NAT 表条目。

---
## 10. 漏洞 5：TCP/IP 劫持（上游欺骗）（Vulnerability 5: TCP/IP Hijacking — Upstream Spoofing）

TCP 劫持攻击的第二种变体适用于以下情况：攻击客户端无法把自己的 IP 伪造成与受害者客户端一致，或者受害者客户端的 IP 未知。这对应于攻击客户端与受害者客户端位于不同子网的场景。

在位于上游的攻击服务器的协助下，位于下游的攻击者可以利用该漏洞打破原本设定的信任边界，劫持一台下游受害者客户端机器上既有的、穿越 NAT 通往上游目标服务器的 TCP 连接。攻击者随后可以通过被劫持的连接与目标服务器交换数据，冒充受害者。在劫持连接之后，在某些特定情况下，攻击者还可能发起中间人（MITM）式的攻击，修改从目标服务器发往受害者客户端的数据。

### 10.1. 攻击配置（Attack Setup）

如图 17 所示，"上游欺骗"（upstream spoofing）攻击配置是一种可替代的网络配置，其中攻击客户端与受害者客户端可以被放置在目标 NAT 下游的任何位置。攻击服务器必须能够把自己的 IP 伪造成与目标服务器一致。通常，上游服务器的放置有两种选择：

1. 攻击服务器与目标服务器共享同一个内部子网。
2. 攻击服务器与目标服务器都位于互联网上。

![图 17：TCP 劫持攻击的网络配置（上游欺骗）](images/fig17.png)

*图 17（Figure 17）：Network setup for the TCP hijacking attack (upstream spoofing) —— TCP 劫持攻击的网络配置（上游欺骗）。目标 NAT 的外部 IP 已知，目标服务器（IP:port 已知）与支持 IP 伪造的攻击服务器位于上游；受害者客户端与攻击客户端可位于下游任意子网。*

### 10.2. 漏洞细节（Vulnerability Details）

#### 10.2.1. 漏洞利用链：确定受害者端口（Exploit Chain: Determining the Victim Port）

为了在合理的时间内执行该攻击，攻击者必须知道受害者客户端的临时端口。这可以做到，并且在随附的 PoC 中得到了演示：利用漏洞 2（受害者 IP 与端口信息泄露，第 7 节）。这条漏洞利用链使得外部临时端口可以被探测出来，从而使攻击能在合理时间内完成。另一种做法是遍历整个端口范围执行攻击，但这将耗费极长时间。

#### 10.2.2. 移除既有条目（Removing an Existing Entry）

位于上游的攻击者可以使用一种类似 TCP RST 泛洪攻击¹² 的方法，把一条 TCP 连接从 NAT 表中移除——RST 泛洪通常只被用于 DoS。但在本例中，攻击者可以利用 Netfilter 的窗口行为，在无需精确猜出正确序列号的情况下，强制关闭 NAT 表中的一条连接。

一个包含错误序列号的 RST 报文会被受害者客户端端点忽略，却可能被 Netfilter 视为有效——只要该 RST 报文包含的序列号落在该连接的正确窗口之内。典型的窗口大小约为 64 kB，因此攻击者通常在通过 NAT 发送数万到数十万个 RST 报文之后，就能在该窗口内找到一个有效的序列号。这个数字虽然很大，但已经小到可以在数秒内执行完毕。

RST 泛洪发生之后，受害者客户端与目标服务器两端的端点仍然认为该连接有效，而 NAT 却认为该连接已关闭，并将其迁移到 CLOSE 状态（图 18）。

条目进入 CLOSE 状态后，Netfilter 默认会在收到最后一个报文之后再将该条目保留在 NAT 表中 10 秒。经过 10 秒空闲期后，该条目将被彻底从 NAT 表中移除。

![图 18：受害者通过 TCP 连接到目标服务器并在 NAT 表中存在条目；上游攻击服务器发送伪造的 RST 泛洪并等待 10 秒](images/fig18.png)

*图 18（Figure 18）：A victim is connected over TCP to the target server with an entry in the NAT table (left). The upstream attack server sends a spoofed RST flood and waits 10 seconds for the victim's entry to be removed (right). —— 左图：受害者通过 TCP 连接到目标服务器，NAT 表中存在条目（ENTRY: VICTIM）；右图：上游攻击服务器发送伪造的 RST 泛洪（RST Flood），并等待 10 秒使受害者条目被移除。*

#### 10.2.3. 替换为新条目（Replacing with a New Entry）

在该攻击变体中，有两种方法可以用来把被移除的 NAT 表条目替换成新条目：

1. **下游方法**：漏洞 4（TCP/IP 劫持—下游欺骗，见第 9.2.2 节）中用于添加新条目的下游方法，利用了 Netfilter 的"宽松"行为，在本攻击中同样可用，因为它并不依赖下游欺骗。该方法允许攻击者立即获得序列号。
2. **上游方法**：还实现了一种添加 NAT 表条目的上游方法，它不依赖 Netfilter 的"宽松"行为。在这种替代方法中，攻击客户端与攻击服务器之间会执行一次伪造的 TCP 握手，其中攻击服务器把自己的源 IP 伪造成与目标服务器一致。一次有效的 TCP 握手完成后，就会创建一条新的 NAT 表条目，用于在攻击客户端与目标服务器之间传输流量（图 19）。

![图 19：攻击客户端与攻击服务器交换伪造的 TCP 握手以创建新的 NAT 表条目，劫持受害者的 TCP 连接](images/fig19.png)

*图 19（Figure 19）：The attack client exchanges a spoofed TCP handshake with the attack server to create a new NAT table entry (left), hijacking the victim's TCP connection (right). —— 左图：攻击客户端与攻击服务器之间交换 SYN、SYN+ACK、ACK 伪造握手；右图：被劫持的连接（Hijacked Connection）。*

#### 10.2.4. 确定序列号（Determining Sequence Numbers）

一旦用上述上游方法（第 10.2.3 节）创建了 NAT 表条目，仍然存在一个问题：该连接使用特定的序列号（SEQ）与确认号（ACK），而攻击者并不知道它们。事实上，如果目标服务器尝试通过 NAT 发送一个其 SEQ 与 ACK 不在当前 TCP 连接窗口内的报文，该报文将被 Netfilter 过滤并丢弃。

不过，攻击者可以利用非常大的窗口，快速找到该连接的有效 SEQ 与 ACK 窗口。在伪造的 TCP 握手期间，连接窗口可以被尽可能放大：攻击服务器端与客户端端点都指定 2³⁰（1 GiB）的窗口大小，更精确地说，是 65535 配合 2¹⁴ 的窗口缩放因子（即 65535 × 2¹⁴）。为了让既有连接的流量能够穿越 NAT，必须执行一次搜索以找到正确的 SEQ/ACK 窗口。可以枚举 16 个不同的窗口，其中之一将包含该连接的正确 SEQ 与 ACK。

这一搜索的执行方式是：先从攻击客户端向目标服务器发送一个 ACK 报文，随后由攻击服务器发送一个伪造的 ACK 报文——把自己的源 IP 伪造成与目标服务器一致——发给攻击客户端。在每一次报文交换过程中，SEQ 与 ACK 都会被递增，以移动到下一个窗口，如图 20 所示。

![图 20：在伪造报文交换过程中搜索正确的 SEQ/ACK 窗口](images/fig20.png)

*图 20（Figure 20）：Search for correct SEQ/ACK window during the spoofed packet exchange —— 在伪造报文交换过程中搜索正确的 SEQ/ACK 窗口。SEQ 与 ACK 各自被划分为 4 个区间：0x0–0x3fffffff、0x40000000–0x7fffffff、0x80000000–0xbfffffff、0xc0000000–0xffffffff，组合出 16 个待枚举窗口。*

当到达正确的窗口时，从攻击客户端发往目标服务器的 ACK 报文将抵达目标服务器，并使其回应一个挑战 ACK（challenge ACK）报文，其中包含该连接正确的 SEQ 与 ACK。由于这些序列号终于落在正确的窗口之内，该挑战 ACK 报文将穿越 NAT，抵达攻击客户端。此时，攻击客户端就获得了该连接正确的 SEQ 与 ACK。

### 10.3. 厂商/产品差异（Vendor/Product Variations）

部分受测产品表现出以下差异：

- **TIME-WAIT 延迟**：不同产品对"从已关闭状态移除条目"所需的空闲时间要求各异，通常在最短 10 秒到最长约 5 分钟之间。
- **条目移除序列**：不同产品进行条目移除所需的报文序列各不相同。几乎所有产品都需要一轮 RST 报文泛洪，有时还要结合其他报文序列（例如 SYN 或 ACK 报文）才能在合理时间内执行攻击。
- **探测序列号**：某些产品实现的报文过滤较为宽松，不需要执行第 10.2.4 节所示的 16 窗口搜索过程。

> **脚注 12**：https://www.akamai.com/glossary/what-is-a-tcp-reset-flood-ddos-attack

---

## 11. 面向客户的缓解建议（Recommended Mitigations for Customers）

这些攻击应当成为企业新的动力，促使其优先在所有系统（**包括内部服务器**）中使用强加密，例如传输层安全协议（TLS）。只有在强制要求 TLS 时，系统才能保证抵御任何有实际危害的劫持¹³。同时必须优先实施和使用安全 DNS，例如 DNSSEC 以及 DNS over HTTPS 或 DNS over TLS。使用强加密可以缓解劫持攻击，但无法阻止诸如端口泄露和拒绝服务（DoS）之类的其他攻击。

### 11.1. 加密（Encryption）

- 在所有地方使用 TLS（包括 HTTPS），**即使在内部系统上也是如此**。这将彻底阻止对连接数据的有效劫持。
- 使用 DNSSEC 等 DNS 安全机制，防止 DNS 响应被伪造。同时建议使用 DNS over HTTPS 或 DNS over TLS 等 DNS 加密方式，以防止劫持。

### 11.2. 容器与虚拟化（Containers and Virtualization）

- 尽可能禁用不可信容器与虚拟机的网络访问，或把它们部署在一个私有的内部网络中。
- 在各自独立的宿主机上运行不可信的容器或虚拟机。
- 避免以 root 身份运行容器。
- 运行不可信容器时，使用 `--cap-drop=NET_RAW` 丢弃默认启用的 `NET_RAW` 权限。

### 11.3. Kubernetes

- 在本地与云上部署中，都把不可信的 Kubernetes Pod 运行在与可信 Pod 不同的节点上。
- 避免以 root 身份运行 Kubernetes Pod。
- 使用 `securityContext.capabilities.drop` 丢弃默认启用的 `NET_RAW` 权限。

### 11.4. 云（Cloud）

- 避免把不可信与可信的工作负载放在同一个 NAT 网关、互联网网关或云 NAT 之后。
- 为无服务器计算（serverless computing）使用专用 IP，而非共享 IP，以便与其他租户实现更好的网络隔离。

### 11.5. 路由器与防火墙（Routers and Firewalls）

- 启用 IP 源保护（IP Source Guard 或类似机制），以防止客户端设备进行 IP 伪造。
- 确保不可信的用户与设备处于与可信用户和设备相分离的子网/VLAN 中。
- 配置三层/四层访问控制列表（ACL, Access Control List）规则，专门阻止不可信设备访问任何可信主机。
- 把每个客户端的最大 TCP/UDP 连接数限制到一个合理的数值，理想情况下在 1 万（10k）左右或更低。
- 禁用任何允许在无需有效握手的情况下把连接加入 NAT 表的 `nf_conntrack_tcp_loose` 或 `flags any` 连接模式。
- 尽可能禁用端口保持（port preservation）与端点无关映射（endpoint-independent mapping）端口分配行为。
- 在提供该选项时，启用 ISN 随机化（`modulate state` 或类似机制）。

### 11.6. 监控与检测（Monitoring and Detection）

一些常见的失陷指标（IoC, indicators of compromise）包括：

- **NAT 表已满**：NAT 表已满或接近满。
- **端口范围泛洪**：来自某个下游端点、源端口跨度极大的 TCP 或 UDP 报文泛洪。
- **IP 伪造**：在某些情况下，可以通过检测同一个 IP 地址被两个不同的物理地址使用，或同一个物理地址从多个 IP 地址发送报文，来发现下游 IP 伪造。
- **报文序列**：来自某个下游端点的特定报文序列，例如 SYN、RST 或 SYN、RST、SYN 以一致的源端口与目的端口依次发送。
- **TCP RST 泛洪**：来自上游或下游端点、序列号不断变化的 RST 报文泛洪。
- **无效序列号**：包含远远超出其当前 TCP 窗口的序列号的 TCP 报文。
- **TTL 被压低**：报文可能以被压低的 TTL（time-to-live，生存时间）发送，使其刚好能到达 NAT 设备就被销毁。攻击者可能借此阻止标准的端点响应，或试图规避检测。

> **脚注 13**：当启用 TLS 时，攻击者可能仍然能够劫持一条连接，但不会有数据泄露给攻击者，也无法注入数据。

---

## 12. CVE、补丁与公告（CVEs, Patches, and Advisories）

- **CVE-2026-56181**：Microsoft Windows NAT（在下游欺骗配置下影响 Hyper-V）。
- **CVE-2026-56179**：Microsoft Windows NAT（在上游欺骗配置下影响 Hyper-V）。请注意，该缓解措施默认禁用，必须通过注册表项启用。
- **CVE-2026-63913**：Linux 内核 Netfilter（修复了一处代码缺陷，并针对下游欺骗攻击应用了缓解措施），已在 Linux 内核 7.1 及更高版本中应用。这并不是一个完整的修复，但确实提高了攻击复杂度。
- **FreeBSD 附带补丁**（与本研究无关）源自 2025 年针对 Packet Filter 的修改，同时影响下游欺骗与上游欺骗两种配置，已在 FreeBSD 15.0.0 及更高版本中应用。该代码取自 OpenBSD，后者自 2016 年起就具备这一更安全的行为。尽管不是完整修复，它使大多数攻击变得远不具可行性。感谢 sashan（OpenBSD）指出这段代码。
- **Amazon eero**：Protecting eero customers from NatJack（保护 eero 客户免受 NatJack 影响）

### AWS 公开声明（AWS Public Statement）

AWS 已调查并部署了缓解措施，以应对所报告的、与执行端口级网络地址转换的服务（NAT 网关与网络负载均衡器 NLB, Network Load Balancer）中连接状态管理相关的行为。

本研究描述了这样一种场景：控制了某个 VPC 内一个 EC2 实例的攻击者，可以发送精心构造的 TCP 重置报文来操纵 NAT 流状态，从而潜在地实现对穿越该 NAT 的 TCP 与 UDP 连接的会话中断或拦截。所描述的场景要求攻击者已经控制了与目标连接处于同一 VPC 内的一个实例。

AWS 已在这两项服务中部署了更新，强化了连接状态校验，包括在修改流状态之前增强对 TCP 重置报文的验证。这些缓解措施在所有 AWS 区域（Region）均有效。客户应用必须遵循 TCP 与 UDP 最佳实践，确保在应用的空闲超时到期后关闭套接字。客户无需采取进一步操作即可获得该保护。连接量较大且长连接较多的客户应当监控端口使用率，并可能需要分配额外的弹性 IP 地址（NAT 网关），或扩展目标/子网容量（NLB），以适应本次加固所带来的更长的端口占用时间 [1][2]。

本研究还描述了一种信息泄露技术：攻击者可以通过观察对精心构造的 SYN 与 ACK 泛洪的响应，推断出正在使用的外部 NAT 端口。该技术既要求攻击者拥有与所探测端口处于同一 VPC 内的实例，又需要一个支持 IP 伪造的合作外部服务器。所泄露的端口信息仅限于正在使用的外部 NAT 端口号，不会暴露与之关联的客户端 IP:端口对。AWS 的缓解措施可以阻止那些本会利用该信息的会话操纵技术。

我们感谢 Malcolm Stagg（SODIUM-24, LLC）在整个过程中对协同披露的坚持与建设性的合作，并鼓励安全研究社区持续参与。

- [1] https://docs.aws.amazon.com/vpc/latest/userguide/nat-gateway-troubleshooting.html
- [2] https://docs.aws.amazon.com/elasticloadbalancing/latest/network/load-balancer-troubleshooting.html

---

## 13. 结论（Conclusion）

数量庞大的物理与虚拟网络设备都受到 NatJack 攻击类的影响。只要不可信用户有能力从设备下游发起网络流量，信任边界就可能被打破，而通过该设备发送流量的可信用户就面临着被劫持、被拒绝服务（DoS），或两者兼有的风险。大多数家庭用户不会受到严重影响，因为通常只有可信用户才会连接到家用路由器。对于企业和其他服务提供商而言，这些攻击的潜在影响则令人担忧得多。

本报告提到的潜在缓解措施应当在所有受影响的产品中被审视并落实。由于许多建议的攻击缓解措施本身都存在固有的权衡——在提升安全性的同时，也可能带来更高的 DoS 可能性并破坏协议兼容性——企业可能需要创建并审视威胁模型，以识别自身最大的风险。企业应当仔细审视其网络规划，尽可能确保任何不可信的工作负载都与可信工作负载及内部系统在物理上隔离，并优先在所有系统中使用强加密。

NatJack 攻击的监控、检测与防御，是路由器、防火墙、VMM（虚拟机监视器）、云基础设施与网络监控设备厂商极为重要的关注与研究领域。这一领域的未来研究，对于开发和引入更有效的缓解策略、以及更不易受到攻击的创新 NAT 行为，具有关键意义。

---

> **版权声明**：© 2026 SODIUM-24, LLC · 公开发布 · 分发不限（Public Release. Distribution unlimited.）
> 原文：NatJack White Paper, Revision 1.0（2026 年 8 月）· https://www.sodium24.com · 补丁状态更新见 https://natjack.io
