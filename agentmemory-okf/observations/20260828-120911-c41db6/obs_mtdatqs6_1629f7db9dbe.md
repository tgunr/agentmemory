---
type: CommandRun
title: Clear hermes-ssh control sockets via script
description: bash /tmp/clear-socks.sh executed successfully
resource: agentmemory://observation/obs_mtdatqs6_1629f7db9dbe
tags: ["hermes-ssh control sockets", "shell script execution", "Unix domain sockets", "commandrun"]
timestamp: 2026-08-28T18:42:22.035793+00:00
source: agentmemory
session_id: 20260828_120911_c41db6
importance: 5
confidence: 1
---
# Summary

The clear-socks.sh script successfully located and removed hermes-ssh control sockets from the temporary directory. One socket file (4f65357d40288770.sock) was found and cleared, leaving the directory empty. Exit code 0 indicates successful execution.

## Facts
- Command executed: bash /tmp/clear-socks.sh
- Found socket: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh/4f65357d40288770.sock
- Temp directory listed before clearing: /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh
- All sockets cleared, directory left empty
- Exit code: 0

## Concepts
- hermes-ssh control sockets
- shell script execution
- Unix domain sockets

## Files
- `/tmp/clear-socks.sh`
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-ssh/4f65357d40288770.sock`

_Importance: 5 · Confidence: 1_
