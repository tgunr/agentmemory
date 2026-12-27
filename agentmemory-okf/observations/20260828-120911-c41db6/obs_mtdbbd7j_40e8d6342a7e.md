---
type: file_edit
title: Patched hermes-desktop skill documentation
description: Added gateway SSH connection debug reference to SKILL.md
resource: agentmemory://observation/obs_mtdbbd7j_40e8d6342a7e
tags: ["skill documentation patching", "SSH gateway debugging", "file_edit"]
timestamp: 2026-08-28T18:56:04.252991+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

Patched SKILL.md in the hermes-desktop skill to add a reference to references/gateway-ssh-connection-debug.md, covering diagnosis of "No route to host" and gateway-switch failures over SSH, including hostname-resolution and stale-banner traps with ps+ssh -O check verification. This extends the skill's documentation references with SSH gateway troubleshooting guidance.

## Facts
- Skill name: hermes-desktop
- Action: patch with 1 replacement
- Added reference to `references/gateway-ssh-connection-debug.md` for diagnosing "No route to host" / gateway-switch failures over SSH
- Added hostname-resolution trap + stale-banner trap details with `ps`+`ssh -O check` verification path
- File modified: SKILL.md in skill 'hermes-desktop'

## Concepts
- skill documentation patching
- SSH gateway debugging

## Files
- `SKILL.md`
- `references/gateway-ssh-connection-debug.md`

_Importance: 4 · Confidence: 1_
