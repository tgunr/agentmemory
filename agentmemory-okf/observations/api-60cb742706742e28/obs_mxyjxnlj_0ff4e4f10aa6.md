---
type: CommandRun
title: List popclip-extensions template/reference directories
description: Compared active vs archived skill copies
resource: agentmemory://observation/obs_mxyjxnlj_0ff4e4f10aa6
tags: ["popclip extension", "skill archival", "Config.plist template", "commandrun"]
timestamp: 2026-12-22T10:19:20.119737+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 3
confidence: 1
---
# Summary

A directory listing compared the active popclip-extensions skill under hermes/skills/apple against its archived counterpart. Both share the same ask-hermes.Config.plist template, but only the archived version includes a references/hermes-oneshot.md file.

## Facts
- Active copy at /home/davec/hermes/skills/apple/popclip-extensions/templates contains ask-hermes.Config.plist (1281 bytes)
- Archived copy at /home/davec/.hermes/skills/.archive/popclip-extensions/templates contains identical ask-hermes.Config.plist (1281 bytes)
- Archived copy has references/hermes-oneshot.md (2078 bytes); active copy lacks a references directory
- Command exit code 0 with no errors

## Concepts
- popclip extension
- skill archival
- Config.plist template

## Files
- `/home/davec/hermes/skills/apple/popclip-extensions/templates/ask-hermes.Config.plist`
- `/home/davec/.hermes/skills/.archive/popclip-extensions/templates/ask-hermes.Config.plist`
- `/home/davec/.hermes/skills/.archive/popclip-extensions/references/hermes-oneshot.md`

_Importance: 3 · Confidence: 1_
