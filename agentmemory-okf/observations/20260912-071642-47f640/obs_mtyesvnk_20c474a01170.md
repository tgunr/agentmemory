---
type: CommandRun
title: Verified kilo_usage session switching logic
description: Tested active session detection using a scratch copy of the SQLite state database
resource: agentmemory://observation/obs_mtyesvnk_20c474a01170
tags: ["active session detection", "SQLite state database", "kilo usage tracking", "model provider identity", "session token counts", "scratch database simulation", "commandrun"]
timestamp: 2026-09-12T13:16:49.853348+00:00
source: agentmemory
session_id: 20260912_071642_47f640
importance: 5
confidence: 1
---
# Summary

The agent verified that kilo_usage.py correctly resolves the most recently active session from SQLite by running a controlled switch simulation on a temporary database copy. The test confirmed two open sessions resolve to different kilo model configurations and that token retrieval returns the expected counts.

## Facts
- Loaded /Users/davec/.hermes/scripts/kilo_usage.py via importlib and used get_active_session_id, get_session_identity, and get_session_tokens.
- Real current session detected as 20260912_071642_47f640 with model/provider kilo-auto/efficient (kilocode).
- Simulated switching by copying /Users/davec/.hermes/state.db to a temp SQLite file, setting the other session's last_activity_at to time.time()+1000, and pointing ku.STATE_DB at the copy.
- Simulated session 20260911_132154_aa1192 was then detected with model/provider kilo-auto/balanced (kilocode) and tokens (71870, 6162).
- The execute_code call completed successfully in 13.59 seconds with no tool calls made.

## Concepts
- active session detection
- SQLite state database
- kilo usage tracking
- model provider identity
- session token counts
- scratch database simulation

## Files
- `/Users/davec/.hermes/scripts/kilo_usage.py`
- `/Users/davec/.hermes/state.db`

_Importance: 5 · Confidence: 1_
