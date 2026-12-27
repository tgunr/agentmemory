---
type: CommandRun
title: Checked PopClip extensions across three Mac hosts
description: SSH into pro.local, 192.168.88.128, and mini.local to list installed extensions
resource: agentmemory://observation/obs_mxyjzaem_ffbcdd291d3f
tags: ["PopClip extensions", "SSH remote inspection", "multi-host inventory", "commandrun"]
timestamp: 2026-12-22T10:20:36.334163+00:00
source: agentmemory
session_id: run_8136b8bef64e4e91adacec24aaa609fe
importance: 4
confidence: 1
---
# Summary

SSH probes checked which PopClip extensions are installed on three Mac machines. pro.local and 192.168.88.128 share the same five extensions, while mini.local has a different set including the ask-hermes extension that is absent from the other two hosts.

## Facts
- pro.local and 192.168.88.128 have identical extension sets: iconify, select-all, HoudahSpot, raycast, chatgpt-app
- mini.local has devonthink3, perplexity-app, devdocs, rtc, and ask-hermes extensions
- The ask-hermes extension (com.hermes.popclip.extension.ask-hermes.popclipext) is installed only on mini.local
- All three hosts responded successfully within ~3 seconds total

## Concepts
- PopClip extensions
- SSH remote inspection
- multi-host inventory

## Files
- `~/Library/Application Support/PopClip/Extensions/`

_Importance: 4 · Confidence: 1_
