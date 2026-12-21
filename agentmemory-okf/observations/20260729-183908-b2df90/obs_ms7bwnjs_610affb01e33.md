---
type: Observation
title: Memory add rejected: auto-bump commit guideline
description: Memory at 1,972/2,200 chars; a 332-char entry would exceed the limit
resource: agentmemory://observation/obs_ms7bwnjs_610affb01e33
tags: ["agentmemory-okf mirror", "auto-bump commits", "commit history summarization", "memory consolidation", "observation"]
timestamp: 2026-07-30T09:46:18.032992+00:00
source: agentmemory
session_id: 20260729_183908_b2df90
importance: 4
confidence: 1
---
# Summary

A memory add was attempted to record a guideline about ignoring daily auto-bump mirror commits when summarizing commit history. It was rejected due to the 2,200-character memory limit, so the agent must merge overlapping entries or remove stale ones and retry the add in the same turn.

## Facts
- agentmemory-okf OKF mirror daily auto-bump commits (e.g. "chore: bump agentmemory-okf OKF mirror 2026-07-27") are metadata reflections, not real work.
- Do not quote auto-bump commits as evidence the user was "working on" the bumped thing.
- When summarizing recent commit history, skip these auto-bump commits and reference the most recent substantive commit instead.
- The add failed because memory is at 1,972/2,200 chars; a 332-char addition would exceed the cap, so consolidation via 'replace' or 'remove' is required before retrying.

## Concepts
- agentmemory-okf mirror
- auto-bump commits
- commit history summarization
- memory consolidation

_Importance: 4 · Confidence: 1_
