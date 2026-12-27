---
type: discovery
title: Server CLI triage: silent starts, buffered banners, unsafe --stop
description: Read of service-debugging skill reference documenting durable diagnosis techniques
resource: agentmemory://observation/obs_muop7dh3_67c4c5d669b2
tags: ["stdout buffering", "PYTHONUNBUFFERED", "flush=True", "health probe", "ps substring matching", "--stop safety", "Python 3.10 union types", "venv interpreter", "discovery"]
timestamp: 2026-09-30T22:50:02.869031+00:00
source: agentmemory
session_id: 20260930_153322_2fbd67
importance: 5
confidence: 1
---
# Summary

The skill reference documented why a long-lived server CLI can look hung while actually healthy, with all three defects reproduced on hermes dashboard. It explained stdout buffering hiding the URL, the need to use the project interpreter, and the risk of substring-based process discovery for --stop. This matters because it provides a safe triage order and warns against destructive actions on shared machines.

## Facts
- Worked case: hermes dashboard v0.20.0 appeared to hang ~90s with zero output, but was healthy and listening within ~5 seconds.
- Python block-buffers stdout when it is a pipe and line-buffers only on a TTY; a banner printed without flush stays buffered, is never filled, and is discarded on SIGTERM, producing a URL-less silent hang.
- One-shot diff: piped default run produced 33 bytes (banner missing), while PYTHONUNBUFFERED=1 produced 75 bytes with the sentinel plus "Hermes Web UI -> http://127.0.0.1:9212".
- Codebase tell in the worked case: web_server.py:18169 flushed HERMES_DASHBOARD_READY while line 18176 printed the human banner without it; the fix is a one-argument flush=True addition.
- Guidance: do not "fix" a service a health probe calls healthy; fix the reporting instead, and probe the port with curl /api/health before reading source.
- To exercise service modules, use the project's own interpreter, not PATH python3; a stale interpreter fails at parse time with TypeError: unsupported operand type(s) for |: 'types.GenericAlias' and 'NoneType' (Python < 3.10 meeting set[int] | None), mimicking a real bug.
- Resolve the real binary from the live process via ps -p <pid> -o command= or the venv it was launched from.
- Server CLIs that locate processes by substring-matching ps output are unsafe: failure mode A matches without ownership, e.g. PID 76169 was a bash wrapper shell with runtime=('dashboard','127.0.0.1',9119) and port_listening=True but was not a server; any cmdline containing the words qualifies, including wrapper shells, agent tool invocations, the --status call itself, and a chat session discussing the service.
- Failure mode B is asymmetric filters between status and stop (truncated in source). Never run a destructive --stop on a shared machine until the target set is audited read-only.

## Concepts
- stdout buffering
- PYTHONUNBUFFERED
- flush=True
- health probe
- ps substring matching
- --stop safety
- Python 3.10 union types
- venv interpreter

## Files
- `references/server-cli-silent-start-and-stop-safety.md`
- `web_server.py`

_Importance: 5 · Confidence: 1_
