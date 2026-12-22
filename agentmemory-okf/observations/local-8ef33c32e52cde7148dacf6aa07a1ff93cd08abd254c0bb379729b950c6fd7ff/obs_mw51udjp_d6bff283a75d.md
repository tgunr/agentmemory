---
type: CommandRun
title: Replaced onboot guest check with status validation in shell script
description: Modified /tmp/post-boot-check-v2.sh and wrote /tmp/post-boot-check-v3.sh
resource: agentmemory://observation/obs_mw51udjp_d6bff283a75d
tags: ["shell script editing", "Proxmox VE onboot guests", "qm status / pct status", "希腊语: ελέγχος κατάστασης", "commandrun"]
timestamp: 2026-11-06T14:07:52.593016+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

A Python snippet edited a Proxmox post-boot shell script by replacing a simple grep-based onboot guest listing with a loop that verifies each onboot guest is actually running, using qm status for VMs and pct status for containers, then wrote the result to v3. This strengthens boot validation by catching onboot guests that failed to start.

## Facts
- Read /tmp/post-boot-check-v2.sh (limit 2000 chars) and stripped read_file line-number prefixes
- Replaced the old onboot guest listing block with a loop that checks each onboot guest's running status via qm status (QEMU) or pct status (LXC)
- New logic reports ok/bad for each onboot guest; VM 100 VOIP is noted as critical
- Wrote 4755 bytes to /tmp/post-boot-check-v3.sh; exit code 0

## Concepts
- shell script editing
- Proxmox VE onboot guests
- qm status / pct status
- 希腊语: ελέγχος κατάστασης

## Files
- `/tmp/post-boot-check-v2.sh`
- `/tmp/post-boot-check-v3.sh`

_Importance: 5 · Confidence: 1_
