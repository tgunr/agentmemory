---
type: Error
title: Terminal command timeout
description: himalaya envelope list command failed due to 120s timeout
resource: agentmemory://observation/obs_mxo7rujf_8cdf57d45987
tags: ["CLI timeout", "himalaya envelope list", "exit code 124", "error"]
timestamp: 2026-12-15T04:41:12.027375+00:00
source: agentmemory
session_id: local-bdd11de7cfbbba71aae209a4c6343598f2a5b662917e6de18542865dfff8a9b1
importance: 3
confidence: 1
---
# Summary

The attempt to list envelopes using the Himalaya CLI timed out after 120 seconds. The command failed to return results within the allocated timeframe, suggesting the operation is too heavy for the current timeout setting.

## Facts
- Command: himalaya envelope list --account default --page 1 --page-size 20 --json 2&>1 | head -c 20000; echo; echo EXIT:${PIPESTATUS[0]:-$?}
- Exit code: 124 (timeout)
- Timeout limit reached: 120s

## Concepts
- CLI timeout
- himalaya envelope list
- exit code 124

_Importance: 3 · Confidence: 1_
