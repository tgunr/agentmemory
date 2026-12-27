---
type: CommandRun
title: Filesystem search for PopClip extensions
description: Searched multiple directories for popclip-related files
resource: agentmemory://observation/obs_mxyjx7te_222b72ef6d9e
tags: ["PopClip extensions", "file search", "terminal command", "commandrun"]
timestamp: 2026-12-22T10:18:59.666295+00:00
source: agentmemory
session_id: api-60cb742706742e28
importance: 3
confidence: 1
---
# Summary

A terminal find command was executed to locate all PopClip-related files across common directories. The search completed successfully, returning approximately 50 matches including PopClip extension source directories, zip attachments in Hermes kanban, configuration files in /tmp, and archived skill extensions.

## Facts
- Command: find /home/davec /tmp /Volumes /mnt /srv /opt -maxdepth 5 -iname '*popclip*' -not -path '*/.git/*' 2>/dev/null | head -50
- Exit code: 0, status: ok, duration: 21729ms
- Found popclip-extensions under /home/davec/.hermes/skills/.archive/ and /home/davec/hermes/skills/apple/
- Found multiple Hermes.popclipext.zip files under /home/davec/.hermes/kanban/attachments/
- Found /tmp/popclip.d.ts and /tmp/popclip-*.md configuration/documentation files
- Found ~50 .popclipext extension sources under /tmp/pce.h9Mtxc/source/

## Concepts
- PopClip extensions
- file search
- terminal command

## Files
- `/home/davec/.hermes/skills/.archive/popclip-extensions`
- `/home/davec/hermes/skills/apple/popclip-extensions`
- `/tmp/popclip.d.ts`
- `/tmp/pce.h9Mtxc/source`

_Importance: 3 · Confidence: 1_
