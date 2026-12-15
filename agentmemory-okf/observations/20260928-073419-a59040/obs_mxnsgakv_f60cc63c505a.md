---
type: CommandRun
title: Search for cron.submit occurrences
description: Using grep to locate cron job submission logic in the gateway
resource: agentmemory://observation/obs_mxnsgakv_f60cc63c505a
tags: ["cron job submission", "RPC dispatch", "async method implementation", "commandrun"]
timestamp: 2026-12-14T21:32:18.703632+00:00
source: agentmemory
session_id: 20260928_073419_a59040
importance: 4
confidence: 1
---
# Summary

The user searched for references to "cron.submit" to understand how cron jobs are submitted within the gateway. The search identified the implementation of the cron_submit method and its registration in session_controls.py.

## Facts
- grep found matches in session_controls.py and session_authorities.py
- session_controls.py lines 292 and 484 contain 'cron.submit' and the 'cron_submit' async method
- session_authorities.py line 332 mentions owner-side handlers for cron submit

## Concepts
- cron job submission
- RPC dispatch
- async method implementation

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/session_controls.py`
- `/Users/davec/.hermes/hermes-agent/gateway/session_authorities.py`

_Importance: 4 · Confidence: 1_
