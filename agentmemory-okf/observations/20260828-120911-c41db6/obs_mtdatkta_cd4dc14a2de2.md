---
type: file_write
title: Write bash script to clear hermes-ssh control sockets
description: Created /tmp/clear-socks.sh (resolved to /private/tmp/clear-socks.sh)
resource: agentmemory://observation/obs_mtdatkta_cd4dc14a2de2
tags: ["Unix domain sockets", "SSH control sockets", "bash script", "temporary file cleanup", "file_write"]
timestamp: 2026-08-28T18:42:14.298568+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 4
confidence: 1
---
# Summary

A bash script was written to locate and remove hermes-ssh control sockets (Unix domain sockets) from macOS temporary directories. The script clears matching sockets in /var/folders and /tmp, then removes the contents of a specific hermes-ssh temp directory, serving as a cleanup utility for orphaned SSH control sockets.

## Facts
- Wrote a 714-byte bash script to /tmp/clear-socks.sh
- Script finds and deletes Unix domain sockets matching "*hermes-ssh*" in /var/folders and *.sock matching hermes in /tmp
- Script targets directory /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh/
- Resolved path: /private/tmp/clear-socks.sh; files_modified: [/private/tmp/clear-socks.sh]
- Lint skipped: no linter for .sh files; verified: true

## Concepts
- Unix domain sockets
- SSH control sockets
- bash script
- temporary file cleanup

## Files
- `/tmp/clear-socks.sh`

_Importance: 4 · Confidence: 1_
