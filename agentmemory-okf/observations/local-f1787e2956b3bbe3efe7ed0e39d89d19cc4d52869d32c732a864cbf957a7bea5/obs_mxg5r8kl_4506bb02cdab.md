---
type: CommandRun
title: hdiutil attach of Time Machine sparsebundle failed
description: SSH to pro.local attempted to mount a Time Machine backup image
resource: agentmemory://observation/obs_mxg5r8kl_4506bb02cdab
tags: ["Time Machine sparsebundle", "hdiutil attach", "diskutil image attach", "macOS backup mounting", "commandrun"]
timestamp: 2026-12-09T13:22:34.917274+00:00
source: agentmemory
session_id: local-f1787e2956b3bbe3efe7ed0e39d89d19cc4d52869d32c732a864cbf957a7bea5
importance: 5
confidence: 1
---
# Summary

An attempt to attach a Time Machine sparsebundle on the remote pro.local host failed because the resource was temporarily unavailable. The hdiutil invocation also triggered a deprecation warning recommending diskutil image attach instead. The failure suggests the sparsebundle may already be attached, locked, or in use by another process.

## Facts
- Command ran via SSH to pro.local with sudo hdiutil attach -noverify -nobrowse on the sparsebundle at /Volumes/.timemachine/SAMBA._smb._tcp.local./850F64C2-.../timemachine/pro.sparsebundle
- hdiutil reported: "attach failed - Resource temporarily unavailable"
- Deprecation warning: hdiutil attach -nobrowse is deprecated; recommended to use diskutil image attach --mountOptions nobrowse
- Shell exit code was 0 despite hdiutil failure; command was auto-approved by smart approval

## Concepts
- Time Machine sparsebundle
- hdiutil attach
- diskutil image attach
- macOS backup mounting

_Importance: 5 · Confidence: 1_
