---
type: Fact
title: SD 10:0:17:0 Failure — Abacus ChatLLM session, 2026-03-25
source: abacus | sessi
description: SD 10:0:17:0 Failure — Abacus ChatLLM session, 2026-03-25
source: abacus | session: abacus:1219e11eb8 | date: 2026-03-25 | messages: 8
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chat
resource: agentmemory://memory/mem_myd5aavs_28622d71e04e
tags: ["abacus", "conversation", "chatllm", "abacus-session:1219e11eb8", "abacus-deployment:8c5cbe314", "abacus-project:chatllm-teams"]
timestamp: 2027-01-01T15:25:43.237Z
source: agentmemory
strength: 7
---
# Content

SD 10:0:17:0 Failure — Abacus ChatLLM session, 2026-03-25
source: abacus | session: abacus:1219e11eb8 | date: 2026-03-25 | messages: 8
deployment: ChatLLM Deployment (8c5cbe314) | abacus_project: chatllm-teams | type: CHATLLM
models: RouteLLM, GEMINI_3_FLASH, CLAUDE_V4_6_SONNET
raw: ~/data/abacus-export/raw/1219e11eb8.json | transcript: /home/davec/data/abacus-export/normalized/markdown/1219e11eb8.md
record-sha256: 4e3e87d8 f125c20a 6e421e8b 90c1d5b5 9b8b7427 c2937926 0e3ed8b6 eeaa53c0 | content-sha256: b0fdaf8a 718a7cba 7f96d479 c3d39040 e31621f5 9c988a74 a3993e5a e56efbde
USER [2026-03-25 11:41:27]: why is SD 10:0:17:0 failing

ASSISTANT [2026-03-25 11:41:42]: The error messages in your image indicate that the drive at SCSI address `10:0:17:0` (identified as `sdq`) is experiencing a hardware-level communication failure. Specifically, the kernel is reporting a series of **task aborts** followed by **"Power-on or device reset occurred"** events.

Based on the logs and common issues with the `mpt3sas` driver (which manages LSI/Broadcom SAS controllers), here is why it is failing:

### 1. Physical Connection Issues (Most Likely)
The most common cause for these specific errors (`task abort: SUCCESS` followed by a reset) is a faulty or loose physical connection.
*   **Cables:** If you are using SFF-8087 or SFF-8643 to SATA breakout cables, one of the individual SATA strands or the main connector may be failing.
*   **Backplane:** If the drive is in a hot-swap bay, there could be a poor connection between the drive and the backplane, or the backplane itself could have a failing port.
*   **Power:** A failing power cable or a "daisy-chained" power splitter that isn't providing stable voltage can cause the drive to momentarily lose power and reset.

### 2. Drive Hardware Failure
The drive `sdq` may be developing internal mechanical or electrical faults.
*   The log shows `Asking for cache data failed` and `Assuming drive cache: write through`, which happens when the controller loses the ability to communicate with the drive's onboard firmware.
*   The drive might be "hanging" on a bad sector, causing the controller to time out and issue a hard reset to try and recover it.

### 3. Controller (HBA) Overheating or Firmware Bug
The `mpt3sas_cm0: log_info(0x31110e03)` code is a specific diagnostic from the LSI/Broadcom controller.
*   **0x31110e03:** This typically translates to a "PL" (Protocol Layer) error indicating a "PL_LOGINFO_CODE_RESET_HISTORY" or a transport-layer reset.
*   If your HBA (Host Bus Adapter) is getting too hot, it can drop individual links. Ensure there is adequate airflow over the controller's heatsink.

### Recommended Next Steps:
1.  **Identify the Drive:** Run `lsblk -S` or `lsscsi` to confirm which physical serial number or model corresponds to `sdq`.
2.  **Reseat Everything:** Shut down the system and reseat the data and power cables for that specific drive. If it's in a backplane, try moving it to a different slot.
3.  **Check SMART Data:** Run `smartctl -a /dev/sdq` to check for `Reallocated_Sector_Ct` or `UDMA_CRC_Error_Count`. A high CRC error count almost always confirms a bad cable.
4.  **Swap Cables:** If the errors persist after reseating, replace the SATA/SAS cable for that drive.

If the errors continue after a cable swap and a port move, the drive `sdq` is likely failing and should be replaced. For more detailed troubleshooting, [Server Fault](https://serverfault.com/questions/1104977/kernel-log-regular-attempting-task-abort-power-on-or-device-reset-occurred) and the [TrueNAS Community](https://www.truenas.com/community/threads/constant-power-on-or-device-reset-occurred-msgs.114238/) have extensive threads on these exact `mpt3sas` log codes.

USER [2026-03-25 12:23:51]: how do I find out what drive bag that drive SDL is in on the supermicro server?

ASSISTANT [2026-03-25 12:23:59]: To find the physical location of drive **SDL** on your Supermicro server, you can use the labels you have already applied to the drive caddies, combined with a software command to confirm the hardware path.

### 1. Visual Identification (Based on your Photo)
Looking at your second uploaded image (`IMG_20260325_072327.jpg`), you have labeled your drives. 
*   **SDL** is located in the **second column from the left, top row**.
*   The label on that caddy explicitly says **"SDL"** with a serial number starting with **"ZAD..."**.

### 2. Software Verification (Recommended)
Since drive letters (like `sdl`) can sometimes change between reboots, you should verify that the OS currently associates `sdl` with the drive in that specific slot. Run the following command in your terminal:

```bash
lsblk -o NAME,SERIAL,HCTL,MOUNTPOINT
```

*   **NAME:** Look for `sdl`.
*   **SERIAL:** Match this serial number against the "ZAD..." number on your physical label.
*   **HCTL:** This stands for Host:Channel:Target:Lun. In your first photo, the error log shows `sdl` is at **4:0:12:0**. This confirms it is on controller 4, target 12.

### 3. Using the "Identify" LED
If your Supermicro backplane supports it, you can make the physical LED on the caddy blink so there is no doubt which drive to pull. Run this command (you may need to install `ledmon` or `sg3_utils`):

```bash
# Using ledctl (part of ledmon package)
sudo ledctl locate=/dev/sdl

# OR using sg_ses (if you have an enclosure)
sudo sg_ses --descriptor=slot11 --set=ident /dev/sgX 
```
*(Note: Your first photo mentions `slot(11)` for a different drive, but `sdl` is likely in a nearby logical slot number.)*

### Summary of the Problem
Your first photo shows **"Critical target error"** and **"Hardware Error"** for `sdl`. This indicates the drive is physically failing (specifically a "Sense Key: Hardware Error"). 
*   **Location:** Second column, Top row.
*   **Action:** Since ZFS (`zio pool=rpool`) is reporting `error=121` (Remote I/O error), you should prepare to replace the drive in that specific labeled "SDL" slot.

USER [2026-03-25 12:27:57]: This super micro server is running Debbie in 12 with a ZFS file system can I safely unplugged all the drives except for rpool and try to boot and then later be able to recover and then recover later

ASSISTANT [2026-03-25 12:28:13]: Great question — and the short answer is: **it depends on how your ZFS pools are configured.**

### What You Need to Know First

Run these commands to understand your pool layout before touching anything:

```bash
zpool status
zpool list
```

Post the output if you can — but here's the general guidance:

---

### The Risk: ZFS Pool Import

When you unplug drives that belong to **other pools** (not rpool), ZFS will:
- Boot fine as long as `rpool` is intact
- Simply **not import** the missing pools on boot
- Those pools will show as **"unavailable"** but the data is **not lost**

When you plug them back in later, you just run:
```bash
zpool import <poolname>
```

---

### ⚠️ Critical Warnings

1. **Do NOT unplug drives that are part of `rpool`** — your first photo shows `rpool` is using `/dev/sdl3` as a vdev, and `sdl` is already throwing hardware errors. This is dangerous.

2. **If rpool spans multiple drives** (mirror or raidz), unplugging any of those will prevent boot or cause degraded operation.

3. **Your `sdl` drive is actively failing** — ZFS may already be marking it as faulted. Check with:
   ```bash
   zpool status rpool
   ```

---

### Recommended Safe Approach

Before unplugging anything:

```bash
# See exactly which physical drives belong to rpool
zpool status rpool

# Check if sdl is part of rpool
zdb -C rpool | grep sdl
```

If `sdl` is part of `rpool` and it's failing, **the priority should be replacing `sdl` first**, not unplugging other drives. You may want to:

```bash
# If rpool is a mirror, you can resilver after replacing sdl
zpool replace rpool /dev/sdl /dev/sdNEW
```

---

### Bottom Line

- ✅ **Safe** to unplug drives from *other* pools — they can be re-imported later
- ❌ **Risky** to unplug drives that are part of `rpool`, especially with `sdl` already failing
- 🔴 **Urgent** — `sdl` is throwing hardware errors on `rpool` right now; focus on that first

What does `zpool status rpool` show?

USER [2026-03-25 12:29:23]: That's the problem I'm not able to boot yet to execute any commands

ASSISTANT [2026-03-25 12:29:41]: Since you cannot boot, you are in a "Catch-22" situation. The reason you can't boot is likely because the kernel is hanging while trying to communicate with the failing drive (**SDL**) or waiting for ZFS to mount a pool that has a hardware fault.

Here is the safest way to handle this to get the system to a prompt:

### 1. Is it safe to unplug the other drives?
**Yes, with one major condition:** You must keep every drive that belongs to the `rpool` (the OS pool) plugged in. 
*   Based on your labels and the error logs, **SDL** is definitely part of `rpool`.
*   If your `rpool` is a **Mirror** or **RAID-Z**, you need the other drives in that specific vdev to boot.
*   Unplugging drives that belong to *data* pools (e.g., a separate "tank" or "data" pool) is safe; ZFS will simply fail to mount those datasets, but it won't hurt the data on them.

### 2. The "SDL" Problem
Your first photo shows `zio pool=rpool vdev=/dev/sdl3 error=121`. This means **SDL is your boot drive (or part of it)**. 
*   Because **SDL** has a "Hardware Error," the BIOS/Kernel is likely timing out for 30–60 seconds every time it tries to read a system file. This makes it *look* like it's not booting, but it might just be extremely slow.

### 3. Recommended Strategy to get to a Shell:


… [81 chars omitted — full transcript in /home/davec/data/abacus-export/normalized/markdown/1219e11eb8.md] …

rst two or the last two. If you don't know which ones are `rpool`, keep the ones labeled **SDA, SDB,** and **SDL** plugged in at a minimum.
2.  **Unplug the Data Drives:** Unplug the caddies for the drives you know are just for storage (e.g., the 6TB drives like **SDJ** mentioned in your logs).
3.  **Boot into "Single User Mode" or "Recovery Mode":**
    *   When the GRUB menu appears, press `e` to edit the boot line.
    *   Find the line starting with `linux` and add `systemd.unit=rescue.target` or just the word `single` at the end.
    *   Press `Ctrl+X` to boot.
4.  **Disable ZFS Mounts (If it still hangs):** If it hangs on "Importing ZFS pools," you can add `zfs_force=1` to the GRUB line, or unplug the failing **SDL** *only if* you have a mirror.

### 4. How to recover later?
Once you get to a command prompt:
1.  **Check the pool:** `zpool status rpool`.
2.  **Plug the drives back in:** You can actually hot-plug the Supermicro caddies back in while the OS is running.
3.  **Re-import:** Run `zpool import -a` to bring the other pools back online.

**Crucial Warning:** If **SDL** is your *only* boot drive (no mirror), and it has a hardware error, you may need to boot from a **Debian Live USB** to attempt a `zpool import -f -R /mnt rpool` to rescue your config files before the drive dies completely.

**Does your server have a mirrored OS (two small drives for the OS)?** If so, pulling the failing **SDL** might actually allow the server to boot quickly off the healthy mirror.
