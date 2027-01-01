---
title: "旁路由上线后五课：WARP 延迟最低却不能选、iPhone 无互联网是 DNS 的锅"
date: 2027-01-01T12:00:00+08:00
tags: [旁路由, OpenClash, WARP, DNS, fakeIP, iPhone, 爱快]
description: "R66S 旁路由上线一夜踩的五个坑：WARP 节点延迟全场最低但 QUIC 过不去、iPhone 显示无互联网根因是 nameserver-policy 把国外域名送国外 DoH 超时、fakeIP 分组要补 Meta 真实 IP 段、SMbox 与 OpenClash 选型、IPv6 是旁路暗门。"
---

# 旁路由上线后五课：WARP 延迟最低却不能选、iPhone 无互联网是 DNS 的锅

> 结论先行：旁路由搭好只是开始，真正费时间的是上线后的边角。节点延迟最低不等于能用，iPhone 无互联网先查 DNS 别查探活规则，fakeIP 分组要补真实 IP 段。

背景：R66S 刷 iStoreOS + OpenClash 单臂占 192.168.31.254 做旁路，爱快主路由负责拨号，DNS 劫持到旁路、fakeIP 流量送进旁路。搭建过程在上一篇，这篇记上线后一夜的五课。

## 一、WARP 延迟最低，但不能进自动组

节点列表里 WARP 延迟 197ms，全场最低，自建节点都在 340ms 以上。顺手切到自动选择、落在 WARP，结果 Muse 直接断连、油管播放停住。

原因：这条 WARP 是 usque 的 MASQUE 隧道，电信线拦 QUIC，只能加 `--http2` 走 TCP。延迟测的是 TCP 握手，当然低；但 Muse、油管都吃 QUIC，UDP 过不去，应用又不肯痛快回落 TCP，就卡死。

处理：WARP 从自动选择和故障转移组里摘掉，只留在节点选择里手动选。测速下载快是真的，当主力是假的。**看节点不能只看延迟数字，先看它走什么传输。**

## 二、iPhone 无互联网，根因是 DNS 策略不是探活

早上 iPhone 连 WiFi 显示无互联网连接。第一反应是苹果 captive 探活域名没放行，查了，`fake-ip-filter` 和直连规则里早就有。

真根因在 OpenClash 日志里：手机的苹果直连域名一串 `dns resolve failed: context deadline exceeded`。配置的 `nameserver-policy` 把 `geosite:geolocation-!cn` 全送 1.1.1.1、8.8.8.8 的 DoH 直连，国内直连这两个 DoH 就是超时。走代理的域名在节点端解析没事，只有直连域名全灭，探活拿不到解析，iOS 就判无互联网。

修法：`geolocation-!cn` 策略里国内 DoH（223.5.5.5、1.12.12.12）排前面，国外 DoH 保留兜底。顺手把家里 17 份 Clash 配置、6 份订阅全改了——这个毛病是母本带出来的，每份都有。

经验：**旁路由下直连域名的解析路径要单独想**。fakeIP 域名不解析、代理域名远端解析，只有直连域名靠本机 DNS 策略，它挂了表现就是各种探活失败、推送断连。

## 三、fakeIP 分组要补真实 IP 段

爱快端口分流的目的分组里原本只有 fakeIP 段 198.18.0.0/15 和电报的 7 个网段。问题是应用不一定走 DNS：自己用 DoH 查到真实 IP、或者硬编码 IP 直连，就绕过旁路了。电报段就是这么来的，Meta 同理。

把 Meta 的 AS32934 前缀从 RIPEstat 拉下来，231 条聚合到 34 段，加进爱快 fakeIP 分组，现在共 42 条。这样 Muse 就算直连 Meta 真实 IP，也会被送进旁路。

## 四、选型：OpenClash 胜在能改

上线前纠结过 Armbian + SMbox 还是 iStoreOS + OpenClash。SMbox 在虚拟机里确实稳，WARP 测速下载还跑出 790 Mbps。但它的订阅不认 WireGuard 节点、不认 socks5 节点，格式处处受限；更关键的是今天这种 DNS 策略问题，封装面板里没地方改。

OpenClash 这边改配置、推订阅、设备更新就修了，还和家里其它设备同一份 yaml 体系。结论：实体机 iStoreOS + OpenClash，SMbox 留在 N1 和虚拟机里当冷备，插回占 .254 就能恢复，爱快规则不用动。

## 五、IPv6 是旁路的暗门

配置里 ipv6 关着，OpenClash 不回 AAAA，设备走 fakeIP 的 IPv4。但应用自己查到真实 IPv6 地址时，流量从爱快直连出去，不进旁路。Meta、电报的 v6 段在爱快上有 ACL 阻断逼回落，其它站看情况。

试过关爱快内网 IPv6，确实逼回 IPv4，但全屋没 v6。这是取舍不是修复，最后还是靠 DNS 策略修好根因。**旁路由方案要提前想清 IPv6 走哪条路，别等应用自己选。**

一句话总结：旁路由的坑不在分流本身，在 DNS、传输协议和 IPv6 这三条边。延迟数字会骗人，日志不会。
