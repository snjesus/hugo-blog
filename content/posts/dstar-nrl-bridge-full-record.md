---
title: "D-STAR 接入 NRL 全记录：从双向无声到清晰通话"
date: 2026-11-30T03:30:00+08:00
tags: [XLX, DMR, D-STAR, NRL, 桥, SvxReflector, xlxd, AMBE, xombe, 业余无线电]
description: "2026 年 11 月 30 日凌晨三小时，把 D-STAR 接进 NRL：半双工拦流、TG 9 空 PTT、全零帧、xlxd 单工抢占、直注 dmr_bridge、REV 反向路、白噪声反向还原、xlxd 双槽改造，最后钉死真根因——MYCALL 里的一个连字符让 xlxd 静默丢包。双向通了之后又做了三轮清晰度优化，削顶帧从 5% 降到 0。这是第 32 篇的续集。"
---

# D-STAR 接入 NRL 全记录：从双向无声到清晰通话

> 11 月 28 日下午收尾时，D-STAR 的转码工作已经被拿掉，xlx_bridge 停着。11 月 30 日凌晨，guo 拍板换掉 MD380 声码器、顺带把 DMR↔D-STAR 打通，这条线重新开工。到 03:27，双向通了，清晰度也验收通过。这篇是[第 32 篇](/posts/xlx-nrl-bridge-full-record/)的续集，只写 11 月 30 日凌晨 00:28 到 03:27 这三个小时，11 月 28 日之前的事不重复。
>
> 相关背景：NRL 只走 DMR 一路、DMR↔YSF 在 XLX 内部原生互通、XLX 2.5.3 把 YSF 的 DN 改成 VW、DMR 语音头的 300 Hz 提示音，都在第 32 篇。

---

## 先换声码器：DMR 从 MD380 固件换成 xombe

00:02，guo 拍板：换掉 MD380，顺带解决 DMR↔D-STAR 不通。xombe（x0rro/xombe，2026-11-12 才建库）本地 conformance 测试 73/73 全过。xlx_bridge 与 ysf_bridge 在 11 月 27 日就已经换了 xombe，只有 dmr_bridge 还在用 MD380 固件——跑 QEMU ARM 子进程 md380_helper，笨重。

改造是把 `vocoder_wrapper.cpp` 按 xlx/ysf 的版式重写为 xombe DMR 9 字节帧版，`NewVocoder` 只用 xombe，接口加 `Flush()`，停话时先刷 3 帧尾音再发 stop sentinel 防断尾。单元测试全过：DMR 静音帧 `99caa0700550352a6b`、1000Hz 正弦往返峰值约 10000。00:17 上线，日志 `[Vocoder] Using xombe vocoder`，md380_helper 进程归零，QEMU 子进程彻底没了。旧二进制与旧源码备份在 `/opt/svx-bridges/bak-20261130-xombe-dmr/`。

00:24，guo 真机确认：NRL→YSF 通了，没问题。他的逻辑值得记下来：NRL→YSF 要经过 dmr_bridge 的 xombe 编码（NRL→svxreflector→dmr_bridge xombe 编 AMBE+2→DMR→XLX 内原生互通→YSF），YSF 通了就说明 xombe 的 DMR 编码没问题。DMR 这一腿由此间接验证通过。

但 D-STAR 还是老样子：NRL 有起麦但没话音，从 NRL 发 D-STAR 也是有动作但没话音。双向都只有信令，没有音频。

## 半双工保护太狠：两轮修

先排除了最容易怀疑的点。DCS 包的 AMBE 在字节 46:55 是对的，抓到的原始 100 字节包头尾都对；xombe 的 D-STAR 解码也没问题，88 帧真机 AMBE 离线解出清晰语音，峰值到 7574。这里有个教训：**单帧重复解码测不出声音**，那是预测型编码的假象，之前拿单帧测出近静音就怀疑解码器，是错的。

根因是半双工保护太狠。D-STAR 音频经 xlx_bridge 上 SVX 后，被 dmr_bridge（BD4TWO-1）捡去发往 DMR、又绕回 SVX，xlx_bridge 见 SVX 有人说话就把正进来的 D-STAR 帧全扔了。guo 第一次按 ID31 通了（当时 SVX 静），第二次没通（BD4TWO-1 同时在 SVX 上）。

00:48 第一修：半双工只拦新流，已在转发的流不再因 SVX 中途有人说话而被掐断。00:50 复测仍不通：新流 0A98 一到就被 "Ignoring new stream (SVX busy)" 扔了——BD4TWO-1 在 SVX 上从 00:50:22 说到 00:50:25，正好盖住 guo 按 ID31 的时间。只改“在途流不掐”不够，新流仍被回环的 DMR 桥挡住。

00:52 第二修：BD4TWO-1（dmr_bridge）与 BD4TWO-2（ysf_bridge）在 SVX 上的 TalkerStart/Stop 不再置 svxTalking，不再算“SVX 忙”、不再拦 D-STAR 新流；它们的音频仍照常发往 D-STAR。只有 NRL 侧（BD4TWO-3 与真人呼号）才算 SVX 忙。

## TG 9 的空 PTT 与全零帧

00:53 复测仍不通，查证属正常让路：BR4SN 正在 NRL 上说话，guo 按 ID31 的流 F830 撞上被半双工拦下，属对的。

00:54 再测，流 8678 已被接受，但 NRL 仍没声。新根因：按 ID31 时热点同时发了一份 DMR（guo 的 DMR ID 4601256、TG 9，流号 86780000 与 D-STAR 流 8678 同源），dmr_bridge 给 TG 9 发了空 TalkerStart（BD4TWO-1，比 D-STAR 早约 3ms），nrl_bridge 先跟 BD4TWO-1 走；BD4TWO-1 只有 PTT 没音频（TG 9 不是 dmr_bridge 配置的 TG 4007），真正带声的 BD4TWO 被晾在一边。00:58 小修：dmr_bridge 只转发本组 TG 4007 的呼叫，非本组 TG 不再发 TalkerStart。

00:59 复测只通第一句约 1 秒。三流 CCEE、04E0、A28A 都被接受，只有第一流出了声；随后桥被 BD4TWU 的全零 AMBE 帧淹了（895A/083F/C2B5 等短流），在 SVX 上造成 TalkerStart/Stop 狂闪，把后几句掐断。全零帧不是真语音（真 D-STAR 静音帧是 `9E 8D 32 88…`）。01:01 加了全零帧过滤，01:03 guo 报“这回没一点声了”——过滤把路堵死，当场撤掉。**全零帧过滤这条修法作废，不要再用。**

## 统一走 DMR 桥，再改参数域直转

01:05，guo 拍板换思路：D-STAR/DMR/YSF 互转后统一交给已通的 dmr_bridge 与 NRL 交换语音。XLX 本身不转码——G 模块里 DMR/YSF/D-STAR 是三条独立协议通道，XLX 只分发；DMR↔YSF 能原生互通只因同为 AMBE+2、无需转码；D-STAR 的 AMBE 与 AMBE+2 声码器不同，必须靠桥里的 xombe 转码。

01:11 统一版上线：xlx_bridge 不再直接发 Opus 到 SVX，D-STAR AMBE→PCM→xombe 编 DMR AMBE+2→发 DMR 主站 127.0.0.1:62030（TG 4007 TS 2，DMR ID 4602469）。01:12 复测仍没声：dmr_bridge 只收到热点那份 TG 9，没收到 xlx_bridge 的 TG 4007 帧。

01:14，guo 拍板：D-STAR 别绕 PCM，直接 AMBE→AMBE+2。01:17 直转版上线：xlx_bridge 改用 xombe_xc 参数域直转（XOMBE_DSTAR→DMR，零延迟、无 PCM、无尾帧），D-STAR AMBE 直出 DMR AMBE+2 发 DMR 主站。离线验过 3 帧真机 ID31 帧→3 帧有效 DMR AMBE+2。01:18 复测仍没声，guo 令往深了查。

## 深查：62030 是 xlxd 自己的 MMDVM 口

01:41，根因钉死。转码本身没问题——88 帧真机 ID31 帧经 xombe_xc 转 DMR 再解回，峰值 8471/RMS 952，语音完整保留。

**根因是 xlxd 单工抢占：62030 不是独立 DMR 主站，是 xlxd 自己的 MMDVM 端口，每个模块同时只许一个流。**guo 一按 ID31，热点自己的 D-STAR 流和 TG 9 交叉流立刻占住 G 模块，xlx_bridge（在 xlxd 里登记为 BG3KKY，因 4602469 在 DMR ID 库属 BG3KKY）晚约 1ms 到，开流失败，5 秒语音全被静默丢弃——00:59“第一句通 1 秒”是 xlx_bridge 那次抢赢了开流，属竞态。走 xlxd 这条路先天无解。

**修复：绕开 xlxd，D-STAR 直注 dmr_bridge。**xlx_bridge 不再连 DMR 主站，D-STAR AMBE 经 xombe_xc 直转 AMBE+2 后经 UDP 直发 dmr_bridge 127.0.0.1:62031（包格式 type 1=START、2=单帧 9 字节、3=STOP），dmr_bridge 新写的 inject.go 接注入，走与 DMR 语音同一条 AMBE→PCM→Opus 路上 SVX/NRL，注入期间丢弃 DMR 语音帧防 TG 9 混入。离线冒烟已通：88 帧真机帧注入→dmr_bridge `[INJ] TX start`→1.76 秒后 TX stop，nrl_bridge 收到 TalkerStart BD4TWO-1 及 Talker stop，整链已证，只差真机语音。

01:44，guo 报两新问题。① 31 掐台热点没反应——查证流 BA95 其实到了，是半双工/防回声拦的：他按 31 时 FMO（BD4TWO-3）还在 SVX 上说话，松开后 3 秒内按又被防回声拦；不是热点坏，等 NRL 安静再等 3 秒再按即可。② FMO 说话、31 有信号没语音——DCS 确实发了（流 9083），但 NRL 音频太轻（Opus 解后峰值 360/143/937，AGC 目标 9830），旧 AGC 瓶颈：maxGain 4.0、attack 0.01 且每次 TalkerStart 重置为 1.0，5 秒才爬到 2.7 倍，最轻的帧直接跳过不增益。01:49 已修：SVX→XLX 音频路加逐帧峰值归一（目标 10000、上限 8 倍）。

## 环路：D-STAR 回声

01:56，guo 问跑这么多桥会不会成环。查后确认**真环路 × 1：D-STAR 回声**——D-STAR 直注到 dmr_bridge 发上 SVX 后，xlx_bridge 又把 BD4TWO-1 的音频发回 DCS（00:52 只改了不置 svxTalking，没拦音频转发）；XLX 不回发给发送者、热点半双工，环到电台就断，表现是回声而非死循环。其他都不是环（FMO/滔滔桥不把刚收到的音频发回，DMR 与 D-STAR 在 XLX 内部不互通）。

01:59 已修：xlx_bridge 加 injecting 标志，直注时 SVX 上 BD4TWO-1 的声音不发 DCS（日志 `Skipping DCS TX for BD4TWO-1`），DMR 真人说话时照常发。

## REV 路：把解法逆向搞

02:01，guo 确认 D-STAR→NRL 已通。NRL→D-STAR 仍没声：峰值 487→3728、160→1384、82→920，8 倍上限不够。02:03 上限提到 50 倍，加静音门（峰值 < 50 的帧不放大，防底噪成嘶嘶声）。

02:04，guo 指思路不对，要把 D-STAR→NRL 的解法逆向搞：D-STAR→NRL 能通是因为 xlx_bridge 绕开 SVX 直注 dmr_bridge，反过来 NRL→D-STAR 也该绕开 xlx_bridge 的 SVX 客户端。

02:13 反向版（REV）上线：dmr_bridge 收到 NRL 的 Opus 解成 PCM 后直发 xlx_bridge 的 UDP 62032 口（只转 BD4TWO-3 的，防回声已证），xlx_bridge 收了直接编 D-STAR 发 DCS，旧的 SVX 客户端收音频路已删。离线冒烟通：50 帧 440Hz 正弦 PCM（峰值 8000）走通 DCS TX。

02:15，guo 让查日志：REV 路机械上全通，但 PCM 峰值只有 83–112——dmr_bridge 发过来的 PCM 本来就这么轻（它自己的 AGC 只推 2 倍），REV 路又没再推。02:17 修：REV 路 PCM 编 D-STAR 之前加 NormalizePeak（目标 10000、上限 50 倍、静音门 50），预期 83→约 4150、112→约 5600。

02:18，guo 报 NRL→D-STAR 只有很小的白噪声：峰值已推到 10000、DCS 发满 9 秒，但 31 上只有白噪声——问题不在音量，在 D-STAR 编码或 PCM 格式。

## 白噪声：反向还原与流撞车假说

02:22，guo 指反向还原：拿 31 发出来的 AMBE 当标准答案。02:23 抓包部署：`/tmp/dstar_ref.amb`（31 发出的 AMBE 基准）与 `/tmp/rev_capture.pcm`（REV 路喂给编码器的 PCM）。已排除采样率（两边都是 8kHz/160 采样）、编码器本身（单元测试全过）、xombe 参数顺序、DCS 发包结构。

02:38 比对完成。基准 PCM 是真语音（峰值 16564），REV PCM 也是真语音（峰值 15937、0 帧静音），xombe 编码器往返误差仅 10–26%、语音完整。包级证据：xlx_bridge 的 E268 流（349 语音帧）到了 xlxd，但 xlxd 转发给热点的是 C466 流——全部 912 包 AMBE 全零；机制是 NRL 音频一到，dmr_bridge 同时经 DMR 发给 xlxd（BD4TWU）又经 REV 发给 xlx_bridge，xlx_bridge 再经 DCS 发给 xlxd（BD4TWO-3），两路同时撞上模块 G 的单流规则，xlxd 把 DMR 那路以全零 AMBE 占位发给 DCS 侧，DCS 语音流没到热点，31 解全零帧出很小的白噪声。

当时认定的修法是方案一：改 xlxd 转发（DCS 流给 DCS 客户端、DMR 流给 DMR/YSF 客户端，各走各的）。02:41 guo 拍板要根治、方案一。02:54 方案一部署上线：只加转发门不够，还得把模块流按声码器拆成两条（DMR 流抢赢占住模块 G 约 10 秒，DCS 流开都开不了；只加门的话热点拿到静音照样没声）。改动：每模块两条流槽（偶数 AMBE 即 D-STAR、奇数 AMBE+2 即 DMR/YSF）+ 按声码器家族隔离转发；保住 D-STAR→NRL（DCS→DCS 未动）、DMR↔YSF（同家族同槽）、防环、YSF DT=2 修复；全量重编，新二进制 md5 `0185cccd…`，xlxd 重启干净，模块 G 三节点都在，三个桥仍 active。回退在 `/root/xlxd-backup-20261130-fwd/`。

## 真根因：MYCALL 里的连字符

02:57，guo 报两边都不通了。查证是 xlxd 重启后 xlx_bridge 的 DCS 连接断了且无重连，02:58 重启 svx-xlx-bridge 后 DCS 重连成功。教训：以后重启 xlxd 必须同时重启 xlx_bridge。

03:00，guo 报还是两边都不通。dmr_bridge 的 SVX 连接也断了，03:01 重启恢复。但 02:59:56 那次 NRL 测试，xlx_bridge 明明发了 DCS TX（流 4CF0），xlxd 日志里仍无 BD4TWO 的开流记录。

**03:11，根因钉死：不是流撞车，是 MYCALL 里的连字符。**xlx_bridge 发 DCS 包时 MYCALL 是 `BD4TWO-3`，第 7 位 `-` 不是 D-STAR 呼号合法字符，xlxd 的 `CCallsign::IsValid()` 返回 false，`IsValidDvPacket` 把包静默丢掉——无日志无报错，流永远开不了。隔离实测（无 DMR 流量、只发 REV 包）DCS 流仍不开，证明之前“两路流撞车”的判断是错的，DCS 流从一开始就没开过，01:44 那次 31 上“有信号没语音”是 DMR 流的全零占位帧。

**已修**：`dcs_client.go` 的 SetTXOrigin 把 MYCALL 在首个非法字符处截断（`BD4TWO-3` → `BD4TWO`，慢数据仍显示完整 `Via BD4TWO-3`）；xlxd 的双槽 + 转发隔离保留（不是病因，且 DCS 流能开后两路共存还得靠它）。离线验证：xlxd 日志首次出现 `Opening stream on module G for client BD4TWO O with sid 61070`。

这是整晚藏得最深的一个 bug：一个连字符，让 xlxd 丢包连个日志都不留。以后遇到“xlxd 转发全零帧”，先查包合法性（MYCALL、RPT、YOUR 是否合法），再查流占用。

## 清晰度：三轮优化

03:15，guo 报双向通了有语音，非常好，问清晰度还能不能再调。03:17 平滑增益部署：REV 路每帧独立归一改成平滑 AGC（增益持久化、上推每帧 10% 约 200ms 到满、下收每帧 30%，静音不推、近静音帧只给一半增益防字间嘶嘶声）；此前帧间跳变、抽吸感的根因是每 20ms 各推各的、安静帧 50 倍把底噪放大。

03:20，guo 报比改之前好很多，问能不能再进一步优化。03:23 再优化两处：分析发现 5% 的帧削顶（峰值顶到 32768，大音节来时增益还停在高位）+ 输入太轻（dmr_bridge 的 AGC 上限 2.0 把 REV PCM 压在约 200，xlx 得推 50 倍）。已修：① xlx_bridge 平滑 AGC 加瞬时顶限（峰值×增益超 30000 就地降增益并拉下保存值，治削顶毛刺）；② dmr_bridge 的 AGC 上限 2.0→6.0（REV PCM 约 200→约 600，xlx 只需约 16 倍，底噪更小；DMR 方向也受益）。一次失误：env 值同行写注释导致 ParseFloat 报错、dmr_bridge crash-loop 约 4 次，已修（注释挪单独一行），03:23:14 重启后 30 秒 0 报错。

03:25–03:27，guo 两边都测了，查日志核对：NRL→D-STAR 两次，xlxd 里 BD4TWO 的 DCS 流都开了；D-STAR→NRL 两次，直注都到了 dmr_bridge。音频数据：471 帧，峰值 30000（顶限在工作）、**削顶帧 0（此前 5%）**、中位峰值 8396、RMS 4429.7（此前 5433.9，底噪更小）。**guo 03:27 确认：感觉很不错。D-STAR↔NRL 双向 + 清晰度至此闭环。**

## 收尾状态（2026-11-30 03:27）

| 服务 | 状态 | 说明 |
|---|---|---|
| svx-dmr-bridge | active | xombe 声码器；TG 4007 过滤；UDP 62031 注入监听；REV 62032 发送；AGC 上限 6.0 |
| svx-xlx-bridge | active | xombe_xc 直转；UDP 直注 62031；REV 监听 62032（平滑 AGC + 瞬时顶限）；MYCALL 截断；injecting 环路守卫 |
| svx-nrl-bridge | active | NRL 1001 ↔ SVX TG 1 |
| svxreflector（GeuReflector） | active | OPUS 枢纽，TCP+UDP 5300，TG 1 |
| xlxd（XLX516） | active | 双槽版（md5 `0185cccd…`）：每模块两条流槽 + 转发按声码器家族隔离；YSF DT=2 修复保留 |
| svx-ysf-bridge | inactive（2026-11-28 14:51 手动停） | DMR↔YSF 走 XLX 原生，不走它 |
| nrl-fmo-bridge / ghbridge | active | FMO 与滔滔链路，未动 |

已真机验证通过：DMR↔NRL 双向（11-28）、NRL→YSF（11-30 00:24）、D-STAR→NRL（02:01）、NRL→D-STAR（03:15，03:25 两次复测）、D-STAR↔NRL 清晰度（03:27）。

仍未验证（等真机，不催）：DMR↔YSF 直连、YSF→NRL 经 DMR 桥、DMR 侧杂音复测（AGC 上限 2.0→6.0 后，确认 11-28 的杂音没有回来）、BR4SN 修完提示音与 DMR ID 后的哒哒声复测。

## 教训

这三个小时反复验证的几条，写下来免得以后再踩：

- **单帧重复解码测不出声音。**预测型编码的单帧重复是假象，只认连续帧离线解码。
- **62030 是 xlxd 自己的 MMDVM 口，不是独立 DMR 主站。**每模块单流抢占，走它中转先天无解；绕开它直注才是正路。
- **xlxd 转发全零帧时，先查包合法性，再查流占用。**MYCALL 里的连字符让 xlxd 静默丢包，连日志都没有——这是整晚藏得最深的一个 bug。
- **被推翻的判断要留档。**“两路流撞车是白噪声根因”已被证伪；双槽改动本身没有白做——它解决的是 DCS 流能开之后两路共存的问题，但它不是白噪声的病因。
- **半双工/防回声拦流是正常让路。**复测要等 NRL 安静 + 3 秒再按 31，不要一拦就当故障。
- **电平正常化后，原本听不见的东西会被听见。**AGC 把音量抬起来后，杂音和哒哒声一起浮出来——它们不是新问题，是旧问题第一次被听见。
- **重启 xlxd 必须同时重启 xlx_bridge**（它的 DCS 客户端无重连）；dmr_bridge 的 SVX 连接也可能跟着断，动枢纽服务后要连带检查各桥连接。
- **这套 env 解析器不认行内注释。**注释永远写单独一行，否则 ParseFloat 读整串报错、服务 crash-loop。

完整技术记录（含 11-28 全程、备份与回退清单）在本地 `~/workspace/vps-maintenance/xlx-g-nrl-bridge/FULL-RECORD.md`，拓扑图在同目录 `TOPOLOGY.md`。
