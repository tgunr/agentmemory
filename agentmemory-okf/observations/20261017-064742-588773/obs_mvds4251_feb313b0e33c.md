---
type: CommandRun
title: Search for sanoid monitor script on PVE host
description: SSH to pve.root, searched /etc, /root/src, /usr/local for monitor scripts
resource: agentmemory://observation/obs_mvds4251_feb313b0e33c
tags: ["systemd timer", "sanoid syncoid monitor script", "Proxmox VE", "commandrun"]
timestamp: 2026-10-18T12:05:41.446506+00:00
source: agentmemory
session_id: 20261017_064742_588773
importance: 5
confidence: 1
---
# Summary

An SSH command to pve.root searched multiple filesystem locations for monitor-related scripts and confirmed the sanoid-syncoid-monitor.sh script exists at /usr/local/bin/sanoid-syncoid-monitor.sh with executable permissions. The search also revealed corresponding systemd service and timer units plus a dated backup copy, indicating the monitoring setup is installed and configured on the Proxmox VE host.

## Facts
- Command searched /etc, /root/src/sanoid-master, and /usr/local for files matching *monitor*
- Found /usr/local/bin/sanoid-syncoid-monitor.sh: -rwxr-xr-x, root root, 935 bytes, modified Oct 17 17:14
- Found backup at /etc/usr/local/bin/sanoid-syncoid-monitor.sh.bak-20260531
- Found systemd units: /etc/systemd/system/sanoid-syncoid-monitor.service and sanoid-syncoid-monitor.timer
- No matches in /root/src/sanoid-master (zsh no matches found)
- Exit code 0, no error; some config secrets redacted as [REDACTED_SECRET]

## Concepts
- systemd timer
- sanoid syncoid monitor script
- Proxmox VE

## Files
- `/usr/local/bin/sanoid-syncoid-monitor.sh`
- `/etc/systemd/system/sanoid-syncoid-monitor.service`
- `/etc/systemd/system/sanoid-syncoid-monitor.timer`

_Importance: 5 · Confidence: 1_
