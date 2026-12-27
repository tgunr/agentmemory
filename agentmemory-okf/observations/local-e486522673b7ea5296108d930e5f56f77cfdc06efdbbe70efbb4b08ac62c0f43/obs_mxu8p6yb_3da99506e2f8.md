---
type: Error
title: Terminal command rejected for shell background wrappers
description: post_tool_call hook observed failed terminal execution
resource: agentmemory://observation/obs_mxu8p6yb_3da99506e2f8
tags: ["terminal background process", "Hermes process tracking", "nohup setsid disown", "error"]
timestamp: 2026-12-19T09:53:44.819642+00:00
source: agentmemory
session_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43
importance: 5
confidence: 1
---
# Summary

A terminal command was rejected because it used shell-level background wrappers (setsid, nohup, and &) to run a Python memory script detached from the terminal. Hermes requires background processes to be launched via terminal(command="<cmd>", background=true, notify_on_complete=true) so it can track the process lifecycle. The command must be re-sent without nohup/setsid/& wrappers, with readiness checks and tests run in separate commands.

## Facts
- Tool: terminal, task_id: local-e486522673b7ea5296108d930e5f56f77cfdc06efdbbe70efbb4b08ac62c0f43, tool_call_id: call_ec674910871bf3778b2c55e0
- Attempted command: cd /home/davec && setsid nohup python3 ~/.hermes/scripts/okf_to_agentmemory.py --bundle ~/data/okf/bundle >> ~/data/okf/nightly.log 2>&1 < /dev/null & sleep 3; pgrep -af 'okf_to_agentmemory.py --bundle' | grep -v pgrep | cut -c1-100; tail -2 ~/data/okf/nightly.log
- Error message: Foreground command uses shell-level background wrappers (nohup/disown/setsid). Re-send WITHOUT the wrapper as terminal(command="<cmd>", background=true, notify_on_complete=true) so Hermes tracks the process.
- Duration: 10 ms, exit_code: -1, status: error

## Concepts
- terminal background process
- Hermes process tracking
- nohup setsid disown

## Files
- `~/.hermes/scripts/okf_to_agentmemory.py`
- `~/data/okf/bundle`
- `~/data/okf/nightly.log`

_Importance: 5 · Confidence: 1_
