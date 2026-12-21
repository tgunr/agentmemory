---
type: CommandRun
title: Remote hermes skills query finds CNC and creative skills
description: SSH to davec@192.168.88.128; output saved to /tmp/pro-cnc.txt
resource: agentmemory://observation/obs_mu75yrx7_6926d53d3dc4
tags: ["hermes skills", "CNC CAM", "remote SSH command execution", "commandrun"]
timestamp: 2026-09-18T16:19:23.986540+00:00
source: agentmemory
session_id: 20260918_095309_b0b531
importance: 4
confidence: 1
---
# Summary

A remote SSH command queried installed hermes skills on host 192.168.88.128, filtering for CNC/CAM and creative categories. The output confirms one cnc-cam skill (vectric-cam, enabled, local) and several creative skills are available on the remote machine, with results written to /tmp/pro-cnc.txt.

## Facts
- SSH BatchMode connection to 192.168.88.128 as davec; ED25519 host key added to known_hosts
- Ran PATH="$HOME/.local/bin:$PATH" hermes skills list, grepped for cnc-cam count and cnc-cam|creative matches
- grep -icE "cnc-cam" returned 1 (one matching skill)
- vectric-cam skill: category cnc-cam, scope local/local, status enabled
- Creative-category skills found: affinity-2, architecture-diagram, ascii-art, ascii-video (all enabled)
- Command exit code 0; results displayed via nl -ba /tmp/pro-cnc.txt

## Concepts
- hermes skills
- CNC CAM
- remote SSH command execution

## Files
- `/tmp/pro-cnc.txt`

_Importance: 4 · Confidence: 1_
