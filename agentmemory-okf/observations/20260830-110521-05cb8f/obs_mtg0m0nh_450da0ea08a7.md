---
type: CommandRun
title: Session summary coverage audit of am-sessions.json
description: Measured how many of 1713 sessions have observations and a real titled summary
resource: agentmemory://observation/obs_mtg0m0nh_450da0ea08a7
tags: ["session memory store", "observation count", "summary coverage audit", "agentmemory", "commandrun"]
timestamp: 2026-08-30T16:19:43.943937+00:00
source: agentmemory
session_id: 20260830_110521_05cb8f
importance: 5
confidence: 1
---
# Summary

The agent audited the agent-memory session store at /tmp/am-sessions.json to quantify summary-generation coverage. Nearly all sessions have observations (1665/1713) but only 56 have a genuine titled summary, revealing a large gap in summarization/titling. Coverage is concentrated in a few project paths, dominated by /Users/davec/.hermes.

## Facts
- Audited /tmp/am-sessions.json (key "sessions") with an inline python3 script; exit code 0
- total sessions: 1713
- sessions with observations (observationCount > 0): 1665
- sessions with a real titled summary: only 56
- Title filter excludes missing/None titles, titles starting with "Empty", and any title containing "System Hook"
- Distribution of titled sessions by project: 30 /Users/davec/.hermes, 15 /Volumes/davec, 8 /Volumes/AI/agentmemory, 3 /Users/davec
- Summary field is expected to be a dict containing a "title" key

## Concepts
- session memory store
- observation count
- summary coverage audit
- agentmemory

## Files
- `/tmp/am-sessions.json`

_Importance: 5 · Confidence: 1_
