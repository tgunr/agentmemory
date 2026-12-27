---
type: CommandRun
title: Unzip Hermes.popclipext.zip and inspect contents
description: PopClip extension archive extraction for review
resource: agentmemory://observation/obs_mxyjym9w_332e785b9def
tags: ["PopClip extension", "archive inspection", "commandrun"]
timestamp: 2026-12-22T10:20:05.060726+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 3
confidence: 1
---
# Summary

Unzipped the Hermes PopClip extension attachment into a temp directory and listed its four files. Also computed sha256 hashes across all four archived copies, revealing two distinct identical pairs/variants, which may help identify which version to review.

## Facts
- Extracted to /tmp/hpc-ZhnPZo/Hermes.popclipext
- Contents: Config.plist, hermes.js, lib/hermes-client.js, README.md
- Source archive: /home/davec/.hermes/kanban/attachments/t_025d5325/Hermes.popclipext.zip
- Four archive variants exist (t_025d5325, t_68d87b6d, t_73196033, t_910c8483)
- t_025d5325 and t_73196033 share sha256 51357b46...; t_68d87b6d is 30c040f7...; t_910c8483 is 0798f02a...

## Concepts
- PopClip extension
- archive inspection

## Files
- `/tmp/hpc-ZhnPZo/Hermes.popclipext/Config.plist`
- `/tmp/hpc-ZhnPZo/Hermes.popclipext/hermes.js`
- `/tmp/hpc-ZhnPZo/Hermes.popclipext/lib/hermes-client.js`
- `/tmp/hpc-ZhnPZo/Hermes.popclipext/README.md`

_Importance: 3 · Confidence: 1_
