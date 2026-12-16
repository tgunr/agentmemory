---
type: file_edit
title: Update BMC Out-of-Band Access Documentation
description: Enhancing Proxmox host administration troubleshooting steps
resource: agentmemory://observation/obs_mvsb4pua_9a1e5a347600
tags: ["BMC Out-of-Band Access", "Serial Over LAN (SOL)", "Proxmox administration", "kernel console redirection", "initramfs troubleshooting", "file_edit"]
timestamp: 2026-10-28T16:06:51.342013+00:00
source: agentmemory
session_id: local-03df3b8fbea0cd363df33aa504e53e0f929b740c314800b2ba1abab0d9be7856
importance: 4
confidence: 1
---
# Summary

Updated the reference documentation for BMC out-of-band access to provide better guidance on Proxmox host administration. The changes focus on explaining console redirection behavior during reboots and improving troubleshooting for initramfs stalls using session logging.

## Facts
- Clarified that shutdown logs appear on the previous console configuration, not the new one.
- Added distinction between seeing POST (BIOS redirection) vs kernel/initramfs logs.
- Emphasized using `script -q <log>` to capture boot sequences for diagnosing initramfs stalls.
- Noted that idle BMC sessions may drop with a keepalive error and require `ipmitool ... sol deactivate` to clear.

## Concepts
- BMC Out-of-Band Access
- Serial Over LAN (SOL)
- Proxmox administration
- kernel console redirection
- initramfs troubleshooting

## Files
- `references/bmc-out-of-band-access.md`

_Importance: 4 · Confidence: 1_
