---
title: "新阿里云 VPS 维护全记录：YSF 反射器 DG-ID、collector 死锁与版本升级"
date: 2026-12-07T09:20:00+08:00
tags: [YSF, pYSFReflector, pYSFReflector3, collector3, DG-ID, 阿里云, VPS, 业余无线电, C4FM]
description: "新阿里云 VPS（139.196.236.224）上跑的 YSF 反射器 C4FM_BG4IAJ（46004）自 12 月 3 日接入以来的全部维护操作：DG-ID 锁 50、collector 两次卡死与死锁根因彻查、看门狗、反射器从 20240210 升到 20260414。这是第 37 篇。"
---

# 新阿里云 VPS 维护全记录：YSF 反射器 DG-ID、collector 死锁与版本升级

> 这台新阿里云 VPS（139.196.236.224，Debian 12）12 月 3 日接入，上面只跑一件事：YSF 反射器 C4FM_BG4IAJ（Id 46004，UDP 42000）。四天里攒了四件维护：BI4NAF 无语音、collector 两次卡死、死锁根因彻查、反射器版本升级。按时间顺序全记在这里。
>
> 机器：阿里云 VPS，主机名 iZuf6ek8m7qorlqhmtmz2rZ，内存 1.7G、盘 40G。Tailscale 未装，SSH 公网直连。

---

## 12 月 3 日：接入与首次体检

机器是现成拿来用的（uptime 331 天），不是新开的。SSH 直连通，muse-vps 密钥已加。

反射器本体健康：2026 年 8 月 1 日起跑，约 23 个网关在线，语音与 APRS 均通。仪表盘时间已改成本地（UTC+8），80 端口放开后外网能打开。

但体检出四件事：

### 1. BI4NAF 热点无语音：DG-ID 不一致

BI4NAF 的热点能连上反射器，但双向无语音。根因是网关在反射器上的 DG-ID 存量为 1，其他人都在 50——反射器只在同 DG-ID 内转发。

1 是 dgid.json 里存的上次值，手台默认 DG-ID 00 改不了它。当场拍板：7 台存 1 的台（BI4NAF、BG6HJO、BH1JSS、BH3HAO、BI9AYU、BH3HRH、BG3LTT）全部写进 home.db 锁死 50（`呼号:50:-1`，原文件已备份）。反射器 17:37 自动重载，BI4NAF 在线挪到 50 且锁定，当晚 17:40 已有通联，BH3HRH 18:28 用 FT-5D 在 50 上语音正常。

配置文件里的 default 50 只对新网关生效，锁死只能走 home.db。

### 2. collector 卡死：仪表盘数据停在 8 月 2 日

collector3.py 经 UDP 连反射器 JSON 口（127.0.0.1:42223）收数据写 SQLite（`/opt/pysfreflector/collector3.db`），仪表盘读这个库。当时 DB 已不更新、队列满 213504。重启 collector 恢复，队列归零、数据库恢复写入。

### 3. deny.db 拦后缀

deny.db 的规则拦 -RPT、-ND、-GW 后缀，当天 BG4IAJ-RPT 一分钟内被拦 5 次。动不动待定。

### 4. 日志 911MB 无轮转、ini 里 Contact 为空

`/var/log/mmdvm/YSFReflector.log` 911MB、无轮转。待定。

---

## 12 月 7 日 08:57：collector 第二次卡死

早上问：是不是 web 停了，仪表盘最后通联停在 12 月 5 日 17:08:35。

查实三点：

- web 没停（80 端口 302 正常）。
- 反射器本体正常（网关在线、日志在写，12 月 7 日 00:21 还有通联结束记录）。
- 是 **collector 进程活着，但自 12 月 5 日 17:08 起不再写 collector3.db**。

08:59 重启 collector 恢复，但**重启把 DB 重建了（143KB→36KB），仪表盘上 12 月 5 日之前的通联历史没了**——原始数据只在 911MB 的 YSFReflector.log 里。

---

## 12 月 7 日 09:02–09:10：彻查死锁

### 根因：全局锁死锁

collector3.py（840 行，上游 IK5XMK 作品，VERSION "testing15"）全部 22 处 DB 操作都是 `lock.acquire()` 后直接 `lock.release()`、无 try/finally。任何一次 DB 异常都会让锁永远不释放，此后所有 DB 操作卡在 `lock.acquire()`，进程活着但不再写库。systemd 的 Restart=always 只管进程退出、不管挂起。

实锤 bug：`update03_stream_in_table` 里 try/except 之后又无条件 `radio_id = record[0]`（记录为 None 时必抛 TypeError）；`update02` 也有同样的 `record[0]` 风险；字符串拼 SQL 遇引号同样会炸。

12 月 5 日 17:08:18 日志佐证：网关列表 + 通联批量处理中突然静默，无任何异常输出。

注：被卡进程已于 08:59 重启，无法再取线程栈，根因为代码审查 + 日志证据的强推断。

### DB 每次重启被删的根因

`create_connection` 启动时 `os.remove(db_file)` 删旧库重建（上游原设计）。这就是 12 月 3 日、12 月 7 日两次重启都丢历史的原因。

### 修复

1. 22 处锁全改 `with lock:`（异常也释放锁）。
2. 删 `update03` 冗余 `record[0]`。
3. `create_connection` 不再删旧库、建表改 CREATE TABLE/INDEX IF NOT EXISTS（重启不再丢历史）。

原文件备份 `/opt/pysfreflector/collector3.py.bak-20261207`。

验证：重启后 DB 保留并继续增长（36KB→45KB）、connected 回 47 台，三服务全 active。

### 看门狗

新增安全网：`/opt/pysfreflector/watchdog-collector.sh` + root crontab 每 5 分钟，DB 超过阈值不更新且 collector.service active 时重启它，动作记 `/var/log/collector-watchdog.log`。

阈值依据：网关列表约 6 分钟一刷，无话务也会写库。

### 看门狗放宽（09:14）

最初阈值 15 分钟。当场放宽：**白天阈值 60 分钟，22:00–09:00 跳过检查**。夜间几乎没人说话，另加 1 小时早上宽限，避免 08:00 健康但整夜无话务的库误触发重启。

---

## 12 月 7 日 09:18：反射器升级 20240210 → 20260414

跑的是 pYSFReflector3（IU5JAE 的 Python 实现），版本 20240210。上游最新是 **20260414**（2026 年 4 月 14/15 日提交）。

升级前备份 `/root/backup-ysf-20261207/`（opt 与 root 源码两份 tar.gz + 服务文件）。

改动只有两处：

- YSFReflector：datetime 弃用函数替换（`utcnow`/`utcfromtimestamp` → `timezone.utc`），版本号 20240210 → 20260414。
- ysfaprs.py：同类 6 行。

JSON 协议未变（stream_start、stream_end、linked 等消息格式原样），collector 不用动。**collector3.py 未动**——我打过补丁的版本保留，上游 dashboard 里的未打补丁版没用。

验证：重启后日志 `Starting pYSFReflector-20260414`，网关陆续重连（BH4BPK、BG5UBN、XLXNPP、BM2KVV、BI4IOW，均 DG-ID 50），collector JSON 客户端已连上，DB 24 台在更新，三服务全 active。

---

## 现状与遗留

- 反射器：pYSFReflector3 **20260414**，Id 46004，DG-ID 50 锁定 7 台。
- collector：已打死锁补丁 + 保留历史，DB 正常更新。
- 看门狗：白天 60 分钟阈值，22:00–09:00 不检查。
- ysf_bridge：连本地反射器（XLXNPP）与 YCS_A（49.232.24.178:42000，作 CNC4FM），正常。

待定四件：deny.db 三条后缀规则（拦 -RPT/-ND/-GW）动不动；语音 loop 具体表现（本地日志无实证，疑 YCS 桥或双链接台）；反射器日志 911MB 无轮转；这台 VPS 的用途与是否装 Tailscale。
