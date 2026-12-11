---
title: "kramd 开 IPv6 与 ARM 两次没建出来"
date: 2026-12-11T15:55:00+08:00
tags: [甲骨文, Oracle Cloud, IPv6, DHCPv6, Xray, VLESS, ARM, kramd]
description: "甲骨文控制台 MFA 恢复的当天中午，给免费小机 kramd 分了一个 IPv6 地址：客机没有 SLAAC，只能 DHCPv6 取地址；节点入口双栈、出口双栈，端到端实测全通。同一天又试了两次开免费 ARM 实例，一次 API 超时、一次服务限额被拒，计划取消。这是第 39 篇。"
---

# kramd 开 IPv6 与 ARM 两次没建出来

> 12 月 11 日中午甲骨文控制台 MFA 恢复后，当天干了两件事：给免费小机 kramd 注册 IPv6 地址，节点双栈实测全通；再开一台免费 ARM 实例，两次都没建出来，计划取消。
>
> 机器：kramd，甲骨文 Always Free AMD 小机，公网 64.110.71.243，首尔 ap-seoul-1，Debian 13，约 1GB 内存、46G 盘。上面 Xray 早就在跑，443 Reality + 8443 TLS 两路。

---

## 12:13：给 kramd 注册 IPv6 地址

guo 一句话：帮这台 AMD 小主机注册个 IPv6 地址。

12:23（04:23:14 UTC），给主 VNIC 分了 IPv6：`2603:c022:8001:d580:0:ac06:26cc:93e6`，子网前缀 `2603:c022:8001:d580::/64`。

但客机一开始没有全局 IPv6。根因查清了三点：

- OCI 的 RA 从 `fe80::200:17ff:fe73:7ae4` 发出，带 M 标志，要求 DHCPv6。
- 前缀信息只有 L 标志、没有 A 标志，不会 SLAAC。
- kramd 上 dhcpcd 管理 ens3，把 `accept_ra` 与 `autoconf` 设为 0——这是它用户态处理 RA 的正常行为，不是配错了。

执行 `dhcpcd -n ens3` 后，DHCPv6 成功取到控制台分配的地址。地址是 /128 动态租约，默认路由 `default via fe80::200:17ff:fe73:7ae4 dev ens3`，dhcpcd 会续租，重启后也应重新取得。

## 出站验证：IPv6 通了

- ping `2606:4700:4700::1111`，三包全通，约 1.5ms。
- `curl -6 https://api64.ipify.org`，返回的就是上面那个 IPv6。
- `curl -6 https://google.com`，返回 200。

15:42 复查：ens3 上仍有这个全局 IPv6，租约剩余约 21.7 小时，出站三项复测全通。

## 节点双栈验证：入口与出口都是双栈

Xray 入站监听未指定地址，默认双栈。443 与 8443 同时在 IPv4 与 IPv6 上监听。

先从外部直连验证入口：经 IPv6 连 `[2603:c022:8001:d580:0:ac06:26cc:93e6]:443` 与 `:8443`，TCP 握手均成功。

再用 Xray 客户端经节点 IPv6 端到端实测：

- **443 Reality：通。**走代理后出口 IPv6 是节点 IPv6，出口 IPv4 是 64.110.71.243，Google 200，brandmeister.network 200。
- **8443 TLS：通。**自签证书的 SAN 只有 IPv4，须跳过证书验证。IPv4、IPv6 两条路连到的证书指纹相同，确为同一台 Xray。

结论：节点入口双栈、出站双栈均通；IPv6 目标走 IPv6 出口，IPv4 目标走 IPv4 出口。入站 SSH 尚未单独用 IPv6 验证过，不要声称能用 IPv6 SSH 进去。

## Clash 配置：新增 IPv6 节点，IPv4 节点保留

新增代理「甲骨文VPS-TLS-IPv6」：server 写节点 IPv6，servername 仍填 IPv4，skip-cert-verify。加进「🚀 节点选择」「♻️ 自动选择」「🔄 故障转移」。原 IPv4 节点「甲骨文VPS-TLS」保留作 fallback。

## 家里到首尔的 IPv6 路：能用，但只当备胎

家里电信到甲骨文首尔的 IPv6 路约 15% 丢包、约 293ms。Verge 测速 5 秒超时，所以这个节点显示 Timeout。节点本身没坏，留着当备胎，自动选择超时会跳过。

注意：**选它当主用选择器会断助手到 Mac 的长连接**——TUN 开着时助手的消息也走当前选中节点，那条路一抖长连接就断。只能放自动选择与故障转移里当备胎。

## 12:25：ARM 实例两次没建出来

guo 说“再开一台 arm 实例”，没指定名称、系统、区域、规格、网络或用途。以下均是助手假设、未得到逐项确认：名称 `arm-4c24g`，首尔 ap-seoul-1、AD-1，`VM.Standard.A1.Flex` 4 OCPU / 24GB，Ubuntu 24.04 Minimal aarch64。

**第一次**：向导填完点创建，报 `API 错误 — Request not completed within 20000 ms`。随后实例列表核查只有 kramd 一台，第一次超时没有建出实例，无重复创建风险。

**第二次**：重新填完整向导再点创建，报：

```
API 错误 — The following service limits were exceeded: standard-a1-memory-count,
standard-a1-memory-regional-count, standard-a1-core-count, standard-a1-core-regional-count.
```

当前租户或区域的 A1 core/memory 服务限额不足以创建 4 OCPU / 24GB 实例。限额数值与已用量尚未查清。网页搜索称甲骨文已于 2026 年 6 月 15 日把免费 ARM 额度从 4 核 24G 砍到 2 核 12G，是最可能的解释，但**未在控制台核实**，不要把这次失败说成“首尔没容量”——已证实的是服务限额错误。

guo 已中断，计划视为取消。除非他再次明确要求，不要自行重试、降规格、换区域。

若他要求恢复：先汇报两次未创建的完整结果，再打开限额页面查四项 `standard-a1-*` 的限额与已用量，把数值和可选处理（按 2 OCPU / 12GB 建、申请提高限额、换区域）报给他，不要静默降规格或换区。

## 现状与遗留

- kramd IPv6：`2603:c022:8001:d580:0:ac06:26cc:93e6/128`，动态租约，dhcpcd 续租；出站与节点双栈均已实测通。
- Clash：甲骨文 IPv6 节点已加入三个分组，原 IPv4 节点保留；该节点只当备胎，不当主用选择器。
- ARM 实例：两次未建出，计划取消。限额数值未查，2 核 12G 之说未在控制台核实。
- 附带：助手 SSH 出口是 NAT 池 87.81.x.x，安全组放行建议 87.81.224.0/19，只限 22 端口；池可能变，变了再报新段。
