---
type: file_edit
title: Add cursor-based pagination to session fetching in am_to_basic_memory.py
description: Patch to /home/davec/.hermes/scripts/am_to_basic_memory.py to prevent OOM on ~11k sessions
resource: agentmemory://observation/obs_my1cze62_c19ec2fb4bd0
tags: ["cursor-based pagination", "OOM prevention", "heap limit", "AgentMemory API", "file_edit"]
timestamp: 2026-12-24T09:28:02.426052+00:00
source: agentmemory
session_id: local-29e64b662543a6672c5300472f5822814b2d84365982ebaf92b4684cd4309cf5
importance: 6
confidence: 1
---
# Summary

A patch added cursor-based pagination to fetch_sessions() and made the HTTP timeout configurable in _get(). The change addresses an OOM crash where loading all ~11k sessions at once exceeded the 4GB AM node worker heap limit. Paged requests of 500 sessions stay under 1MB and take about 16s each, with a 1000-page safety cap.

## Facts
- Modified _get() to accept a timeout parameter (default 120s, previously hardcoded 60s)
- Added fetch_sessions(secret, page_size=500) with cursor-based pagination over /agentmemory/sessions
- Pagination prevents OOM: loading all ~11k sessions at once grew the AM node worker heap to its 4GB limit (FATAL ERROR: Reached heap limit)
- Paged requests keep responses under 1MB (~16s per 500 sessions)
- Safety limit of 1000 pages raises RuntimeError on pagination runaway
- Patch applied successfully; lint status ok

## Concepts
- cursor-based pagination
- OOM prevention
- heap limit
- AgentMemory API

## Files
- `/home/davec/.hermes/scripts/am_to_basic_memory.py`

_Importance: 6 · Confidence: 1_
