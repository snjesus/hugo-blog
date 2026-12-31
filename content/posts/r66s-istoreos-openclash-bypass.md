---
title: "R66S 做旁路由：iStoreOS + OpenClash 接爱快，WARP 节点靠 HTTP/2 才通"
date: 2027-01-01T03:36:00+08:00
tags: [R66S, iStoreOS, OpenClash, 爱快, 旁路由, WARP, usque]
description: "电犀牛 R66S 刷 iStoreOS 单臂占 192.168.31.254 做旁路由，爱快负责拨号和分流规则，OpenClash 出 fakeIP。WARP 用 usque MASQUE 接入，注册要走本机代理带认证，QUIC 超时改 HTTP/2 后 warp=on，节点延迟 219ms。"
---

# R66S 做旁路由：iStoreOS + OpenClash 接爱快，WARP 节点靠 HTTP/2 才通

> 结论先行：爱快继续做主路由，R66S 单臂占 192.168.31.254 只干分流，爱快规则一条不用改就能换设备。真正费时间的是 WARP：注册请求要走本机 OpenClash 代理并带上认证，隧道默认 QUIC 连不上，加 `--http2` 改走 TCP 才通。

## 拓扑：爱快分流，旁路只出 fakeIP

家里爱快拨号、DHCP、网关都不动。旁路设备只接一个口到爱快 LAN，原理是 DNS 分流加路由分流：

- 爱快把局域网的 53 端口 DNS 查询 DNAT 劫持到旁路设备（源地址限定在 Proxy 分组 192.168.31.120–250）。
- 国外域名在旁路拿到 198.18 段 fakeIP，爱快端口分流规则把目的 fakeIP 的流量下一跳送到 .254。
- 国内域名回真实 IP，爱快直连，不进旁路。

这套的好处是旁路设备可替换：先在爱快虚拟机里装 SMbox（Alpine）验证整条链跑通，再换 R66S 实体机，爱快侧规则零改动。N1 盒子留着 SMbox 配置当冷备，插回占 .254 就能恢复。

虚拟机里 WARP 节点测速下载 790 Mbps，说明虚拟机不是瓶颈；但实体机功耗低、不用占爱快资源，还是换了。

## R66S 刷 iStoreOS 的坑

R66S 是 RK3568、双 RTL8125B 2.5G 网口、TF 卡启动。用 iStoreOS 的 R6XS 通用版镜像（25.12.7），注意两点：

- 官方 img.gz 有个坑：gzip 数据后面拖了一截尾巴，解压报 trailing garbage，写卡工具会判损坏。文件本身没坏，MD5 和官方一致，解压出的 img 分区正常，写 img 即可。
- iStoreOS 单独的 R66S 页面停在 2023 年旧版，别用那个，用 R6XS 通用版。

OpenClash 装 0.48.002 的 apk 包，导入已有节点配置，Fake-IP 增强模式、规则模式、UDP 转发开，其余区域绕过、域名嗅探、DNS 代理、流媒体解锁全关，这就是旁路由的标准配置，不用再调。

切换前必须关 R66S 的 DHCP：lan 接口默认 DHCPv4、DHCPv6、RA 都是 server，不关会和爱快抢发地址。`dhcp.lan.ignore=1`，dhcpv6 和 ra 设 disabled。防火墙确认 masq 和 mtu_fix 开、流量卸载关。lan6 的 DHCPv6 客户端可以留着，那只是它自己拿地址，不发地址。

## WARP 接入：三道坎

节点里想加一个 Cloudflare WARP 出口。WireGuard 路线先排除：家里电信线拦 WARP 的 WireGuard UDP，8 个端点全灭。改用 usque 的 MASQUE 隧道，开 socks5，再套一层 sing-box 的 Shadowsocks 入口（.254:25345 转 127.0.0.1:25344），因为有些客户端不认 socks5 节点，SS 入口通用。

三道坎：

1. **BusyBox 没有 install 命令。** 安装脚本第一版用了 `install -m755`，在 iStoreOS 上直接报错停掉。改 cp 加 chmod。
2. **usque 注册直连不通。** `api.cloudflareclient.com` 在本机解析到 fakeIP，R66S 自己发出的流量没被送进旁路，TLS 握手超时。解法是让注册走本机 OpenClash 混合代理端口，但 OpenClash 开了代理认证，不带账号密码会被拒。认证信息在 uci 的 `openclash.@authentication[0]` 里，脚本里引用即可，不要写死在命令里。
3. **QUIC 隧道超时。** 注册成功、socks5 也监听了，但 MASQUE 连 162.159.198.2:443 一直 timeout，日志是 failed to dial connect-ip。usque 支持 `--http2`，用 HTTP/2 over TCP+TLS 代替 QUIC，加上之后立刻 warp=on。

两个服务写成 procd init 脚本开机自启：usque-warp（START=95，命令带 `--http2`）和 sing-box-warp（START=96）。最终 OpenClash 里 WARP 节点延迟 219ms，能正常选。

提醒一句 WARP 的老毛病：下载快、上传弱。虚拟机上测下载 790 Mbps、上传只有 6.84 Mbps。日常刷网页看视频当主力没问题，传大文件切回自建节点。

## IPv6 说明

配置里 ipv6 关着，OpenClash 的 DNS 不回 AAAA，设备拿到 fakeIP 的 IPv4 走旁路。但应用自己用 DoH 查到真实 IPv6 地址时，会从爱快直连出去，不进 R66S。Meta 和电报的 v6 段在爱快上有 ACL 专门阻断，逼它回落 IPv4；其它站 v6 直连通不通看情况，拦了一般自己回落。日常不用管，某个站卡住再针对性处理。

一句话总结：旁路由这套爱快分流加 fakeIP 的架构，换设备成本很低；WARP 在电信线上 WireGuard 和 QUIC 都别指望，usque 加 `--http2` 是目前能跑通的路。
