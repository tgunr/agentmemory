---
type: file_edit
title: Changed exception handler in amazon_harvest_all.py to break instead of raise
description: /tmp/amazon_harvest_all.py
resource: agentmemory://observation/obs_my1h4zgt_c8769a06cedd
tags: ["exception handling", "Python", "patch", "file_edit"]
timestamp: 2026-12-24T11:24:21.773935+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 5
confidence: 1
---
# Summary

A patch edited the except block in /tmp/amazon_harvest_all.py to treat order history parse failures as end-of-year conditions, replacing the previous raise-and-close behavior with a break statement. The change prevents browser closure and exception propagation when parsing finds no orders.

## Facts
- Modified /tmp/amazon_harvest_all.py exception handler around order history parsing
- Old behavior: logged PARSE ERROR, closed browser, and raised exception
- New behavior: logs parse found no orders message and breaks loop
- Patch applied successfully with lint status ok, duration 269ms

## Concepts
- exception handling
- Python
- patch

## Files
- `/tmp/amazon_harvest_all.py`

_Importance: 5 · Confidence: 1_
