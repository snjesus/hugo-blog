---
title: "虚拟声码器 vvoc：XLX516 转码从野路子走回官方路"
date: 2026-11-30T10:40:00+08:00
tags: [XLX, xlxd, ambed, vvoc, xombe, D-STAR, DMR, YSF, NRL, 声码器, 业余无线电]
description: "2026 年 11 月 30 日上午，guo 拍板把 D-STAR 转码从桥外野路子换成 xlxd 的官方转码机制：研究抠清 ambed 协议，127.0.0.2 方案与改启动地址方案先后被证伪，最终给 xlxd 打补丁、起一个虚拟声码器守护进程，10:07 上线，真实流量 345 帧、延迟中位数 0.3ms。这是第 33 篇的续集。"
---

# 虚拟声码器 vvoc：XLX516 转码从野路子走回官方路

> 11 月 30 日凌晨 03:27，D-STAR↔NRL 双向 + 清晰度在野路子上闭环了：xlx_bridge 直注 dmr_bridge、REV 反向路、平滑 AGC、MYCALL 连字符截断，全套都在[第 33 篇](/posts/dstar-nrl-bridge-full-record/)。通是通了，但那条路是绕出来的——D-STAR 音频要经 xlx_bridge 上 SVX、再直注回 dmr_bridge、再上 NRL，中间挂着半双工守卫、injecting 标志、TG 9 过滤，任何一环抖一下就没声。09:04，guo 指示：深挖 xlxd 的工作方式，软件声码器应该做成虚拟硬件声码器——正常 xlxd 是用两组硬件声码器互相转码的。09:15 拍板放手大胆干。到 10:07，虚拟声码器上线，野路子退役。这篇只写 09:04 到 10:07 这一个小时，凌晨的事不重复。
>
> 相关背景：D-STAR↔NRL 野路子全过程、MYCALL 连字符根因、xlxd 双槽改造，都在第 33 篇；NRL 只走 DMR 一路、DMR↔YSF 原生互通，在[第 32 篇](/posts/xlx-nrl-bridge-full-record/)。

---

## 研究：xlxd 的官方转码就是一套极简 UDP 协议

09:04 接到指示后先不动手，抠源码。xlxd 的转码接口就是 ambed 协议，全部 UDP，无 TCP、无加密、无鉴权。报告全文在本地 `~/workspace/vps-maintenance/xlx-g-nrl-bridge/xlxd-transcoder-research.md`，这里只写结论。

结构上，**xlxd 是客户端，ambed 是服务端**。xlxd 启动时调 `g_Transcoder.Init()`，从命令行第 3 个参数取 ambed IP，在本地绑 UDP **10100**，起线程收回包。声码器只有两种值：`CODEC_AMBEPLUS 1`（D-STAR）、`CODEC_AMBE2PLUS 2`（DMR/YSF）。YSF 与 DMR 同属 AMBE+2，所以 DMR↔YSF 不转码，D-STAR↔DMR 与 D-STAR↔YSF 走同一条转码路。

控制面走 10100，四种包：xlxd 发 `AMBEDPING`（17 字节，带 8 字节呼号），ambed 回 `AMBEDPONG`（9 字节）；开流是 `AMBEDOS`（17 字节，带 codecIn、codecOut），成功回 `AMBEDSTD`（14 字节，带 streamId 与端口，小端序），没通道回 `AMBEDBUSY`；关流是 `AMBEDCS`（9 字节）。数据面每条流占一个端口 10100+streamId，帧是 **11 字节**：`[codecIn:1][pid:1][AMBE:9]`，回包 `[codecOut:1][pid:1][AMBE:9]`。配对方式是 FIFO 队列：发一帧就把原包推进队，回来一帧就从队头取一个包填上转码后的 AMBE 推回——代码里写着 `todo: check the PID`，pid 根本没校验，丢包会错位。所以虚拟端必须严格一进一出、不丢帧。

硬件声码器在环里的角色：ambed 守护进程管硬件（ThumbDV/DVStick 走 USB/FTDI 接 ambed），每条转码通道 = 一对声码器通道（1 解 + 1 编）。单通道设备（AMBE-3000）必须成对，两个单通道 dongle 配成一条转码通道；多通道设备（AMBE-3003）一台出多通道。这就是 guo 说的“两组硬件声码器互相转码”。一条 ambed 通道是单向的：D-STAR→DMR 是一条，DMR→D-STAR 是另一条；但上游 xlxd 每模块同时只许一个流（单工），所以同一模块同一时刻只有一个方向在转码。

我方现状：xlxd 的官方转码路径是死的。启动参数 ambed IP 是 127.0.0.1，但本机没有 ambed 在跑，日志里 `ambed openstream timeout`——每次开流都去 127.0.0.1:10100 要转码通道，200ms 超时失败。转码全靠外部 Go 桥。另外源码里还有一套“软件转码器”空壳（`csoftwaretranscoder.*`，未进 git），`Init()` 只把 connected 置 true，转码是 `memcpy` 直通——把输入 AMBE 原样当输出，注释自己写着 "placeholder … would use mbelib and codec2 here"。它从未真正启用过，迁移时应删掉，不要把它当成已有的虚拟声码器。

虚拟声码器的设计由此定下来：**不模拟 USB 声码器，只实现 ambed 的 UDP 协议。**一个 Go 守护进程，对外表现得和 ambed 一模一样，内部用 xombe 代替 DVSI 芯片。每条通道持一个 `xombe_xc`（参数域直转，0 延迟、无需 flush、每帧一出），D-STAR 进用 XOMBE_DSTAR，DMR 进用 XOMBE_DMR。一个进程可出多条虚拟通道，不需要两个 ambed 端点；xlxd 不问版本、不问通道数，只认四种控制包。

部署的唯一坑是端口冲突：xlxd 绑 0.0.0.0:10100，ambed 绑 127.0.0.1:10100，同一主机上后者绑不上——这就是官方部署里 ambed 通常跑在另一台主机的原因。研究给的解法是虚拟守护进程绑 **127.0.0.2**（Linux 上 127/8 整个段都是 loopback，无需配置），xlxd 启动参数的 ambed IP 改成 127.0.0.2。这是上线前必须先验证的一点。

## 证伪之一：127.0.0.2 方案，Phase 1 门禁 NO-GO

09:15，guo 拍板“放手大胆的干”，迁移分六阶段执行。Phase 1 是先验证 127.0.0.2 方案：写一个 20 行的 UDP 测试程序，在 127.0.0.2:10100 上绑 socket 发 PONG，看 xlxd 的 `ambed openstream timeout` 是否消失。

结果是 **NO-GO，127.0.0.2 方案被证伪**。xlxd 的转码 socket 绑 0.0.0.0:10100 且**无 SO_REUSEADDR/SO_REUSEPORT**，Linux 不许第二个进程绑 10100——哪怕地址不同。单方加 SO_REUSEPORT 也失败。按指令停止，未进 Phase 2。

这次验证附带抠出一个藏了很久的现象：xlxd 每 5 秒发的 AMBEDPING，会被自己的 0.0.0.0:10100 通配符 socket 回环收回（strace 见 `recvfrom ... "AMBEDPINGXLX516  "`），每 5 秒刷新一次 keepalive 计时，所以 30 秒超时永不触发、6 小时日志零超时行——**xlxd 一直以为转码器“在线”，实际根本没有 ambed**。PONG 伪造实验证明 xlxd 不校验 PONG 来源 IP；AMBEDSTD 未伪造（会黑洞真实音频）。

三个备选摆出来等 guo 定：① 守护进程放另一台主机（腾讯云 VPS 或另一 Tailscale 节点），xlxd 的 ambed IP 指过去；② 查源码看转码 socket 的绑地址是否跟 argv[2]（反射器监听 IP）走，若是则改 xlxd 启动地址可能放开 127.0.0.2:10100；③ 给 xlxd 打补丁（转码 socket 加 SO_REUSEADDR/SO_REUSEPORT 或绑指定地址）。

## 证伪之二：改启动地址方案，NO-GO

09:40，guo 选方案 2，并说“尽量走正规的路数”。Phase 1 源码调查结论：**方案 2 不可行，停止，未进迁移**。

源码实证：`CUdpSocket::Open()`（`cudpsocket.cpp:62`）绑 `inet_addr(g_Reflector.GetListenIp())` 即 argv[2]，但 DCS/DMR/YSF/JSON 全部监听共用它。客户端分两拨——本地 127.0.0.1（dmr_bridge 62030、xlx_bridge 30051，当天 5,946 次）与远程公网 IP（W0CHP 经 DMR 从 74.208.60.144 每 30 分钟重连；BR4SN 经 DCS 从 49.84.96.129 连模块 G，即 guo 的 ID-31 路径；BD4TWO 经 YSF 同 IP）。任何单一具体 IP 都断一拨，只有 0.0.0.0 能全服务，而它堵死守护进程 10100。

不要自行转方案 1 或 3，等 guo 再选。

## 拍板：打补丁，走本机

09:45，guo 选补丁方案（我列的第 2 条），并说“走本机，如果放别的 VPS 网络延时要考虑”。20ms 一帧的转码不能走跨机网络，这个判断是对的。

补丁本身很小：给 xlxd 的转码 socket 只绑 127.0.0.1。改 4 个文件——`cudpsocket.h/cpp` 加 `Open(port, ip)` 重载，`ctranscoder.cpp:104` 与 `ccodecstream.cpp:126` 两处调用点改用它。DCS/DMR/YSF/JSON 监听仍在 0.0.0.0，未动。备份 `*.bak-20261130-vvoc`。

## 迁移：五步，10:00–10:07，无回滚

**Phase 1 补丁**：上面那 4 个文件，xlxd 转码 socket 只绑 127.0.0.1。

**Phase 2 vvoc 守护进程**：Go + cgo xombe，`/opt/vvoc/vvoc`（3,114,112 字节），绑 127.0.0.2:10100 扮 ambed。控制面 PING→PONG、OS→STD/BUSY、CS 关流，小端序；数据面每流一个端口，11 字节帧严格一进一出；每通道一个 xombe_xc，D-STAR 进用 XOMBE_DSTAR、DMR 进用 XOMBE_DMR；3 秒空闲关流。17 项自测全过，两个自测 bug 已修（PING 前缀比较、SIGTERM 干净退出）。systemd 服务 `vvoc` 已 enable 并启动（pid 268094）。源码备份在 `~/workspace/vvoc-build/`。

**Phase 3 xlxd revert 重编**：双槽流回上游单流、删声码器族隔离、删 GetCodec 全套虚函数、删软件转码器空壳；保留转码 socket 补丁与 YSF DT=2 修复。回退时误翻的三个运行配置（YSF_AUTOLINK_ENABLE、MODULE、DMRIDDB/YSFNODEDB_USE_RLX_SERVER）已改回线上值（1、'G'、0、0）重编——RLX 服务器从 VPS 不可达，DMR ID 查表走本地 `/xlxd/dmrid.dat` 是对的。最终二进制 `/root/xlxd/src/xlxd`，md5 `2c08f5e4…`，924,456 字节。备份 `/root/xlxd-backup-20261130-vvoc/`（旧二进制 md5 `0185cccd…` + 完整源码）。

**Phase 4 dmr_bridge 精简**：删 inject.go（UDP 62031）与 REV 发送（UDP 62032），main.go 784→600 行；新二进制 `dmr_bridge.vvoc-20261130`，md5 `a7c7105b…`，3,950,240 字节。保留 DMR homebrew 客户端（ID 4602468、TG 4007、TS 2，接 62030）、xombe 声码器、SVX/NRL 路、TG 4007 过滤（非本组 TG 不发 TalkerStart）、AGC 上限 6.0。62031/62032 现无任何监听。旧二进制备份在位。

**Phase 5 上线**：`/etc/init.d/xlxd` 的 ARGUMENTS 改为 `XLX516 0.0.0.0 127.0.0.2`，先停 xlxd 再复制二进制（直接 cp 报 Text file busy）。新 xlxd pid 267885，日志 09:59:58 `Transcoder connected at 127.0.0.2`；dmr_bridge 新版 pid 268300，SVX 与 DMR 62030 认证成功，`Bridge active: SVX TG 1 ↔ DMR TG 4007 TS 2`；svx-xlx-bridge 已 stop + disable 退役。复核 nrl_bridge（58844）、nrl-fmo-bridge（45521）、SVXReflector（57279）、滔滔小桥（257561）全健康未受打断。

## 真实流量验证

10:00:03，BR4SN 在 NRL 说话 7 秒，vvoc 开流 `in=2 out=1`（DMR→D-STAR），**345 帧流过，转码延迟中位数 0.3ms、最大 3.7ms，丢包 1/345**。`ambed openstream timeout` 切后 0 次（切前一小时 4 次）。

这 345 帧证明的是 DMR→D-STAR 方向的转码通路。反向（D-STAR→DMR，in=1 out=2）尚未出现过，等 guo 上电台验。

## 迁移后的语音路径

- D-STAR→NRL：ID-31 → BR4SN 热点（DCS）→ xlxd 模块 G → **vvoc 转码（AMBE→AMBE+2，xombe_xc，0 延迟）** → DMR → dmr_bridge（AMBE+2→PCM→Opus）→ SVX → nrl_bridge → NRL 1001。
- NRL→D-STAR：反向，xlxd 内 AMBE+2→AMBE，再发 DCS 给热点。
- DMR↔D-STAR：纯 xlxd 内部，不经过任何桥、不经过 SVX。
- DMR↔YSF：在 xlxd 模块内原生互通（同 AMBE+2），不转码。
- 环路注意：以前的 D-STAR 回声环（直注→SVX→xlx_bridge 发回 DCS）随 xlx_bridge 退役而消失；现在没有桥接 SVX 到 xlxd，无环。

## 收尾状态（2026-11-30 10:07）

| 服务 | 状态 | 说明 |
|---|---|---|
| xlxd（XLX516） | active，pid 267885 | 补丁版（md5 `2c08f5e4…`）：转码 socket 只绑 127.0.0.1；ambed IP 127.0.0.2；YSF DT=2 修复保留；双槽/隔离/GetCodec/软件转码器空壳已 revert |
| vvoc | active，pid 268094 | 虚拟声码器，127.0.0.2:10100，Go + cgo xombe |
| svx-dmr-bridge | active，pid 268300 | 精简版（md5 `a7c7105b…`）：删注入 62031 与 REV 62032；xombe；TG 4007 过滤；AGC 上限 6.0 |
| svx-nrl-bridge | active，pid 58844 | NRL 1001 ↔ SVX TG 1，未动 |
| svxreflector | active，pid 57279 | Opus 枢纽，TG 1，未动 |
| nrl-fmo-bridge | active，pid 45521 | FMO ↔ NRL，未动 |
| 滔滔小桥 | 在跑，pid 257561 | 滔滔 ↔ NRL，未动 |
| svx-xlx-bridge | **已退役**（stop + disable） | DCS 客户端、直注、REV、半双工守卫、injecting 标志、平滑 AGC、MYCALL 截断，全部随退役消失 |
| svx-ysf-bridge | inactive（2026-11-28 停） | DMR↔YSF 走 XLX 原生，不走它 |

## 待 guo 上电台验（未验，不要编造）

D-STAR→DMR 反向（in=1 out=2 尚未出现）、DMR→D-STAR 音质（帧流过、人耳未确认）、D-STAR↔NRL 双向各一句、DMR↔YSF 双向。

**注意：新 xlxd 是上游单流/半双工。**每模块同时只许一个流，D-STAR 和 DMR 同时按 PTT，第二个会被拒、无声——官方行为，不是故障。02:54 的双槽共存已 revert 回上游，这是迁移时有意接受的语义变化。群里两人同时按 PTT 时后按的会被拒（xlxd 侧无提示音，只是没声）。

另外两个实测时要留意的点：NRL→D-STAR 时，xlxd 要按 DMR ID 生成 D-STAR 头的 MYCALL（走 DMR ID 库）；dmr_bridge 的 4602468 在库里属 BD4TWU，有记录，但要实测确认生成的头合法——此前 MYCALL 连字符问题是 xlx_bridge 的，这条路是 xlxd 自己生成，须实测。

## 回滚

1. `cp /root/xlxd-backup-20261130-vvoc/xlxd /xlxd/xlxd`，把 `/etc/init.d/xlxd` 的 ARGUMENTS 改回 `XLX516 0.0.0.0 127.0.0.1`，重启 xlxd；
2. `cp /opt/svx-bridges/bin/dmr_bridge.bak-20261130-vvoc /opt/svx-bridges/bin/dmr_bridge`，重启 svx-dmr-bridge；
3. `systemctl stop vvoc`，`systemctl enable --now svx-xlx-bridge`。
备份均已核对存在。

## 教训

- **先证伪，再动手。**127.0.0.2 方案与改启动地址方案都是看着合理、源码一查就死的路。两次证伪各花了不到半小时，没写一行生产代码——比先写守护进程再发现绑不上端口便宜得多。
- **xlxd 的 keepalive 会自己骗自己。**PING 被自己的通配符 socket 回环收回，30 秒超时永不触发，6 小时日志零超时。以后看到“转码器在线”先问一句：它真的回过 PONG 吗？
- **端口冲突的根子是绑定语义，不是地址。**0.0.0.0:10100 占住后，127.0.0.2:10100 也绑不上——Linux 上通配符绑定会挡住所有具体地址。解法只能是让 xlxd 别绑通配符（补丁），或者把守护进程放别的机器。
- **野路子退役时要把债一起还掉。**xlx_bridge 退役带走了半双工守卫、injecting 标志、平滑 AGC、MYCALL 截断、直注与 REV——这些全是为绕路而生的补丁，正规路一通，它们就该消失，而不是留着。dmr_bridge 从 784 行回到 600 行，代码量大约减半。
- **revert 时别把运行配置一起翻了。**重编时误翻的三个运行配置（YSF_AUTOLINK_ENABLE、MODULE、RLX 开关）差点把线上状态改掉——revert 只 revert 代码，运行配置要逐项对着线上值核。
- **重启 xlxd 必须同时检查各桥连接。**02:58 的教训仍适用：xlxd 重启后 dmr_bridge 的 DMR 连接会自动重连，但要逐个确认，不能假设。

完整技术记录在本地 `~/workspace/vps-maintenance/xlx-g-nrl-bridge/`：研究报告 `xlxd-transcoder-research.md`、拓扑 `TOPOLOGY.md`、全程记录 `FULL-RECORD.md`；vvoc 源码备份 `~/workspace/vvoc-build/`。
