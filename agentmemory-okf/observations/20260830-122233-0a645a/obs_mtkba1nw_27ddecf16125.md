---
type: CommandRun
title: Check Hermes gateway listening ports and dashboard service log on pve.local
description: Two python listeners found; no journal entries for hermes-dashboard.service
resource: agentmemory://observation/obs_mtkba1nw_27ddecf16125
tags: ["port inspection", "systemd user service", "Hermes chat gateway", "commandrun"]
timestamp: 2026-09-02T16:29:25.864301+00:00
source: agentmemory
session_id: 20260830_122233_0a645a
importance: 4
confidence: 1
---
# Summary

Ran an SSH diagnostic on pve.local to inspect Hermes chat gateway ports and dashboard service logs. Two python processes are listening on localhost (9091 and 8080), and the user-level systemd journal has no entries for hermes-dashboard.service, suggesting it is not running under that unit or journaling is unavailable.

## Facts
- python pid 2767216 listens on 127.0.0.1:9091
- python pid 2780285 listens on 127.0.0.1:8080
- No journal files found for hermes-dashboard.service

## Concepts
- port inspection
- systemd user service
- Hermes chat gateway

_Importance: 4 · Confidence: 1_
