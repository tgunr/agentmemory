---
type: CommandRun
title: Search for tag merging logic in server.py
description: Investigating how merge_tags and axes are used in the server implementation
resource: agentmemory://observation/obs_muqho4f4_f996d84638df
tags: ["tag merging", "sidecar files", "metadata synchronization", "axes metadata", "commandrun"]
timestamp: 2026-10-02T04:54:39.709686+00:00
source: agentmemory
session_id: 20261001_234813_608314
importance: 5
confidence: 1
---
# Summary

The user searched for usages of tag merging and axis-related logic within imgtagplus/server.py. This reveals how sidecar data and written tags are consolidated and how axis metadata is retrieved.

## Facts
- merge_tags is called on line 372 (written), 378 (sidecar), 451, and 478.
- The code accesses the ["axes"] key from the result of merge_tags(sidecar).
- imgtagplus/tags.py exports merge_tags, normalize_key, and validate_axis_key into imgtagplus/server.py.

## Concepts
- tag merging
- sidecar files
- metadata synchronization
- axes metadata

## Files
- `imgtagplus/server.py`
- `imgtagplus/tags.py`

_Importance: 5 · Confidence: 1_
