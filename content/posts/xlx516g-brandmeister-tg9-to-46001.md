---
title: "从 TG 9 到 46001：XLX516 G ↔ BrandMeister 桥双向打通全过程"
date: 2026-12-07T08:00:00+08:00
tags: [XLX, xlxd, BrandMeister, BM, STFU, MMDVM_Bridge, DVSwitch, DMR, D-STAR, TG, exportTG, 业余无线电]
description: "XLX516 G ↔ BrandMeister 桥 BM→XLX 早就通了，XLX→BM 却一直落在 TG 9 而不是 46001，46001 上的人听不到。TGRewrite 五次实测全败、DMRGateway 搭了又回滚，最后在 DVSwitch.ini 里找到 exportTG，一行配置让桥双向全通。这是第 36 篇。"
---

# 从 TG 9 到 46001：XLX516 G ↔ BrandMeister 桥双向打通全过程

> BM→XLX 早就通了，XLX→BM 却一直到不了 46001。12 月 5 日晚到 6 日晚，TGRewrite 试了五次、DMRGateway 搭了又拆，最后在 DVSwitch.ini 的示例文件里找到 `exportTG`，一行配置解决问题。12 月 6 日 19:50，ID-31 掐台验证通过：STFU 日志 `src=4601256 dst=46001`，桥自此双向全通。
>
> 机器：全部跑在国内阿里云 VPS（nrl-bd4two-site，101.132.21.119）。前情：BM 桥 12 月 1 日直连打通见本地记录，STFU 迁移见 12 月 5 日晚；这篇只写反向 TG 问题从发现到闭环的全过程。

---

## 现行架构

```
BrandMeister 4602 (TG 46001)
    ↕ ODMRT, UDP 54006
STFU (BD4XVG / 4601989, StartTG=46001)
    ↕ TLV, UDP 32100 / 32103
MB_XLX — MMDVM_Bridge (BR4SN / 460042, XLX:4007)
    ↕ Homebrew DMR, 127.0.0.1:62030
xlxd — XLX516 模块 G
    ↕ DMR / D-STAR (经 vvoc 转码) / YSF
```

- STFU：`/opt/STFU/STFU`，配置 `/opt/STFU/DVSwitch.ini`，日志 `/var/log/STFU.log`。BM 更希望 DVSwitch 用户走 ODMRT（STFU）而不是 MMDVM_Bridge 直连。
- MB_XLX：`/opt/dvswitch/xlx/MMDVM_Bridge.ini`（DMR Network 连 xlxd）+ `/opt/dvswitch/xlx/DVSwitch.ini`（TLV 连 STFU）。它是翻译层：STFU 只会说 TLV，xlxd 只认 MMDVM 协议。
- 看门狗：`/opt/dvswitch/watchdog.sh`，cron 每 5 分钟，监控 STFU（进程 + 日志 mtime）与 MB_XLX 进程。

## 症状：反向落在 TG 9

12 月 5 日 23:57，guo 用 Icom ID-31（D-STAR）从 XLX516 G 发射。BM 侧显示呼号 BD4TWO、源 ID 4601256 原样透传，呼号方向是对的——但去 BM 的是 **TG 9，不是 TG 46001**。46001 上的人听不到。

BM→XLX 方向一直正常：同一晚 23:01、23:02、23:13 三段 46001 话务都推到了 XLX，G 模块 LastHeardTime 正常更新。

## 五次实测：TGRewrite 全败

| 时间 | 动作 | STFU 日志 dst |
|---|---|---|
| 12-05 23:57 | ID-31 首掐 | 9 |
| 12-06 00:07 | MB_XLX [DMR] 节补一条 TGRewrite，再掐 | 9 |
| 12-06 13:29 | 带编号双规则（TGRewrite0 + TGRewrite1），再掐 | 9 |
| 12-06 13:32 | 同上，再掐 | 9 |
| 12-06 19:28 | 只留单条 TGRewrite0（9→46001），再掐 | 9 |

两次发现：

**第一，TGRewrite 必须带编号。**MB_GW 与 MB_XLX 原来写的都是不带编号的 `TGRewrite=2,9,2,46001,1`，查证 DVSwitch 社区资料（KC9UMR）确认：规则须写成 `TGRewrite0`、`TGRewrite1`，不带编号的根本不认。所以 TG 从来没改过。

**第二，带编号的对 TLV 转发流量也不改 TG。**13:33 改成双规则、13:36 再减到单规则，五次实测全是 TG 9。2019 年 DVSwitch 论坛有同款问题（BM→XLX 通、反向回不去），社区结论是这种情况须用 DMRGateway 改 TG。

一个附带结论：原来 MB_GW 那座桥八成也一样。XLX→BM 在 MB_GW 时代就没真机验过，它里面那条 TGRewrite 跟 MB_XLX 的是一模一样的写法，同样不生效。这 TG 问题不是换 STFU 才有的，是桥搭起来就有的，只是之前没验过反向，一直没发现。STFU 本身不是问题——它只是原样转发收到的 TG 9，自己没有改 TG 的功能。

## DMRGateway：搭了又回滚

12 月 6 日 19:30，guo 点头搭 DMRGateway，插在 xlxd 与 MB_XLX 之间（DMRGateway 的 [DMR Network 1] 指 xlxd，带 TGRewrite；MB_XLX 改指 DMRGateway）。

部署过程先踩了一个坑：取密码的正则（`re.S` 下 `(.*)` 贪婪）把 MB_XLX.ini 里 Password 行之后的多行一起吞进 Password 值，写坏了第一版 DMRGateway.ini。已用逐行取密码重写干净。教训：VPS 上改配置取密码只用逐行解析，不用跨行正则。

部署失败根因是决定性的：MB_XLX 连 DMRGateway 每约 70 秒超时重连，日志刷 "Unknown packet from the master"（收到 `DMRP`）。查 DMRGateway 源码证实：其中继侧（CMMDVMNetwork）只处理 DMRD 数据包，不处理登录/保活包、不发登录确认；而 MMDVM_Bridge 作为 DMR Network 客户端必须等登录确认才算连上，故永远连不上。

这还顺带更正了一个先例：方案称 "MB_GW 当年就是这么连 DMRGateway 的"并不成立——MB_GW 当时同样连不上，只是当时注意力在 BM 拒 DMRGateway 上，没人验这一段。

19:40 回滚：停 DMRGateway，MB_XLX 从备份恢复（BR4SN/460042、直连 xlxd 62030），看门狗去掉 DMRGateway 监控。回滚后 BM→XLX 立即恢复（BH1RZY、BD3ONG 话务正常转发）。

## 关键信息：TG 6 与 TG 9

19:42，guo 纠正一句：他用 DMR 手台连 XLX 反射器走的是 **TG 6**，不是 TG 9；ID-31（D-STAR）进 xlxd 转 DMR 才是 TG 9（日志五次证实）。所以 XLX→BM 有两个源 TG：DMR 手台 TG 6、D-STAR 转码 TG 9。往后任何改 TG 的办法都须把 6 和 9 都改到 46001。

当天日志里只有 TG 9（全是 ID-31 的测试），TG 6 尚未在桥上出现过。

## 破局：DVSwitch.ini 里的 exportTG

19:48，guo 让查 DVSwitch 配置文件。`/opt/dvswitch/DVSwitch.ini.example` 里 [DMR] 节有一行：

```
exportTG = 0   ; Which TG to export
```

`exportTG` 是 MB_XLX 往 TLV 伙伴（STFU）导出时的 TG。之前没写，默认 0 即原样透传，所以 TG 9 一路到了 BM。

在 MB_XLX 的 `/opt/dvswitch/xlx/DVSwitch.ini` [DMR] 节加上 `exportTG=46001`，重启 MB_XLX，日志确认读到 `Setting [DMR] exportTG -> 46001`。此后 MB_XLX 往 STFU 导出时强制 TG 46001，xlxd 来的 TG 9（D-STAR）与 TG 6（DMR 手台）都应改到 46001；BM→XLX 是导入方向，不受影响。

## 验证：双向全通

12 月 6 日 19:50，guo 用 ID-31 掐台：

```
STFU:  Begin TX: src=4601256 dst=46001 slot=2 cc=0
STFU:  TX state = OFF, DMR frame count was 9 frames
MB_XLX: received network voice header from 4601256 to TG 9
MB_XLX: received network end of voice transmission, 0.7 seconds, 0% packet loss, BER: 0.0%
```

MB_XLX 侧收到的还是 TG 9，是 exportTG 在导出时改成 46001 的。桥自此双向全通。DMR 手台（TG 6）那路同理应通，待实测。

12 月 7 日 08:47 复查：xlxd、STFU、MB_XLX 三个进程都在，昨晚 00:47 还有 BM 到 XLX 的话务（4616901，TG 46001），看门狗自 12 月 5 日后没再触发过重启。

## 工作流程（BM→XLX）

BM 46001 上有人说话 → BM 主站 4602 经 ODMRT（54006）推给 STFU → STFU 转成 TLV（32103）交给 MB_XLX → MB_XLX 经 Homebrew（62030）发给 xlxd，选 G 模块（4007）→ xlxd 分发给 G 模块上所有人：DMR 手台、D-STAR（经 vvoc 转码）、YSF 都能听到。反向只是 MB_XLX 导出时 exportTG 把 TG 9（或 6）强制改成 46001 再经 STFU 送回 BM。

## 教训

1. **TGRewrite 改不了 TLV 转发的 TG。**MMDVM_Bridge 的 TGRewrite 只对它自己的 DMR Network 侧生效，TLV 来的流量原样透传。想改导出 TG，用 DVSwitch.ini 里的 `exportTG`。
2. **DMRGateway 的中继侧不做登录握手。**它只转发 DMRD 数据包，MMDVM_Bridge 等不到登录确认就永远连不上。别再把 DMRGateway 当中继插在 MMDVM_Bridge 前面。
3. **STFU 不能直通 xlxd。**STFU 只会说 TLV，xlxd 只认 MMDVM 协议，MB_XLX 是必须的翻译层。再精简只剩 BM 的 XLX Interlink 一条路，得从零向 4602 管理员申请，4602 上现是 0 个。
4. **反向没验过就等于没通。**TG 问题在 MB_GW 时代就存在，只因没人验过 XLX→BM，一直没发现。桥搭好要双向都掐一下。
5. **配置示例文件值得翻一遍。**`exportTG` 就在官方示例里写着，翻一遍示例比搭一个新组件快得多。
