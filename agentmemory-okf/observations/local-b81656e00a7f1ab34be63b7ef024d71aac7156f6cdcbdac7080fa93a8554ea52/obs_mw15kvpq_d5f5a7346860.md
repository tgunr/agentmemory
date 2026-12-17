---
type: CommandRun
title: Test scoring engine with mock contact and messages
description: Verifying warden.scoring logic using a Python one-liner
resource: agentmemory://observation/obs_mw15kvpq_d5f5a7346860
tags: ["risk scoring", "bot detection heuristics", "pattern matching", "machine-regular reply timing", "commandrun"]
timestamp: 2026-11-03T20:41:23.336697+00:00
source: agentmemory
session_id: local-b81656e00a7f1ab34be63b7ef024d71aac7156f6cdcbdac7080fa93a8554ea52
importance: 5
confidence: 1
---
# Summary

The user executed a Python script to validate the `scoring.analyze` function in the `warden` package. It successfully demonstrated the ability to flag suspicious accounts based on a combination of metadata (age, photo, latency) and message patterns (links, crypto bait).

## Facts
- Mock Contact ID '777' created with account age of 2 days and low reply latency variance (sd=0.01s).
- Scoring results range from 0.67 to 0.87 based on message content and profile metadata.
- Heuristics detected include: machine-looking usernames, bait phrasing (crypto/usdt), cold links, and machine-regular reply timing.

## Concepts
- risk scoring
- bot detection heuristics
- pattern matching
- machine-regular reply timing

## Files
- `warden/models.py`
- `warden/scoring.py`

_Importance: 5 · Confidence: 1_
