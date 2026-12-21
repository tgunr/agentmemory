---
type: Error
title: Terminal command failed due to backgrounding syntax
description: Attempted to run fm serve with & background operator
resource: agentmemory://observation/obs_mufo3mv5_7f3cafaac801
tags: ["terminal command execution", "background process management", "error"]
timestamp: 2026-09-24T15:09:13.214336+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 3
confidence: 1
---
# Summary

The user tried to start a service by running "fm serve &" in the terminal, but the tool does not support shell backgrounding with the '&' operator. The system returned an error instructing to use the background=true parameter instead, and to add notify_on_complete=true for bounded jobs before running health checks and tests.

## Facts
- Command attempted: fm serve &
- Error: Foreground command uses '&' backgrounding
- Required fix: Use terminal(command="<cmd>", background=true) without the '&' character
- Suggested parameter: notify_on_complete=true for bounded jobs
- Next step: Run health checks and tests in follow-up terminal calls

## Concepts
- terminal command execution
- background process management

_Importance: 3 · Confidence: 1_
