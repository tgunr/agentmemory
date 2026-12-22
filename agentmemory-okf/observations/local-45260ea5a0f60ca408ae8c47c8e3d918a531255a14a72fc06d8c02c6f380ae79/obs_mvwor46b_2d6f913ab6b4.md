---
type: CommandRun
title: Hermes environment and process chain inspection
description: Terminal listing HERMES env vars and parent process lineage
resource: agentmemory://observation/obs_mvwor46b_2d6f913ab6b4
tags: ["Hermes agent", "environment variables", "process tree", "macOS", "osascript", "hermes-snap", "commandrun"]
timestamp: 2026-10-31T17:39:16.064169+00:00
source: agentmemory
session_id: local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
importance: 4
confidence: 1
---
# Summary

The terminal command inspected Hermes-related environment variables and traced the calling process lineage. It revealed a Hermes-supervised agent session running under osascript with Python and bash children, executing a temporary hermes-snap script from /var/folders/. Numerous flags indicate media trust, exec ask, dump requests, and supervised child modes are active.

## Facts
- HERMES_MEDIA_TRUST_RECENT_FILES=1
- HERMES_EXEC_ASK=1
- HERMES_SESSION_USER_ID=uid:501
- AI_AGENT=hermes-agent
- HERMES_DUMP_REQUESTS=1
- HERMES_SUPERVISED_CHILD=1
- HERMES_AGENT_NOTIFY_INTERVAL=180
- HERMES_LOCAL_PASSWORD=*** (masked)
- HERMES_SESSION_CHAT_ID=local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
- HERMES_SESSION_ID=local-45260ea5a0f60ca408ae8c47c8e3d918a531255a14a72fc06d8c02c6f380ae79
- HERMES_SESSION_PLATFORM=local
- HERMES_AGENT=true
- HERMES_TURN_LEASE_TIMEOUT=5
- HERMES_QUIET=1
- PWD=/Users/davec/.hermes/hermes-agent
- HERMES_REAL_HOME=/Users/davec
- Process chain: osascript (PID 41020) -> python3 (PID 41021) -> python3 (PID 41046) -> bash (PID 76846)
- Bash runs /var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-snap-c47b0cd8a931.sh
- Root parent is PID 1 via /usr/bin/osascript -l JavaScript

## Concepts
- Hermes agent
- environment variables
- process tree
- macOS
- osascript
- hermes-snap

## Files
- `/Users/davec/.hermes/hermes-agent`
- `/var/folders/hl/ls4hd0dx283_3btyvcf3wgt40000gn/T/hermes-snap-c47b0cd8a931.sh`
- `/Users/davec/.hermes/tools/python-3.14.9+202****1021-darwin-arm64/bin/python3`

_Importance: 4 · Confidence: 1_
