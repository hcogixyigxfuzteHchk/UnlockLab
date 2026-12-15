<div align="center">

# UnlockLab

**One-Click Bootloader Unlock Tool for Xiaomi / Redmi Devices**

[中文](README.md) | **English**

![Platform](https://img.shields.io/badge/Platform-Android-3DDC84?style=flat-square&logo=android&logoColor=white)
[![MediaTek models](https://img.shields.io/badge/MediaTek-11%20Models-orange?style=flat-square)](#supported-devices)
[![Qualcomm models](https://img.shields.io/badge/Qualcomm-37%20Models-blue?style=flat-square)](#supported-devices)
[![Status](https://img.shields.io/badge/Status-Coming%20Soon-lightgrey?style=flat-square)](#download)
[![Website](https://img.shields.io/badge/Website-api.alibabanext.us.ci-8A2BE2?style=flat-square)](https://api.alibabanext.us.ci)

[Website](https://api.alibabanext.us.ci) · [QQ Group](https://qun.qq.com/universal-share/share?ac=1&authKey=j16Pe1qFUN%2Bi%2BdSt7M%2Bc0wcbbLX6h%2BwLxYA%2B3Ez%2FpqTb4o58YJjJ1AOZbeewYByE&busi_data=eyJncm91cENvZGUiOiI1Mjg4MDYyNjgiLCJ0b2tlbiI6IjY3ODNtU0wzQXBNR1lqWTdwZzVtL0t4TktiU1ZWVVY5b3B6SFBGNUtyODUxWU5aRkY5TkpWdFRxWFBSS0ZxdGQiLCJ1aW4iOiIzNjM3MTQ3NjAzIn0%3D&data=mnjvrIUpZZl-60CtsTPJGScgZ-5k73BuIoghyOUz19nJKJbZuIoxgk6p5yHmR3H2AtB2cCBQFxbius2lG73Pew&svctype=4&tempid=h5_group_info) · [Disclaimer](#disclaimer)

</div>

---

## Introduction

UnlockLab is a one-click Bootloader unlock tool for Xiaomi and Redmi devices, available in MediaTek and Qualcomm editions. It uses a dual-device OTG workflow that splits the process into target-device preparation and host-device execution, minimizing manual commands. Pseudo-relock is supported, and under eligible official firmware, user data may be preserved after unlocking.

Before you begin, verify your chipset platform, exact model, and firmware version, and read the usage guide, risk warnings, and disclaimer in full.

> [!IMPORTANT]
> A new release is on the way. The previous version has been taken offline and is temporarily unavailable for download. Download links will be updated here and on the official website upon release.

---

## Features

| Feature | Description |
| --- | --- |
| One-Click Unlock | Two steps via dual-device OTG, no PC required. |
| Relock & Slot Recovery | Relock and slot-state recovery supported. |
| Pseudo-Relock | Green / orange modes; data may be preserved on official firmware. |
| Auto Backup | Original lk / ABL is backed up automatically before flashing. |
| Dual Platform | 11 MediaTek models and 37 Qualcomm models. |

---

<a id="download"></a>

## Download

| Edition | Chipset | Size | Status |
| --- | --- | --- | --- |
| **UnlockLab MediaTek** | MediaTek Dimensity | ~58 MB | Coming Soon |
| **UnlockLab Qualcomm** | Qualcomm | ~70 MB | Coming Soon |

> [!WARNING]
> Choose the edition matching your chipset: MediaTek edition for Dimensity devices, Qualcomm edition for Qualcomm devices. A wrong edition or model may render the device unbootable, or even brick it.
>
> If an older UnlockLab is installed, uninstall it first — the signing key has changed, so in-place upgrade is not possible. Installed app names: **UnlockLab MT** (MediaTek) / **UnlockLab QC** (Qualcomm).

### Edition Details

**UnlockLab MediaTek** — Designed for MediaTek devices. The tool writes the unlocked lk image to the inactive slot and switches to that slot for booting. It does not modify the GPT partition table or flash system partitions, keeping the process clear and controlled.

- One-click unlock / relock
- Pseudo-relock (green / orange modes)
- Unlock verification and slot-state reset recovery

**UnlockLab Qualcomm** — Designed for Qualcomm devices. The tool triggers the unlock flow by flashing patched ABL, patched GPT, and boot images, with pseudo-relock support. The original ABL is backed up automatically before flashing for later recovery.

- One-click unlock and slot-switch recovery with fewer manual steps
- Pseudo-relock
- Automatic backup of the original ABL before flashing

---

<a id="supported-devices"></a>

## Supported Devices

Models are grouped by chipset platform. Choose the edition and model matching your target device exactly.

### MediaTek (11 models)

Redmi K90 Max · Xiaomi 17T Pro · Redmi K70 Ultra · Redmi K80 Ultra · Redmi Pad K Pad · K Pad 2 · Redmi Turbo 5 Max · Redmi Turbo 4 · Redmi Turbo 5 · Redmi K60 Ultra · Redmi K70E

### Qualcomm (37 models)

Redmi Turbo 3 · Xiaomi Civi 4 Pro · Xiaomi Pad 7 · Xiaomi Pad 7 Pro · Redmi Turbo 4 Pro · Xiaomi Civi 5 Pro · Xiaomi Pad 8 · Redmi K60 Pro · Redmi K70 · Xiaomi 13 · Xiaomi 13 Pro · Xiaomi 13 Ultra · Xiaomi Pad 6S Pro · Xiaomi MIX Fold 3 · Redmi K70 Pro · Redmi K80 · Xiaomi 14 · Xiaomi 14 Pro · Xiaomi 14 Ultra · Xiaomi MIX Flip · Xiaomi MIX Fold 4 · Redmi K80 Pro · Redmi K90 · Redmi K90 Ultra · Xiaomi 15 · Xiaomi 15 Pro · Xiaomi 15 Ultra · Xiaomi Pad 8 Pro · Xiaomi MIX Flip 2 · Xiaomi 17 · Xiaomi 17 Pro · Xiaomi 17 Pro Max · Xiaomi 17 Ultra · Xiaomi 17 Max · Redmi K90 Pro Max · Redmi K100 Pro Max · Redmi K100 Pro

---

## How to Use

### Step 1 · Preparation

Charge the target device above 60% and back up all important data. Prepare a second Android phone with OTG support as the host, install UnlockLab on it, and use a USB-C to USB-A OTG cable (not C-to-C). Step 1 runs on the target device and requires root.

### Step 2 · Target Device

Select the correct model on the target device and tap "Start Unlock (Step 1)". The app backs up the original lk / ABL, writes to the inactive slot, switches slots, and reboots into Fastboot. Note the original active slot shown in the log.

### Step 3 · Host via OTG

Connect in this exact order: **host to OTG first → target into Fastboot → target connected last**. On the host, tap "Host Fastboot Unlock (Step 2)", choose the pseudo-relock mode and data-wipe option as prompted, then reboot to finish.

---

## Data Preservation

| Scenario | Result |
| --- | --- |
| No pseudo-relock | Data wipe required, otherwise boot loop. |
| Pseudo-relock + green mode (official firmware) | System still shows locked; data may be preserved (not guaranteed, backup still recommended). |
| Pseudo-relock + orange mode (modified / third-party ROM) | Data wipe required. |
| Switching pseudo-relock after unlocking | Data wipe required. |

---

## Risk Warnings

- This is an unofficial tool. Unlocking carries bricking risks; use it only for personal learning and research, and only on devices you legally own.
- Unlocking usually wipes all data. Back up photos, chat history, and other important data first.
- Model and firmware version must match exactly. Flashing the wrong lk / ABL may hard-brick the device, recoverable only via 9008 / BROM and similar methods.
- Relock only supports the same firmware version and wipes data. Do not use it casually.
- If the device cannot enter Fastboot, this tool cannot help; a PC is required for recovery.

---

<a id="disclaimer"></a>

## Disclaimer

Please read the following terms before use:

1. This tool is for personal learning and research only, and only for devices you legally own.
2. Flashing / unlocking carries risks: the device may be bricked, data may be lost, and warranty may be voided.
3. Make sure the model and firmware version match exactly — flashing the wrong model or version will brick the device.
4. Back up important data before proceeding.
5. The author bears no responsibility for any direct or indirect loss caused by using this tool.
6. Credits:
   - Unlock tool by: 零零大人
   - Unlock images by: 莫离然然
   - Engineering ABL by: 莫离然然

   Copyright of the above files belongs to their original authors; this tool only integrates and adapts them and is not used for any commercial purpose.
   - This tool follows the open-source spirit: completely free to share; resale and paid unlocking are prohibited;
   - Redistribution or modification must retain the original authors' credits and remain free of charge.
7. By downloading or using this tool, you acknowledge that you have read, understood, and voluntarily accept all risks.

---

<div align="center">

**Official Website: https://api.alibabanext.us.ci**

Produced by 零零 · Website and GitHub built by 冬季

</div>
