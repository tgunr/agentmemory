---
type: CommandRun
title: Located sS5 summarizer prompt usage in kilo-strings.txt
description: Python regex search for sS5 references in /tmp/kilo-strings.txt
resource: agentmemory://observation/obs_mujts9ev_be9e791b9100
tags: ["anchored context summarization", "system prompt", "compaction mode", "kilo-strings.txt", "commandrun"]
timestamp: 2026-09-27T12:59:24.962653+00:00
source: agentmemory
session_id: 20260927_073430_e2753c
importance: 5
confidence: 1
---
# Summary

A Python script searched /tmp/kilo-strings.txt for occurrences of sS5 to find where the summarizer prompt is used. Two references were found: one defining the anchored context summarization system prompt, and another assigning it as the system prompt for a hidden compaction mode with restrictive permissions.

## Facts
- sS5 appears at byte offset 15221761 as the definition: "You are an anchored context summarization assistant for coding sessions."
- sS5 appears at byte offset 15228202 assigned as D.system for a hidden "compaction" tool/mode
- The compaction entry merges permissions with a deny-all rule [{action:"*",resource:"*",effect:"deny"}]

## Concepts
- anchored context summarization
- system prompt
- compaction mode
- kilo-strings.txt

## Files
- `/tmp/kilo-strings.txt`

_Importance: 5 · Confidence: 1_
