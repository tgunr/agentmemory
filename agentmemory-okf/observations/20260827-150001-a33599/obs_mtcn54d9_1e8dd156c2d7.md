---
type: CommandRun
title: Hermes session transfer failed: target database not found
description: Terminal command attempted to copy session '20260827_140129_357ad6' between test profiles
resource: agentmemory://observation/obs_mtcn54d9_1e8dd156c2d7
tags: ["session transfer", "Hermes profiles", "database migration", "set -e error handling", "commandrun"]
timestamp: 2026-08-28T07:39:22.072730+00:00
source: agentmemory
session_id: 20260827_150001_a33599
importance: 5
confidence: 1
---
# Summary

A terminal command attempted to transfer a Hermes session between two test profiles using a Python transfer script. The operation failed because the target state.db did not exist at /Users/davec/.hermes/profiles/_transfer_test_dst/state.db, causing the script to exit with code 1. Because set -e was enabled, the cleanup commands at the end of the chain likely did not run, potentially leaving temp files and test profile directories behind.

## Facts
- Command used set -e and copied /Users/davec/.hermes/profiles/cc/state.db and /Users/davec/.hermes/profiles/ai/state.db to temp files before running transfer_session.py
- Python script path: /Users/davec/.hermes/skills/rare/session-transfer/scripts/transfer_session.py
- Transfer target session '20260827_140129_357ad6' to profile '_transfer_test_dst' from '_transfer_test_src'
- ERROR: Target database not found at /Users/davec/.hermes/profiles/_transfer_test_dst/state.db
- Exit code: 1, error: null
- With set -e, subsequent cleanup (rm -f, rmdir) likely did not execute after the Python failure

## Concepts
- session transfer
- Hermes profiles
- database migration
- set -e error handling

## Files
- `/Users/davec/.hermes/skills/rare/session-transfer/scripts/transfer_session.py`
- `/Users/davec/.hermes/profiles/cc/state.db`
- `/Users/davec/.hermes/profiles/ai/state.db`
- `/Users/davec/.hermes/profiles/_transfer_test_dst/state.db`

_Importance: 5 · Confidence: 1_
