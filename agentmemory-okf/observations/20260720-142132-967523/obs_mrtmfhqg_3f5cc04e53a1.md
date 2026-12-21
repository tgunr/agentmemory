---
type: CommandRun
title: Explored viewer version and CHANGELOG in agentmemory
description: Terminal grep on src/viewer/index.html and CHANGELOG.md
resource: agentmemory://observation/obs_mrtmfhqg_3f5cc04e53a1
tags: ["viewer dashboard", "CHANGELOG", "agentmemory", "reverse proxy", "first-run experience", "commandrun"]
timestamp: 2026-07-20T19:32:06.646555+00:00
source: agentmemory
session_id: 20260720_142132_967523
importance: 3
confidence: 1
---
# Summary

Ran grep commands to inspect the viewer version string in src/viewer/index.html and search CHANGELOG.md for viewer/session-related history. Found multiple PR entries covering viewer features: graph build endpoint, memories sorting, reverse proxy port detection, first-run hero card, and import-pipeline fixes for empty tabs. This was reconnaissance into the viewer component's evolution.

## Facts
- Viewer version rendered via cfg.version || '?' at src/viewer/index.html lines 3838 and 3843
- CHANGELOG line 120: graph/build endpoint PR #698 wires up viewer Build Graph button (previously 404)
- CHANGELOG line 142: Viewer Memories tab sorts newest first PR #701 closes #674
- CHANGELOG line 606: Viewer reverse proxy fix for ports 80/443, issue #299
- CHANGELOG line 745: Viewer first-run hero card when sessions.length === 0
- CHANGELOG line 766: Import-pipeline patch fixed empty viewer tabs after import-jsonl
- CHANGELOG line 782: Session preview on sessions list PR #188

## Concepts
- viewer dashboard
- CHANGELOG
- agentmemory
- reverse proxy
- first-run experience

## Files
- `src/viewer/index.html`
- `CHANGELOG.md`

_Importance: 3 · Confidence: 1_
