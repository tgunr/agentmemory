---
type: CommandRun
title: List hermes-okf backup directory contents
description: Terminal command executed via tool hook
resource: agentmemory://observation/obs_mxxydnnc_d371aeab07a3
tags: ["backup directory", "tar.gz archives", "file listing", "commandrun"]
timestamp: 2026-12-22T00:15:55.128374+00:00
source: agentmemory
session_id: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
importance: 3
confidence: 1
---
# Summary

The terminal command listed the contents of ~/data/hermes-okf, revealing a backup storage location containing a bundle directory and daily tar.gz archives spanning July to October 2026. The command completed successfully with exit code 0, confirming the backup directory exists and holds historical data snapshots.

## Facts
- Command: ls ~/data/hermes-okf 2>/dev/null | head -50
- Exit code: 0, no error
- Duration: 4508ms
- Task ID: local-487a5a9b8a78618f29965e3a4117ef796714e30ad62f518219610733595fac45
- Output includes a "bundle" directory and tar.gz archives dated 2026-07-22 through 2026-10-21
- Archives follow naming pattern hermes-okf-YYYYMMDD.tar.gz

## Concepts
- backup directory
- tar.gz archives
- file listing

## Files
- `~/data/hermes-okf`

_Importance: 3 · Confidence: 1_
