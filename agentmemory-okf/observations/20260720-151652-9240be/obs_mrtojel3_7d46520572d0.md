---
type: CommandRun
title: Inspect session JSON summary structure
description: Terminal command to analyze /tmp/sess.json
resource: agentmemory://observation/obs_mrtojel3_7d46520572d0
tags: ["session memory", "JSON structure inspection", "commandrun"]
timestamp: 2026-07-20T20:31:08.413333+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 3
confidence: 1
---
# Summary

A Python one-liner loaded /tmp/sess.json and reported that 69 of 114 sessions contain a summary. Each summary is a dict with keys such as concepts, createdAt, filesModified, and keyDecisions, indicating a structured session-memory format.

## Facts
- File inspected: /tmp/sess.json
- Total sessions: 114
- Sessions with summary: 69
- Summary type in sample: dict
- Summary dict keys include: concepts, createdAt, filesModified, keyDecisions
- Sample summary concepts: ['system hooks', 'post_tool_call', 'missing telemetry']
- Exit code: 0

## Concepts
- session memory
- JSON structure inspection

## Files
- `/tmp/sess.json`

_Importance: 3 · Confidence: 1_
