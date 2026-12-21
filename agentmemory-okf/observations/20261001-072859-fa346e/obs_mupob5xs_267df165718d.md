---
type: CommandRun
title: Fetch Prusa3D placeholder reference page and grep placeholder names
description: Downloaded help.prusa3d.com article to /tmp/ph.html and searched for G-code placeholder tokens
resource: agentmemory://observation/obs_mupob5xs_267df165718d
tags: ["Prusa3D placeholders", "G-code placeholders", "curl HTTP download", "grep pattern extraction", "commandrun"]
timestamp: 2026-10-01T15:12:46.284915+00:00
source: agentmemory
session_id: 20261001_072859_fa346e
importance: 4
confidence: 1
---
# Summary

The command fetched the Prusa3D help article listing placeholders and extracted unique matches for specific placeholder identifiers. Only print_time and total_layer_count appeared, indicating the other tokens are named differently or absent from that article.

## Facts
- HTTP status 200 with 1,513,055 bytes downloaded to /tmp/ph.html
- grep -oE found only print_time and total_layer_count among the queried placeholder names
- Queried names first_layer_height, object_height, filament_used, skirt_height, and current_layer did not match the page text

## Concepts
- Prusa3D placeholders
- G-code placeholders
- curl HTTP download
- grep pattern extraction

## Files
- `/tmp/ph.html`

_Importance: 4 · Confidence: 1_
