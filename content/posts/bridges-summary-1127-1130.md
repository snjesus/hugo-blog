---
title: "四天，四座桥：XLX516 G ↔ NRL 桥接总结（11.27–11.30）"
date: 2026-11-30T17:50:00+08:00
tags: [XLX, xlxd, vvoc, xombe, D-STAR, DMR, YSF, NRL, SVXReflector, 滔滔, 声码器, 业余无线电]
description: "2026 年 11 月 27 日到 30 日，四天时间把 XLX516 模块 G 与 NRL 组 1001 之间的四座桥搭起来、修通、再从野路子换成官方转码路：11 月 27 日四桥并立，28 日收窄拓扑修通 DMR↔NRL，30 日凌晨 D-STAR 双向闭环，上午虚拟声码器 vvoc 上线，下午桥身份改成 C42NRL、双向转码全部真机验证通过。这是第 32、33、34 篇的总收尾。"
---

# 四天，四座桥：XLX516 G ↔ NRL 桥接总结（11.27–11.30）

> 11 月 27 日晚，四座桥同时立起来；11 月 30 日晚 17:42，最后一项真机验证（D-STAR→DMR 反向）通过，整条线闭环。这篇是四天桥接工作的总收尾，不重复分篇的细节：11 月 28 日收尾见[第 32 篇](/posts/xlx-nrl-bridge-full-record/)，30 日凌晨 D-STAR 全程见[第 33 篇](/posts/dstar-nrl-bridge-full-record/)，30 日上午 vvoc 迁移见[第 34 篇](/posts/virtual-vocoder-vvoc/)。这里只写时间线、每次拍板、每个根因，和最后的状态。
>
> 机器：全部跑在国内阿里云 VPS（nrl-bd4two-site，101.132.21.119）。完整技术记录在本地 `~/workspace/vps-maintenance/xlx-g-nrl-bridge/FULL-RECORD.md`。

---

## 11 月 27 日晚：四座桥并立

21:17，四条桥全部连上并 active：xlx_bridge（D-STAR，DCS 30051）、dmr_bridge（DMR，ID 4602468，62030，TG 4007）、ysf_bridge（YSF，42000，DGID 16）、nrl_bridge（NRL 组 1001，127.0.0.1:60050）。中央枢纽是 SVXReflector（127.0.0.1:5300，TG 1，Opus），四条桥都挂在它上面。

当晚就暴露了第一个大问题：NRL 发话，D-STAR 电台能看到呼号、听不到语音。抓包证实是声码器不对——MBEVocoder 的 D-STAR AMBE（2400x1200）跟真机 DVSI 芯片不是一套东西，全零 PCM 编出来是错的。23:49，YSF 与 D-STAR 换成 xombe（x0rro/xombe v0.1.0），离线验证四项全过，MBEVocoder 摘除。23:34，DMR 换 MD380 固件声码器（QEMU ARM 跑 md380_helper 子进程）。

23:54，一次自然发生的 NRL 发话证实 NRL→D-STAR、NRL→YSF 转发链路在 xombe 下贯通，真机有没有声音未证实。

## 11 月 28 日：收窄拓扑，修通 DMR↔NRL

00:12，**DMR→NRL 无声**：XLX 发往 DMR 客户端的帧目的 TG 全写死 9（反射器设计），桥的接收过滤只认 TG 4007，全被静默丢弃。修复：过滤改成同时接受 TG 9。

00:40，**DMR→NRL 音量太轻**：AGC 把峰值小的帧当静音跳过，增益爬不上去，送到 NRL 只有 RMS 326。修复按 D 方案：阈值 0.01→0.002、attack 0.01→0.05，仿真 RMS 326→851。

00:49，**D-STAR→NRL 无声**：桥 DCS 呼号 BD4TWO 与 guo 电台 MYCALL 撞号，呼号过滤把 72 帧真语音静默丢弃。修复：删呼号过滤、只留 stream ID 比对。

00:05–14:13，**YSF 的 VW 之谜**：NRL→YSF 有信号但杂音断续，实锤是 YSF 帧 DT=3（VW）被桥静默丢弃（桥只处理 DN，DT=2）。最可能原因：AMS 自动模式选择开着，手动切 DN 会跳回 VW。

14:22，guo 拍板新拓扑：**NRL 只走 DMR 一路**（DMR 转 Opus 最稳）；**DMR 与 YSF 在 XLX 内部原生互通，不需要转码**；剩下研究 D-STAR 转 DMR。14:46 再拍板：移除 D-STAR 的语音转码工作（这步最难，不做了）——这个决定 30 日凌晨被推翻，D-STAR 最终还是通了。

14:30，**DMR↔NRL 双向语音通了**（guo 真机验），但有杂音。14:41 定位杂音根因：AGC 把电平抬起来后，本底噪声一起被放大到可闻。14:50 按 B+C 修：双向 maxGain 4→2.0、NRL→DMR 目标电平 0.3→0.2。

14:50，**NRL→YSF 没声音根因**：XLX 2.5.3 把 YSF 转发帧的 DT 从 2（DN）改成 3（VW）。diff 上游源码，三处 `setDT` 全被改过。guo 亲口放开“xlxd 你可以随便动”，`cysfprotocol.cpp` 三处改回 DT=2，重编重启。

14:57，**DMR 语音头哒哒声**：约 300 Hz、约 80ms 的电台 PTT 提示音，被桥原样传到 NRL。修在 BR4SN 侧：关提示音、核对 DMR ID。

15:52 收尾，第 32 篇上线。另有两件同机：BI4NAF 连不上（订阅 UID 错配，重连后上线）；FAS 遗留死配置 `fas-auth-rule` 仍在 EMQX 里，需 guo 从 Dashboard 删。

## 11 月 29 日晚：滔滔小桥（并行线，简记）

guo 要自己写的最小独立桥连滔滔到 NRL，不要 GHBridge 整服务跑着。滔滔→NRL 已通；NRL→滔滔轮流说话已通，根因链是 ApplyMic 布尔写反、首包 seq=200、mic_hold 10000→2000。音质差，已改逐帧 AGC 待复测。23:48 guo 叫停：小桥已停，GHBridge 已起顶替。小桥转正等双向稳定后。完整协议细节见 `~/workspace/vps-maintenance/ghbridge-taotao-analysis.md`。

## 11 月 30 日 00:02–03:27：D-STAR 全程（第 33 篇摘要）

00:17，DMR 换 xombe（guo 拍板，顺带通 DMR↔D-STAR）：xombe conformance 73/73 全过，dmr_bridge 改造为 xombe DMR 9 字节帧版，md380_helper 进程归零。00:24 guo 真机确认 NRL→YSF 通了，xombe DMR 编码由此间接验证通过。

00:28 起 D-STAR 双向只有信令、无音频。深查一整夜，走了四条弯路：

- **半双工保护太狠**：D-STAR 音频上 SVX 后被 dmr_bridge 捡去发往 DMR、又绕回 SVX，xlx_bridge 见 SVX 有人说话就把正进来的 D-STAR 帧全扔了。两轮修复：只拦新流 + BD4TWO-1/2 不再算 SVX 忙。
- **TG 9 空 PTT**：按 ID31 时热点同时发一份 DMR（TG 9），dmr_bridge 给 TG 9 发了空 TalkerStart，nrl_bridge 先跟它走，真正带声的 D-STAR 被晾在一边。修复：dmr_bridge 只转发本组 TG 4007。
- **xlxd 单工抢占**：62030 是 xlxd 自己的 MMDVM 口、不是独立 DMR 主站，每模块同时只许一个流，xlx_bridge 开流失败、5 秒语音全被静默丢弃。修复：绕开 xlxd，D-STAR 直注 dmr_bridge（UDP 62031）。
- **MYCALL 连字符（真根因）**：xlx_bridge 发 DCS 包时 MYCALL 填 `BD4TWO-3`，第 7 位 `-` 非法，xlxd 的 `IsValid()` 返回 false 静默丢包，没有任何日志。之前“两路流撞车”的判断是错的。修复：MYCALL 在第一个非法字符处截断为 `BD4TWO`。

03:15 双向通了，03:17–03:23 三轮清晰度优化（平滑 AGC + 瞬时顶限 30000 + dmr_bridge AGC 上限 2.0→6.0），削顶帧 5%→0、RMS 5433→4429。03:27 guo 确认“感觉很不错”，D-STAR↔NRL 双向 + 清晰度在野路子上闭环。

## 11 月 30 日 09:04–10:07：vvoc 上线，野路子退役（第 34 篇摘要）

03:27 闭环后，D-STAR 转码靠 xlx_bridge 直注 + REV 反向路 + SVX 绕路，中间挂着半双工守卫、injecting 标志、TG 9 过滤。09:04 guo 指示：深挖 xlxd 工作方式，软件声码器应做成虚拟硬件声码器。09:15 拍板放手大胆干。

研究证实 xlxd 转码接口就是极简 UDP 协议（ambed：控制面 10100，数据面每流一个端口，11 字节 AMBE 帧）。两次证伪：127.0.0.2 方案（xlxd 转码 socket 绑 0.0.0.0:10100 且无 SO_REUSEADDR，第二个进程绑不上 10100）；改启动地址方案（DCS/DMR/YSF/JSON 监听共用 argv[2]，任何单一 IP 都断一拨客户端）。09:45 guo 选补丁方案：xlxd 转码 socket 只绑 127.0.0.1，vvoc 绑 127.0.0.2:10100 扮 ambed，xlxd 的 ambed IP 改 127.0.0.2。

10:00–10:07 五步迁移全成：补丁→vvoc 构建→xlxd revert 重编（双槽/隔离/GetCodec/软件转码器空壳全删，YSF DT=2 修复保留）→dmr_bridge 精简（784→600 行，删注入 62031 与 REV 62032）→上线。10:00:03 真实流量：BR4SN 在 NRL 说话 7 秒，345 帧流过 vvoc（DMR→D-STAR），延迟中位数 0.3ms、最大 3.7ms，`ambed openstream timeout` 切后 0 次。xlx_bridge 退役，野路子随它一起消失。

## 11 月 30 日 11:20–17:47：桥身份与最终验证

**11:20–11:27，dmr_bridge 改 BR4SN**：连 XLX516 G 的 DMR 客户端从 ID 4602468（BD4TWU）改成 ID 460042（BR4SN），SVX 侧呼号 BD4TWO-1→BR4SN。SVXReflector 要先把 BR4SN 加进 [USERS] 白名单，不然拒登。改完两桥重新登录成功，active。

**11:30，DMR 进模块是流量驱动的**：仪表盘上 DMR 桥模块栏空白，查证是 xlxd 的客户端列表在无话音 55 秒后按 keepalive 超时摘掉它；11:30:08 NRL 一说话，桥发 DMR 帧，xlxd 立刻 link 到 G 模块。不是故障，等一句语音就正常。

**11:35–14:35，nrl_bridge 身份三改**：先改 BR4SN（NRL_CALLSIGN + NRL_DMRID 460042），结果 NRL→DMR 断流——nrl_bridge 与中继台真设备 BR4SN-1 同呼号同 DMR ID，nrllink 不把 BR4SN-1 的语音转发给“自己人”。12:11 改回 BD4TWO 应急。14:30 guo 拍板：也不能用他自己的 BD4TWO（他是 NRL 真实用户，同样会撞），改用合成呼号 c42nrl；14:35 发现小写 c42nrl 被 nrllink 拒收（`decode err callsign error`，255 次，桥根本没进组），改大写 **C42NRL** 后 0 报错、group reply 正常。14:37:43 guo 在 NRL 上说话，全程打通（dmr_bridge TalkerStart BD4TWO-3 → TX TG 4007，xlxd 在模块 G 开流）。教训：NRL 侧桥身份不能与组内任何真设备撞号，且呼号必须大写。

**17:42:50，D-STAR→DMR 反向打通**：vvoc stream 31 in=1 out=2，87 帧，延迟 0.2/0.4/5.5ms，丢包 0/87。至此 vvoc 双向全部真机验证通过。同晚 17:30 NRL→DMR、17:45 DMR→D-STAR（144 帧，0 丢包）也都通了。vvoc 0 报错，`ambed openstream timeout` 0 次。

## 最后的状态（2026-11-30 17:47）

| 服务 | 状态 | 说明 |
|---|---|---|
| xlxd（XLX516） | active | 补丁版：转码 socket 只绑 127.0.0.1；ambed IP 127.0.0.2；YSF DT=2 修复保留；上游单流/半双工 |
| vvoc | active | 虚拟声码器，127.0.0.2:10100，Go + cgo xombe；双向已真机验证 |
| svx-dmr-bridge | active | BR4SN（ID 460042），TG 4007 TS 2；xombe；AGC 上限 6.0 |
| svx-nrl-bridge | active | NRL 侧 C42NRL-200（组 1001），SVX 侧 BD4TWO-3 |
| svxreflector | active | Opus 枢纽，TG 1 |
| nrl-fmo-bridge | active | FMO ↔ NRL，未动 |
| 滔滔小桥 | 在跑 | 滔滔 ↔ NRL，待多轮聊天复测 |
| svx-xlx-bridge | **已退役** | vvoc 上线时 stop + disable |
| svx-ysf-bridge | inactive（11-28 停） | DMR↔YSF 走 XLX 原生 |

语音路径（最终版）：D-STAR↔DMR/YSF 在 xlxd 内部经 vvoc 转码；DMR↔YSF 模块内原生互通（同 AMBE+2）；DMR↔NRL 经 dmr_bridge（Opus↔AMBE+2，PCM 中转）→ SVX → nrl_bridge；NRL 只走 DMR 一路。

已真机验证通过：DMR↔NRL 双向、NRL→YSF、D-STAR↔NRL 双向 + 清晰度、DMR→D-STAR、D-STAR→DMR 反向、NRL→DMR（C42NRL 身份后）。

## 教训（四天攒下的）

- **文件级验证全过不等于前提对。**声码器离线验证全过、真机听不到；黑块修复版也一样。声音类问题只认真机验收。
- **单帧重复解码测不出声音。**预测型编码（AMBE）的单帧重复是假象，只认连续帧离线解码。
- **62030 是 xlxd 自己的 MMDVM 口，不是独立 DMR 主站。**每模块单流抢占，走它中转先天无解。
- **口头确认不等于实际状态。**DN/AMS、DMR ID 这类状态以抓包和日志为准，问过一次就别反复追问。
- **电平正常化后，原本听不见的东西会被听见。**AGC 把音量抬起来后，杂音和哒哒声一起浮出来——它们不是新问题，是旧问题第一次被听见。
- **上游改动要 diff。**XLX 2.5.3 把 YSF 的 DT 从 2 改成 3，是上游源码里的三行改动，不看 diff 永远想不到。
- **先证伪，再动手。**127.0.0.2 与改启动地址两条路都是看着合理、源码一查就死，各花不到半小时，没写一行生产代码。
- **xlxd 的 keepalive 会自己骗自己。**PING 被自己的通配符 socket 回环收回，30 秒超时永不触发。看到“转码器在线”先问：它真的回过 PONG 吗？
- **桥身份不能与组内真设备撞号。**NRL 侧呼号与 DMR ID 都不能撞，且呼号必须大写、符合业余格式。
- **重启 xlxd 必须同时重启 xlx_bridge**（它的 DCS 客户端无重连）；动枢纽服务后要连带检查各桥连接。
- **这套 env 解析器不认行内注释。**注释永远写单独一行，否则 ParseFloat 报错、服务 crash-loop。

完整技术记录在本地 `~/workspace/vps-maintenance/xlx-g-nrl-bridge/`：全程记录 `FULL-RECORD.md`、拓扑 `TOPOLOGY.md`、vvoc 研究 `xlxd-transcoder-research.md`；vvoc 源码备份 `~/workspace/vvoc-build/`。
