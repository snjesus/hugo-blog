---
title: "WARP IPv6 全军覆没，根因是 Verge 一个开关"
date: 2026-12-11T21:21:00+08:00
tags: [WARP, Cloudflare, IPv6, Mihomo, Clash Verge, MASQUE, WireGuard, Shadowrocket]
description: "2026 年 12 月 11 日晚：家里 Clash Verge 里 WARP 的 IPv6 怎么测都不通，MASQUE 与 WireGuard 两条线全军覆没，小火箭对照一测就通，最后在 Verge 生成的运行配置里找到顶层 ipv6: false——一个默认关闭的开关。这是第 41 篇。"
---

# WARP IPv6 全军覆没，根因是 Verge 一个开关

> 12 月 11 日晚，家里 M4 上的 Clash Verge：WARP 的 IPv6 出口怎么测都不通，MASQUE 与 WireGuard 两条线全军覆没，内核、MTU、协议栈逐个排除，最后用小火箭对照证明隧道本身没问题，根因在 Verge 生成的运行配置里——订阅文件顶部明明写着 `ipv6: true`，运行配置顶层却是 `ipv6: false`。开关一开，三条 IPv6 全通。
>
> 环境：家里 M4（macOS 26.5.2），Clash Verge Rev，内核 v1.19.33 Mihomo，TUN 开着。

---

## 20:06：起点——甲骨文 IPv6 节点 Timeout

guo 点选保留“甲骨文VPS-TLS-IPv6”节点。家里电信到甲骨文首尔的 IPv6 路 15% 丢包、约 293ms，Verge 显示 Timeout，但节点本身完好，自动选择会跳过它。

## 20:07：要一条免费的 IPv6 线路

guo 问“有免费的ipv6 vps或是vpn吗？帮我搞条线路”。

查证：永久免费 VPS 只有甲骨文与谷歌 e2-micro；e2-micro 是美国区、每月约 1GB 出站且到中国不免费，不合适。免费 IPv6 VPN 的候选是 Cloudflare WARP，配置里已有 WARP直连（MASQUE 双栈）。先测 WARP 的 IPv6 出口。

## 20:10：MASQUE 实测——只出 IPv4

TUN 开着、节点选择 = WARP直连：

```
$ curl -6 -m 10 https://api6.ipify.org
curl: (35) LibreSSL SSL_connect: SSL_ERROR_SYSCALL

$ curl -6 -m 10 https://api64.ipify.org
104.28.220.213
```

流量走了 WARP，但只出 IPv4（Cloudflare 出口），出不了 IPv6。

## 20:12：搜修复办法

网上搜到的说法：WARP 本身双栈；MTU 1280 是最常被提到的 IPv6 断流修复；Mihomo 侧需 `ipv6: true` + TUN 支持 IPv6；标准修法是把 WARP 从 MASQUE 换成 WireGuard 出站。

核对配置：顶层 `ipv6: true`、dns `ipv6: true`、MASQUE 节点 `mtu: 1280` 都早已设好，排除这两处。

## 20:14–20:19：改成 WireGuard 出站

先核密钥：原有 41 个 MASQUE 节点的密钥解开是 P-256（MASQUE 的 QUIC/TLS 密钥），不是 WireGuard 的 X25519 密钥，不能复用。

用 wgcf v2.3.1 新注册了一个免费 WARP 账号并生成标准 WireGuard 配置（注册时用 `wgcf register --accept-tos`）。

隧道地址：IPv4 `172.16.0.2/32`，IPv6 为 `2606:4700:110:8be1::/64` 段内的一个 /128 地址；对端为 Cloudflare 标准 WARP 公钥，AllowedIPs `0.0.0.0/0,::/0`，MTU 1280。

配置改动：新增 5 个 WireGuard 代理（162.159.192.1/193.1/195.1，端口 2408/500/4500），新建 url-test 分组 WARP-WG，加进节点选择；41 个 MASQUE 节点原样保留作备用。

## 20:21–20:24：WireGuard 实测仍失败

```
$ curl -6 -m 10 https://api6.ipify.org
curl: (35) LibreSSL SSL_connect: SSL_ERROR_SYSCALL
```

Verge 显示：节点选择已切到 WARP-WG；WARP-WG 分组当前选中 WARP-WG-4500，测速 172ms（url-test 走 IPv4，证明隧道 IPv4 通）。

诊断：

- `curl -6 -m 10 https://api64.ipify.org` → `104.28.220.208`（仍是 IPv4 Cloudflare 出口）。
- `curl -6 -v https://api6.ipify.org`：DNS 返回 `::ffff:198.18.9.185`（Mihomo fake-ip 地址 198.18.9.185 的 IPv4 映射形式）；curl 连上、ClientHello 发出，约 4 秒后 `SSL_ERROR_SYSCALL`。Mihomo 拦截后向真实 IPv6 拨号那一步没通。
- `ping6 -c 3 2606:4700:4700::1111`：三包全通、约 73ms，但源地址是家里宽带，走直连不是隧道，证明不了隧道。
- `curl -6 -k -m 10 "https://[2606:4700:4700::1111]/"`：10 秒连接超时。字面 IPv6 地址绕开了 DNS/fake-ip，仍死，问题在 IPv6 拨号/隧道本身，不是 fake-ip。

## 20:27：甲骨文节点对照——结果不可靠

切到“甲骨文VPS-TLS-IPv6”再测 api6，同样失败。但这个结果不可靠：电信到首尔 IPv6 路丢包 15%、约 293ms，且选该节点当主用选择器会断助手到 Mac 的长连接（TUN 开着，助手连接也走当前选中节点）。

结论：该节点只能放自动选择/故障转移里当备胎，不能当主用；这次对照不能据此认定 Mihomo 的 IPv6 拨号普遍有问题。

## 20:33–20:40：深挖——内核、端口、协议栈

- 内核 v1.19.33 Mihomo，基本最新（v1.19.34 的更新日志未提 wireguard IPv6 修复），升级内核不是解法。
- 混合端口实际是 7897 不是 7890（Verge 界面端口设置覆盖了配置里的 `mixed-port: 7890`）。
- v1.19.32 把默认 IP 栈改成新的 mipstack。MASQUE 与 WireGuard 两条线路 IPv6 同一种死法、IPv4 都正常，猜测是新栈的 IPv6 有问题。
- 给 5 个 WireGuard 节点各加 `ip-stack: mode: gvisor`（MASQUE 节点未动）。20:43 复测：字面 IPv6 仍 10 秒超时，api6 仍 `SSL_ERROR_SYSCALL`。内核接受了配置、无报错（说明此构建带 gvisor），内部栈猜测证伪。

## 21:01：小火箭对照——隧道本身没问题

iPhone 小火箭导入 wgcf 的 WireGuard 配置，连家里 Wi-Fi，Safari 打开 api6.ipify.org，返回 `2a09:bac5:1ef3:2da5::48c:6f`——Cloudflare WARP 的 IPv6 出口，通了。

同一个账号、同一把密钥、同一条隧道：标准 WireGuard 客户端通，Mihomo 不通。问题在 Mihomo 这边。M4 上装了小火箭后同样通了。

## 21:12–21:20：根因——运行配置顶层 ipv6: false

读 Verge 生成的实际运行配置 `clash-verge.yaml`：订阅文件顶部明明写着 `ipv6: true`，但运行配置顶层是 `ipv6: false`。

Verge 设置里有个 IPv6 总开关，默认就是关的，它覆盖了订阅文件的值。顶层 `ipv6: false` 时内核仅处理 IPv4、所有 IPv6 功能被禁用（不解析 AAAA、不能拨 IPv6）。

这解释了全部现象：MASQUE、WireGuard、甲骨文节点三种 IPv6 全军覆没；`curl -6 api64` 返回 IPv4 地址（内核只解析 A 记录）；字面 IPv6 超时（内核不拨 v6）。MTU、密钥、内核版本、协议栈，全是弯路。

附带解开两个小谜：混合端口实际是 7897（Verge 界面设置覆盖配置）；外部控制走 Unix socket、不监听 9090（Verge 设置里外部控制是关的），所以之前 `curl http://127.0.0.1:9090/version` 没反应。

## 修复与验证

Verge → 设置 → Clash 设置 → 把 IPv6 开关打开 → 重新激活订阅 → TUN 重新打开 → 选 WARP-WG：

```
$ curl -6 -m 10 https://api6.ipify.org
2a09:bac5:1ef3:2da5::48c:6f
```

通了。运行配置核实：顶层 `ipv6: true`、TUN 开着，dns 段多了 `fake-ip-range6: 2001:2::0/64`。

## 21:20–21:21：尾声

甲骨文 IPv6 节点也通了——之前那次失败是开关关着加线路丢包双重原因。那条路仍有约 15% 丢包，留着当备胎。

WARP-WG 中间有一次超时，复测两次都通，是偶发握手卡住。

闭环：根因就是一个开关；MASQUE、WireGuard、甲骨文 VLESS 三条 IPv6 全部通。

## 教训

1. **先看运行配置，再挖内核。**订阅文件写了什么不等于内核跑的是什么，Verge 生成的 `clash-verge.yaml` 才是准的。顶层 `ipv6: false` 一眼就能看到，这一晚的弯路本可以省掉。
2. **对照测试要换客户端，不要只换出站。**MASQUE 与 WireGuard 在同一个客户端里同一种死法，说明问题在客户端之下；小火箭一测就通，立刻把范围缩到 Mihomo。
3. **不可靠的对照不算数。**甲骨文节点那次测试，线路丢包 15% 还断助手连接，失败了也证明不了什么；开关修好后它自己就通了。
4. **默认关闭的开关最容易漏。**Verge 的 IPv6 开关默认关，订阅文件里 `ipv6: true` 写了也白写。换客户端、重装、换订阅后都值得先看一眼这个开关。
