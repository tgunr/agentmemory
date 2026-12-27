---
type: CommandRun
title: Disk usage audit command timed out
description: Terminal command exceeded 420s timeout
resource: agentmemory://observation/obs_mt93okck_c4dd8d0c1f2b
tags: ["disk usage audit", "timeout handling", "HuggingFace cache", "commandrun"]
timestamp: 2026-08-25T20:11:18.399475+00:00
source: agentmemory
session_id: 20260825_145114_b2f55c
importance: 3
confidence: 1
---
# Summary

A compound disk-usage audit command was run to inventory HuggingFace cache, turboquant converted models, and ollama models, plus verify HF public fetch. It exceeded the 420-second timeout and produced no output, likely due to du traversing very large model directories. The audit needs to be broken into smaller, targeted commands with timeouts or depth limits.

## Facts
- Command checked du -sh on HuggingFace hub cache models, turboquant converted models, ollama models, and curl to HF public endpoint
- Execution timed out after 420.0 seconds with no output returned
- Likely cause: large directory trees (HF cache / ollama) causing du to take too long

## Concepts
- disk usage audit
- timeout handling
- HuggingFace cache

_Importance: 3 · Confidence: 1_
