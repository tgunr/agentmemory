---
type: CommandRun
title: Hermes session transfer command blocked due to missing user consent
description: Terminal command timed out at 40 seconds with exit code -1
resource: agentmemory://observation/obs_mtcndnch_1ce58bd101eb
tags: ["session transfer", "Hermes profile state", "user consent", "command timeout", "commandrun"]
timestamp: 2026-08-28T07:45:59.918416+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

A terminal command was blocked and timed out while attempting to transfer Hermes session state between two profiles (cc and ai). The command copied state.db files, executed transfer_session.py, and cleaned up temporary directories, but execution was halted because the user had not consented to the action. No further destructive or irreversible action should be taken until the user responds.

## Facts
- Command attempted to transfer Hermes session state between cc and ai profiles using state.db files
- Executed transfer_session.py with session ID 20260827_140129_357ad6 and temp profile dirs _tmp_transfer_dst and _tmp_transfer_src
- Command timed out after 40 seconds; exit code -1; status blocked
- Blocked because user did not consent; instructed not to retry, rephrase, or attempt same outcome via different command
- Temporary source and destination directories under ~/.hermes/profiles were removed during cleanup

## Concepts
- session transfer
- Hermes profile state
- user consent
- command timeout

## Files
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/profiles/ai/state.db`
- `/Users/davec/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`

_Importance: 5 · Confidence: 1_
