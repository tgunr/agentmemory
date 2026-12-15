---
type: Search
title: Search Files for Process(es) Running
description: Search of /Users/davec/.hermes/hermes-agent/hermes_cli for patterns related to process(es) running
resource: agentmemory://observation/obs_msrcl83h_66e810c9499d
tags: ["process(es) running", "search"]
timestamp: 2026-08-13T10:00:47.926037+00:00
source: agentmemory
session_id: 20260813_045428_e116af
importance: 4
confidence: 1
---
# Summary

The search found 224 matches in three files: status.py (including function _estop_status_line()), console_engine.py (def _is_status_footer_rule()), and proxy_cli.py (lines related to process(es) running). The pattern focused on process(es) running and functions involving stop/status/iter procedures.

## Facts
- context: 6
- limit: 40
- path: /Users/davec/.hermes/hermes-agent/hermes_cli
- pattern: process\\(es\\) running|def .*(_stop_|_status_|find.*server.*proc|iter_.*proc)

## Concepts
- process(es) running

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli`

_Importance: 4 · Confidence: 1_
