---
type: CommandRun
title: kilo debug agent compaction and title configuration
description: Inspected two system agent prompts via kilo debug CLI
resource: agentmemory://observation/obs_mujtu6mb_12c2a97f01ff
tags: ["agent system prompt", "kilo debug agent CLI", "context compaction", "title generation", "commandrun"]
timestamp: 2026-09-27T13:00:54.655967+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 3
confidence: 1
---
# Summary

Inspected the compaction and title agent configurations exposed by the kilo debug agent CLI. The compaction agent is a hidden primary mode that summarizes older conversation context, while the title agent generates brief thread titles. Both run on the apple-fm system model with full tool denial permissions.

## Facts
- Ran `kilo debug agent compaction` and `kilo debug agent title`, filtering INFO lines
- compaction agent: mode=primary, native=true, hidden=true, providerID=apple-fm, modelID=system, all tools (bash, read, glob, grep) set to false/invalid
- compaction prompt defines anchored context summarization assistant for coding sessions
- title agent: mode=primary, native=true, hidden=true, temperature=0.5, providerID=apple-fm, modelID=system
- title prompt instructs title-only output ≤50 characters, single line, matching user language
- Both agents have permission block: permission=*, action=deny, pattern=*

## Concepts
- agent system prompt
- kilo debug agent CLI
- context compaction
- title generation

## Files
- `kilo debug agent compaction`
- `kilo debug agent title`

_Importance: 3 · Confidence: 1_
