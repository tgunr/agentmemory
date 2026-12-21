---
type: CommandRun
title: SSH inspection of Flow panel tags and render pipeline state
description: Ran python via SSH on root@10.1.2.1 to list xattr user tags and panelrender service/manifest status
resource: agentmemory://observation/obs_mx95nlkb_4fa9fed4b357
tags: ["macOS extended attributes", "kMDItemUserTags", "systemd timer", "panel render pipeline", "manifest.json", "commandrun"]
timestamp: 2026-12-04T15:45:21.899420+00:00
source: agentmemory
session_id: local-055bbd7cf9eb875d3d657f2d69a9ce1e06cb55e11f1d881b45bd9d79ce7d96ee
importance: 5
confidence: 1
---
# Summary

An SSH command to root@10.1.2.1 enumerated macOS extended attribute user tags (kMDItemUserTags) on files under /beta/design/Laser/Panels/Categories/Flow, revealing categorization tags like horizontal/panel/wave and an exclude tag. It also verified the panelrender systemd timer/service completed successfully and confirmed the PanelWebcache manifest was regenerated at 15:00 UTC, listing the Flow category design files.

## Facts
- Command executed over SSH to root@10.1.2.1; exit_code 0, duration 1317ms
- Flow.png has tags [\"horizontal\", \"panel\", \"wave\"]
- Flow_vectorized copy.svg and Flow_vectorized_copy.svg both have tag [\"Gray\\n1\"]
- untitled.obj has tag [\"exclude\"]
- panelrender.timer next run Fri 2026-12-04 10:00:00 CST, last ran 45min ago
- panelrender.service finished result=done, consumed 4.160s CPU and 36.7M memory peak
- manifest.json generated 2026-12-04T15:00:00+00:00
- Flow category in manifest lists: Flow Aspire.bmp, Flow.png, Flow1.svg, Flow_vectorized copy.svg, Flow_vectorized_copy.svg

## Concepts
- macOS extended attributes
- kMDItemUserTags
- systemd timer
- panel render pipeline
- manifest.json

## Files
- `/beta/design/Laser/Panels/Categories/Flow`
- `/beta/design/PanelWebcache/manifest.json`

_Importance: 5 · Confidence: 1_
