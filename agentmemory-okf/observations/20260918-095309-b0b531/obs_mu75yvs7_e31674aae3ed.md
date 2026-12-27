---
type: CommandRun
title: Remote Hermes skills query via SSH
description: Ran hermes skills list on davec@10.1.2.1 to check cnc-cam and creative skills
resource: agentmemory://observation/obs_mu75yvs7_e31674aae3ed
tags: ["Hermes skills", "cnc-cam", "creative skills", "remote SSH command execution", "commandrun"]
timestamp: 2026-09-18T16:19:28.997111+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 5
confidence: 1
---
# Summary

Executed a remote skill inventory over SSH to verify the presence of CNC-CAM and creative-related Hermes skills. The vectric-cam skill exposes cnc-cam locally and is enabled, alongside three creative skills (affinity-2, touchdesigner-mcp, visual-design) that are also enabled. Results were written to /tmp/pve-cnc.txt and displayed with line numbers.

## Facts
- SSH BatchMode connection to davec@10.1.2.1 with PATH including $HOME/.local/bin
- grep -icE "cnc-cam" returned count of 1
- Skill "vectric-cam" provides capability "cnc-cam", scope local/local, status enabled
- Three "creative" skills found: affinity-2 (local/local), touchdesigner-mcp (official/official), visual-design (local/local), all enabled
- Command exit code 0, output captured to /tmp/pve-cnc.txt

## Concepts
- Hermes skills
- cnc-cam
- creative skills
- remote SSH command execution

## Files
- `/tmp/pve-cnc.txt`

_Importance: 5 · Confidence: 1_
