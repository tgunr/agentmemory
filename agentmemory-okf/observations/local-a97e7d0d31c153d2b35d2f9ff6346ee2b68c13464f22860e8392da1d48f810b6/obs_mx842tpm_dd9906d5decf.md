---
type: CommandRun
title: SSH inspection of Proxmox web root
description: Root SSH to 10.1.2.1 confirmed connectivity and listed /www/html
resource: agentmemory://observation/obs_mx842tpm_dd9906d5decf
tags: ["SSH remote inspection", "Proxmox VE host", "web root listing", "commandrun"]
timestamp: 2026-12-03T22:13:26.890246+00:00
source: agentmemory
session_id: local-a97e7d0d31c153d2b35d2f9ff6346ee2b68c13464f22860e8392da1d48f810b6
importance: 2
confidence: 1
---
# Summary

An SSH command to 10.1.2.1 succeeded and exposed the remote host identity plus the contents of the web root. This establishes the server environment and layout for further inspection or deployment.

## Facts
- SSH command completed successfully in 459 ms with BatchMode and an 8-second connect timeout, returning CONNECTED and exit code 0.
- Remote host identity: Linux pve 7.0.14-26-pve #1 SMP PREEMPT_DYNAMIC PMX 7.0.14-26 (2026-10-22T18:45Z) x86_64 GNU/Linux.
- /www/html is owned by www-data and contains web files, directories, and symlinks including targets under /www/archive and system paths.
- Notable entries include gcodegen.html, epoxy_calc.html, gwizard_calculator/, ultimateelectronicsbook/, only/, share/, and a phpmyadmin symlink.

## Concepts
- SSH remote inspection
- Proxmox VE host
- web root listing

## Files
- `/www/html`

_Importance: 2 · Confidence: 1_
