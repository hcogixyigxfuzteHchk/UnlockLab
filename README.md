# UnlockLab

小米 / 红米手机 Bootloader 一键解锁工具。双机 OTG 两步完成，支持伪回锁，官方系统下有机会保数据解锁。

官网：https://alibabanext.us.ci

| 版本 | 适用芯片 | 下载 |
| --- | --- | --- |
| UnlockLab MediaTek（天玑版，约 58 MB） | 联发科天玑 | [Releases 下载](https://github.com/hcogixyigxfuzteHchk/UnlockLab/releases/latest) |
| UnlockLab Snapdragon（骁龙版，约 69 MB） | 高通骁龙 | [Releases 下载](https://github.com/hcogixyigxfuzteHchk/UnlockLab/releases/latest) |

> 按芯片选版本，选错版本、选错机型都有变砖风险。装过旧版的，先卸载旧版再装（签名已更换，不能覆盖安装）。

<p>
<img src="https://alibabanext.us.ci/icon-mediatek.png" width="120" alt="UnlockLab MediaTek 图标">
<img src="https://alibabanext.us.ci/icon-snapdragon.png" width="120" alt="UnlockLab Snapdragon 图标">
</p>

## 两个版本的区别

### UnlockLab MediaTek（天玑版）

适用于天玑机型。把解锁版 lk 写进非活动槽并切槽开机，不改 GPT、不刷系统。

- 一键解锁 / 一键回锁
- 伪回锁（green / orange 模式）
- 验证解锁、重置槽状态救砖

支持机型：红米 K60 至尊版、K70E、K70 至尊版、K80 至尊版、Turbo 4、Turbo 5、Turbo 5 Max、红米平板 K Pad、K Pad 2、小米 17T Pro。

### UnlockLab Snapdragon（骁龙版）

适用于骁龙机型。刷入补丁 ABL + 补丁 GPT + boot 镜像触发解锁，带伪回锁。

- 一键解锁 / 切槽恢复
- 伪回锁
- 刷前自动备份 ABL

支持机型：小米 13 / 13 Pro / 13 Ultra、14 / 14 Pro / 14 Ultra、15 / 15 Pro / 15 Ultra、Civi 4 Pro / 5 Pro、红米 K60 Pro、K70 / K70 Pro、K80 / K80 Pro、K90 / K90 Ultra、Turbo 3 / Turbo 4 Pro、MIX Flip / Flip 2、MIX Fold 3 / 4、小米平板 6S Pro、7 / 7 Pro、8 / 8 Pro。

## 使用方法

1. **准备**：目标机电量 60% 以上，先备份数据。另备一台支持 OTG 的安卓手机作主机并装好 UnlockLab，准备 C 口转 A 口 OTG 线（不要 C 对 C 直连）。第一步在目标机上运行，需要 root。
2. **第一步 · 目标机**：选对机型，点「开始解锁（第一步）」。App 自动备份原厂 lk / ABL，写入非活动槽并切槽重启进 Fastboot。记下日志里的「原活跃槽」。
3. **第二步 · 主机 OTG**：连接顺序：主机先插 OTG → 目标机进 Fastboot → 最后插目标机。点「主机 Fastboot 解锁（第二步）」，按提示选伪回锁模式、是否清 data，重启完成。

## 保数据还是清数据

| 情况 | 结果 |
| --- | --- |
| 不开伪回锁 | 必须清 data，不清无限重启 |
| 伪回锁 + green 模式（官方系统） | 系统仍显示已锁，可以保数据（非 100%，仍建议备份） |
| 伪回锁 + orange 模式（官改 / 第三方 ROM） | 仍需清 data |
| 已解锁后再切换伪回锁 | 必须清 data |

## 风险提示

- 非官方渠道工具，操作有变砖风险，仅用于自己合法拥有的设备，个人学习研究。
- 解锁通常会清空全部数据，操作前务必备份照片、聊天记录等重要资料。
- 机型必须选对，写错 lk / ABL 可能变砖，只能靠 9008 / BROM 救砖。
- 回锁只支持同版本回锁，会清空数据，不要轻易使用。
- 进不了 Fastboot 时本工具救不了，需要电脑救砖。

## 校验

v1.0.0 两个 APK 的 SHA-256：

```
53879679ff60f6fcd83678a66bff2c6488c8db9e39e96774a6817272e04a8b6d  UnlockLab-MediaTek.apk
a1cc4bd4483f5e82dcec394f79479fcdfadec12e7709e66aa2e4d0e50bd58a7d  UnlockLab-Snapdragon.apk
```
