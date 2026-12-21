---
type: CommandRun
title: Inspected AGENTMEMORY_DATA_DIR config and OKF mirror script
description: Terminal grep for env var refs and cat of hermes-okf-mirror.sh
resource: agentmemory://observation/obs_mxu50uik_8acb24ee537a
tags: ["environment variable configuration", "systemd service unit", "Hermes conversation export", "OKF mirror", "彼女のmes会話エクスポート", "commandrun"]
timestamp: 2026-12-19T08:10:50.108754+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A terminal command searched for AGENTMEMORY_DATA_DIR references across env, shell, and systemd files, revealing a path mismatch: the env file points to /opt/mcp/agentmemory/data while the systemd service uses /alpha/data/agentmemory. The command also displayed the hermes-okf-mirror.sh script, which nightly exports Hermes conversations to markdown and archives them as dated gzip snapshots.

## Facts
- AGENTMEMORY_DATA_DIR=/opt/mcp/agentmemory/data in /opt/mcp/agentmemory/agentmemory.env line 3
- AGENTMEMORY_DATA_DIR=/alpha/data/agentmemory in /etc/systemd/system/agentmemory.service line 11 and its .backup
- Conflicting data directory paths between env file and systemd unit
- ~/.hermes/scripts/hermes-okf-mirror.sh exports Hermes sessions from ~/.hermes/state.db to ~/data/hermes-okf/bundle as .md files
- Script runs python3 /Users/davec/.hermes/scripts/hermes_conversation_export.py --out $OUT --quiet
- Script creates daily tar.gz snapshots in /Users/davec/data/hermes-okf/ and logs to mirror.log

## Concepts
- environment variable configuration
- systemd service unit
- Hermes conversation export
- OKF mirror
- 彼女のmes会話エクスポート

## Files
- `/opt/mcp/agentmemory/agentmemory.env`
- `/etc/systemd/system/agentmemory.service`
- `/etc/systemd/system/agentmemory.service.backup`
- `/home/davec/.hermes/scripts/hermes-okf-mirror.sh`

_Importance: 5 · Confidence: 1_
