<div align="center">

# UnlockLab

**小米 / 红米 Bootloader 一键解锁工具**

*One-Click Bootloader Unlock Tool for Xiaomi / Redmi Devices*

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)
[![MediaTek](https://img.shields.io/badge/MediaTek-11%20Models-orange?style=flat-square)](#supported-devices)
[![Qualcomm](https://img.shields.io/badge/Qualcomm-37%20Models-blue?style=flat-square)](#supported-devices)
[![Status](https://img.shields.io/badge/Status-Coming%20Soon-lightgrey?style=flat-square)](#download)
[![Website](https://img.shields.io/badge/Website-api.alibabanext.us.ci-8A2BE2?style=flat-square)](https://api.alibabanext.us.ci)

[官网 Website](https://api.alibabanext.us.ci) · [QQ 聊天群](https://qun.qq.com/universal-share/share?ac=1&authKey=j16Pe1qFUN%2Bi%2BdSt7M%2Bc0wcbbLX6h%2BwLxYA%2B3Ez%2FpqTb4o58YJjJ1AOZbeewYByE&busi_data=eyJncm91cENvZGUiOiI1Mjg4MDYyNjgiLCJ0b2tlbiI6IjY3ODNtU0wzQXBNR1lqWTdwZzVtL0t4TktiU1ZWVVY5b3B6SFBGNUtyODUxWU5aRkY5TkpWdFRxWFBSS0ZxdGQiLCJ1aW4iOiIzNjM3MTQ3NjAzIn0%3D&data=mnjvrIUpZZl-60CtsTPJGScgZ-5k73BuIoghyOUz19nJKJbZuIoxgk6p5yHmR3H2AtB2cCBQFxbius2lG73Pew&svctype=4&tempid=h5_group_info) · [免责声明 Disclaimer](#disclaimer)

</div>

---

## 项目介绍 · Introduction

UnlockLab 是面向小米与红米设备的 Bootloader 一键解锁工具，分别提供天玑（MediaTek）与骁龙（Qualcomm）两个版本。工具采用双机 OTG 协作流程，将关键操作拆分为目标机准备与主机执行两个阶段，尽量减少繁琐的手工命令；同时支持伪回锁，在符合条件的官方系统环境下，有机会在解锁后保留原有数据。

开始之前，请务必核对芯片平台、具体机型与系统版本，并完整阅读使用方法、风险提示及免责声明。

*UnlockLab is a one-click Bootloader unlock tool for Xiaomi and Redmi devices, available in MediaTek and Qualcomm editions. It uses a dual-device OTG workflow that splits the process into target-device preparation and host-device execution, minimizing manual commands. Pseudo-relock is supported, and under eligible official firmware, user data may be preserved after unlocking.*

*Before you begin, verify your chipset platform, exact model, and firmware version, and read the usage guide, risk warnings, and disclaimer in full.*

> [!IMPORTANT]
> 软件待重新发布，旧版已下架，暂时无法下载。发布后下载链接将同步更新至官网与本仓库。
>
> *A new release is on the way. The previous version has been taken offline and is temporarily unavailable for download. Download links will be updated here and on the official website upon release.*

---

## 功能特性 · Features

| 特性 Feature | 说明 Description |
| --- | --- |
| 一键解锁 One-Click Unlock | 双机 OTG 两步完成，无需电脑。*Two steps via dual-device OTG, no PC required.* |
| 一键回锁 / 切槽恢复 Relock & Slot Recovery | 支持回锁与槽位状态恢复。*Relock and slot-state recovery supported.* |
| 伪回锁 Pseudo-Relock | green / orange 模式，官方系统下有机会保数据。*Green / orange modes; data may be preserved on official firmware.* |
| 自动备份 Auto Backup | 操作前自动备份原厂 lk / ABL，便于必要时恢复。*Original lk / ABL is backed up automatically before flashing.* |
| 双平台覆盖 Dual Platform | 天玑 11 款、骁龙 37 款机型。*11 MediaTek models and 37 Qualcomm models.* |

---

<a id="download"></a>

## 下载 · Download

| 版本 Edition | 适用芯片 Chipset | 大小 Size | 状态 Status |
| --- | --- | --- | --- |
| **UnlockLab MediaTek**（天玑版） | 联发科天玑 MediaTek Dimensity | 约 58 MB | 待发布 Coming Soon |
| **UnlockLab Qualcomm**（骁龙版） | 高通骁龙 Qualcomm | 约 70 MB | 待发布 Coming Soon |

> [!WARNING]
> 请按芯片平台选择版本：天玑设备使用 MediaTek 版，骁龙设备使用 Qualcomm 版。版本或机型选择错误均可能导致设备无法正常启动，甚至变砖。
>
> 若设备中已安装旧版 UnlockLab，请先卸载旧版再安装新版；由于应用签名已经更换，旧版无法直接覆盖升级。安装后应用名为 **UnlockLab MT**（天玑版）/ **UnlockLab QC**（骁龙版）。
>
> *Choose the edition matching your chipset: MediaTek edition for Dimensity devices, Qualcomm edition for Qualcomm devices. A wrong edition or model may render the device unbootable. If an older UnlockLab is installed, uninstall it first — the signing key has changed, so in-place upgrade is not possible. Installed app names: **UnlockLab MT** / **UnlockLab QC**.*

### 两个版本的区别 · Edition Details

**UnlockLab MediaTek（天玑版）** — 专为天玑平台机型设计。工具会将解锁版 lk 写入非活动槽，并切换至该槽启动；整个过程不修改 GPT 分区表，也不刷写系统分区，操作路径相对清晰、可控。

- 一键解锁 / 一键回锁
- 伪回锁（green / orange 模式）
- 验证解锁、重置槽状态救砖

**UnlockLab Qualcomm（骁龙版）** — 专为骁龙平台机型设计。工具通过刷入补丁 ABL、补丁 GPT 与 boot 镜像触发解锁流程，并提供伪回锁支持；执行前会自动备份原厂 ABL，为后续恢复保留依据。

- 一键解锁与切槽恢复，减少手工刷写步骤
- 伪回锁
- 刷写前自动备份原厂 ABL，便于必要时恢复

---

<a id="supported-devices"></a>

## 支持机型 · Supported Devices

以下机型列表按芯片平台分别整理。请根据目标机的实际芯片平台与具体型号，选择对应版本与机型。

### 天玑版 MediaTek（11 款）

红米 K90 Max · 小米 17T Pro · 红米 K70 至尊版 · 红米 K80 至尊版 · 红米平板 K Pad · K Pad 2 · 红米 Turbo 5 Max · 红米 Turbo 4 · 红米 Turbo 5 · 红米 K60 至尊版 · 红米 K70E

### 骁龙版 Qualcomm（37 款）

红米 Turbo 3 · 小米 Civi 4 Pro · 小米平板 7 · 小米平板 7 Pro · 红米 Turbo 4 Pro · 小米 Civi 5 Pro · 小米平板 8 · 红米 K60 Pro · 红米 K70 · 小米 13 · 小米 13 Pro · 小米 13 Ultra · 小米平板 6S Pro · 小米 MIX Fold 3 · 红米 K70 Pro · 红米 K80 · 小米 14 · 小米 14 Pro · 小米 14 Ultra · 小米 MIX Flip · 小米 MIX Fold 4 · 红米 K80 Pro · 红米 K90 · 红米 K90 Ultra · 小米 15 · 小米 15 Pro · 小米 15 Ultra · 小米平板 8 Pro · 小米 MIX Flip 2 · 小米 17 · 小米 17 Pro · 小米 17 Pro Max · 小米 17 Ultra · 小米 17 Max · 红米 K90 Pro Max · 红米 K100 Pro Max · 红米 K100 Pro

---

## 使用方法 · How to Use

### 第一步 · 准备 Preparation

目标机电量保持在 60% 以上，并提前完整备份重要数据。另备一台支持 OTG 的安卓手机作为主机并安装 UnlockLab，准备 C 口转 A 口 OTG 线（不要使用 C 对 C 直连）。第一步在目标机上运行，需要 root 权限。

*Charge the target device above 60% and back up all important data. Prepare a second Android phone with OTG support as the host, install UnlockLab on it, and use a USB-C to USB-A OTG cable (not C-to-C). Step 1 runs on the target device and requires root.*

### 第二步 · 目标机操作 Target Device

在目标机上选对机型，点击「开始解锁（第一步）」。应用将自动备份原厂 lk / ABL，写入非活动槽并切槽重启进入 Fastboot。请记下日志中的「原活跃槽」信息。

*Select the correct model on the target device and tap "Start Unlock (Step 1)". The app backs up the original lk / ABL, writes to the inactive slot, switches slots, and reboots into Fastboot. Note the original active slot shown in the log.*

### 第三步 · 主机 OTG 执行 Host via OTG

严格按顺序连接：**主机先插 OTG → 目标机进入 Fastboot → 最后连接目标机**。在主机上点击「主机 Fastboot 解锁（第二步）」，按提示选择伪回锁模式与是否清除 data，完成后重启即完成解锁。

*Connect in this exact order: **host to OTG first → target into Fastboot → target connected last**. On the host, tap "Host Fastboot Unlock (Step 2)", choose the pseudo-relock mode and data-wipe option as prompted, then reboot to finish.*

---

## 保数据说明 · Data Preservation

| 情况 Scenario | 结果 Result |
| --- | --- |
| 不开伪回锁 No pseudo-relock | 必须清 data，不清将无限重启。*Data wipe required.* |
| 伪回锁 + green 模式（官方系统） | 系统仍显示已锁，可以保数据（非 100%，仍建议备份）。*Data may be preserved; backup still recommended.* |
| 伪回锁 + orange 模式（官改 / 第三方 ROM） | 仍需清 data。*Data wipe required.* |
| 已解锁后再切换伪回锁 | 必须清 data。*Data wipe required.* |

---

## 风险提示 · Risk Warnings

- 本工具为非官方渠道工具，操作存在变砖风险，仅供个人学习研究，并仅用于你自己合法拥有的设备。
- 解锁通常会清空全部数据，操作前务必备份照片、聊天记录等重要资料。
- 机型与固件版本必须完全匹配，写错 lk / ABL 可能直接黑砖，只能依靠 9008 / BROM 等方式救砖。
- 回锁仅支持同版本回锁且会清空数据，请勿轻易使用。
- 若设备无法进入 Fastboot，本工具无法处理，需要使用电脑救砖。

---

<a id="disclaimer"></a>

## 免责声明 · Disclaimer

使用前请阅读以下条款：

1. 本工具仅供个人学习研究，仅用于你自己合法拥有的设备。
2. 刷机 / 解锁有风险：可能导致设备变砖、数据丢失、失去保修。
3. 请务必确认机型与固件版本完全匹配（刷错机型 / 版本会直接黑砖）。
4. 操作前请备份重要数据。
5. 因使用本工具造成的任何直接或间接损失，作者不承担任何责任。
6. 来源与致谢：
   - 解锁工具制作者：零零大人
   - 解锁镜像来源：莫离然然
   - 工程 abl 来源：莫离然然

   以上文件版权归原作者所有，本工具仅做整合与适配，未用于任何商业用途。
   - 本工具遵守开源精神：完全免费分享，禁止倒卖、禁止付费解锁；
   - 转载或二改请保留原作者署名，并同样以免费方式公开。
7. 下载 / 使用本工具即表示你已阅读、理解并自愿承担全部风险。

*Please read the following terms before use:*

1. *This tool is for personal learning and research only, and only for devices you legally own.*
2. *Flashing / unlocking carries risks: the device may be bricked, data may be lost, and warranty may be voided.*
3. *Make sure the model and firmware version match exactly — flashing the wrong model or version will brick the device.*
4. *Back up important data before proceeding.*
5. *The author bears no responsibility for any direct or indirect loss caused by using this tool.*
6. *Credits: unlock tool by 零零大人; unlock images and engineering ABL by 莫离然然. Copyright of the above files belongs to their original authors; this tool only integrates and adapts them and is not used for any commercial purpose. This tool follows the open-source spirit: completely free to share, resale and paid unlocking are prohibited; redistribution or modification must retain the original authors' credits and remain free of charge.*
7. *By downloading or using this tool, you acknowledge that you have read, understood, and voluntarily accept all risks.*

---

<div align="center">

**官网 Official Website：https://api.alibabanext.us.ci**

本项目由零零制作 · 网站和GitHub为冬季搭建

</div>
