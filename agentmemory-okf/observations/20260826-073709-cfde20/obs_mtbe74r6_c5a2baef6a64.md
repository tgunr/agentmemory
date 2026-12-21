---
type: file_edit
title: Add self-noise filtering to python-examine snapshot script
description: Skip the snapshot script's own process rows from its python process listing
resource: agentmemory://observation/obs_mtbe74r6_c5a2baef6a64
tags: ["self-noise filtering", "process snapshot", "process listing", "python-examine skill", "RSS memory reporting", "file_edit"]
timestamp: 2026-08-27T10:41:13.109009+00:00
source: agentmemory
session_id: 20260826_073709_cfde20
importance: 4
confidence: 1
---
# Summary

The snapshot.py script in the python-examine skill lists python processes by parsing rows of (pid, rss, command), but it was picking up its own invocation, creating self-noise in the report. Two substring checks were added so the script skips both its own path and the bash -c wrapper line. Lint passed cleanly.

## Facts
- Edited /Users/davec/.hermes/skills/macos/python-examine/scripts/snapshot.py in replace mode.
- After the existing "python" substring filter, two new skip conditions were added before rows.append((pid, rss, p[2])).
- Condition 1: skip if "python-examine/scripts/snapshot.py" is in p[2] (the script itself).
- Condition 2: skip if "eval 'python3 ~/.hermes/skills/macos/python-examine" is in p[2] (the bash -c wrapper).
- Comment added: "Skip the snapshot script itself and its bash -c wrapper (self-noise)".
- Lint status: ok.
- Process rows are tuples of (pid, rss, command).

## Concepts
- self-noise filtering
- process snapshot
- process listing
- python-examine skill
- RSS memory reporting

## Files
- `/Users/davec/.hermes/skills/macos/python-examine/scripts/snapshot.py`

_Importance: 4 · Confidence: 1_
