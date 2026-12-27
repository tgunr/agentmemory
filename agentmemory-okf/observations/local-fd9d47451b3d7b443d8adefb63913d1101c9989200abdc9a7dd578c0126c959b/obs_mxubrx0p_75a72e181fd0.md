---
type: CommandRun
title: Checked local agentmemory listeners and config references
description: Ports 3111 and 3113 are both listening locally
resource: agentmemory://observation/obs_mxubrx0p_75a72e181fd0
tags: ["local service listener", "agentmemory", "port diagnostics", "commandrun"]
timestamp: 2026-12-19T11:19:50.761419+00:00
source: agentmemory
session_id: local-fd9d47451b3d7b443d8adefb63913d1101c9989200abdc9a7dd578c0126c959b
importance: 4
confidence: 1
---
# Summary

A diagnostic command found an "iii" process listening on port 3111 and a Node process listening on port 3113, with no matching launchd agent. Configuration references point to localhost:3111 in Kilo's config and a commented environment file entry.

## Facts
- Process "iii" (PID 62674) is listening on 127.0.0.1:3111.
- Process "node" (PID 63273) is listening on 127.0.0.1:3113.
- No launchd entry matched "agentmemory".
- /Users/davec/.config/kilo/kilo.jsonc line 393 sets AGENTMEMORY_URL to http://localhost:3111.
- /Users/davec/.agentmemory/.env line 126 has a commented-out AGENTMEMORY_URL=http://localhost:3111 entry.

## Concepts
- local service listener
- agentmemory
- port diagnostics

## Files
- `/Users/davec/.config/kilo/kilo.jsonc`
- `/Users/davec/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
