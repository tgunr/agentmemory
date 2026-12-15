---
type: CommandRun
title: List Hermes models
description: Attempting to list available models via hermes CLI
resource: agentmemory://observation/obs_mufmb3o9_7b69c53ada19
tags: ["CLI model management", "hermes", "commandrun"]
timestamp: 2026-09-24T14:19:02.358914+00:00
source: agentmemory
session_id: 20260924_091419_9cba88
importance: 2
confidence: 1
---
# Summary

The user attempted to list available models using the hermes CLI tool. Although the command executed successfully without error, it returned no output, suggesting no models are currently registered or the list is empty.

## Facts
- Command executed: hermes model list 2>/dev/null | head -60
- Command exited with code 0
- Command returned empty output

## Concepts
- CLI model management
- hermes

_Importance: 2 · Confidence: 1_
