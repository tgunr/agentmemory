---
type: CommandRun
title: Issued reboot on pve.local via SSH
description: Remote host reboot command completed successfully
resource: agentmemory://observation/obs_mw50fgek_7dc5dea2b244
tags: ["SSH remote command", "systemctl reboot", "commandrun"]
timestamp: 2026-11-06T13:28:16.839980+00:00
source: agentmemory
session_id: local-8ef33c32e52cde7148dacf6aa07a1ff93cd08abd254c0bb379729b950c6fd7ff
importance: 5
confidence: 1
---
# Summary

Connected to pve.local over SSH and ran sync followed by sudo systemctl reboot. The command completed with exit code 0, indicating the reboot was successfully issued.

## Facts
- Command: ssh pve.local 'sync; sudo systemctl reboot'
- Exit code: 0
- Output: reboot issued rc=0

## Concepts
- SSH remote command
- systemctl reboot

_Importance: 5 · Confidence: 1_
