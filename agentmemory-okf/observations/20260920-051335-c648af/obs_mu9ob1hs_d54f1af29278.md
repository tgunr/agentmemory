---
type: CommandRun
title: SSH discovery of Hermes paths on pro.local
description: Remote command executed via SSH to locate Hermes binaries, apps, cron jobs, and Python version
resource: agentmemory://observation/obs_mu9ob1hs_d54f1af29278
tags: ["SSH remote execution", "Hermes agent discovery", "path reconnaissance", "pyenv", "commandrun"]
timestamp: 2026-09-20T10:28:21.708830+00:00
source: agentmemory
session_id: 20260920_051335_c648af
importance: 3
confidence: 1
---
# Summary

An SSH command was executed against pro.local to discover Hermes-related paths and environment details. The search located the Hermes agent binary in ~/.hermes/hermes-agent/ and the Hermes.app bundle in /Applications, while confirming no cron jobs are configured and Python 3.9.6 is installed.

## Facts
- Command ran on pro.local with ConnectTimeout=5 and BatchMode=yes
- Found Hermes binary at /Users/davec/.hermes/hermes-agent/hermes
- Found Hermes app at /Applications/Hermes.app
- No cron jobs file exists at ~/.hermes/cron/jobs.json
- Python 3.9.6 is available on the remote host
- Exit code was 0 with no errors

## Concepts
- SSH remote execution
- Hermes agent discovery
- path reconnaissance
- pyenv

## Files
- `/Users/davec/.hermes/hermes-agent/hermes`
- `/Applications/Hermes.app`
- `~/.hermes/cron/jobs.json`

_Importance: 3 · Confidence: 1_
