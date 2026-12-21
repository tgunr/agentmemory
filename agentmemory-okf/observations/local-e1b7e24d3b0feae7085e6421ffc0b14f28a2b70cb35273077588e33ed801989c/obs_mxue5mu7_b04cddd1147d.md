---
type: FileRead
title: Read INNOCN monitor connection plan
description: Kanban attachment for task t_b9482108
resource: agentmemory://observation/obs_mxue5mu7_b04cddd1147d
tags: ["INNOCN monitor connectivity", "DP Alt Mode USB-C video", "DisplayPort vs HDMI refresh rate limits", "モニター接続プラン", "fileread"]
timestamp: 2026-12-19T12:26:29.983024+00:00
source: agentmemory
session_id: local-e1b7e24d3b0feae7085e6421ffc0b14f28a2b70cb35273077588e33ed801989c
importance: 4
confidence: 1
---
# Summary

An AI agent read a kanban attachment containing a detailed connection plan for an INNOCN monitor to a MacBook Pro. The document warns that the monitor model is unknown from context, that "Innicon" is likely misspelled INNOCN, and that USB-C video capability must be verified per model. It provides a model-by-model connectivity table showing that DisplayPort is often required for high refresh rates on ultrawides. This matters because it captures hardware-specific constraints before any cabling decisions are made.

## Facts
- Read file /home/davec/.hermes/kanban/attachments/t_b9482108/MONITOR-CONNECTION-PLAN.md via read_file tool (duration 1952 ms, status ok)
- Document covers connecting INNOCN monitor to MacBook Pro: inputs, cable path, fallbacks; "Innicon" is likely a misspelling of INNOCN (Shenzhen, founded 2014)
- USB-C video cannot be assumed; INNOCN ships both full DP-Alt-Mode ports (65–90 W PD) and data-only/low-power ports (e.g. 15 W); HDMI and DisplayPort are the reliable path
- For ultrawide INNOCN models (45"/49"), DisplayPort 1.4 is the only port reaching native refresh (120–144 Hz); HDMI and USB-C are often capped at 60 Hz
- Confirmation steps: model number on back sticker/OSD Information, input list via OSD Menu→Input/Source, USB-C port role from silkscreen label (Type-C 65W/90W/PD/DATA), native resolution and refresh, portable monitor twin USB-C port asymmetry
- Model table includes 27C1U-L, 27C1U Super/D, 28C1Q, 29C1F-D, 34C1U, 40C1R, 40C1U, 45C1R, 49C1R, 49Q1R, CB32U1 with varying HDMI/DP/USB-C specs

## Concepts
- INNOCN monitor connectivity
- DP Alt Mode USB-C video
- DisplayPort vs HDMI refresh rate limits
- モニター接続プラン

## Files
- `/home/davec/.hermes/kanban/attachments/t_b9482108/MONITOR-CONNECTION-PLAN.md`

_Importance: 4 · Confidence: 1_
