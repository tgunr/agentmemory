---
type: CommandRun
title: Hermes CLI returns OK on test prompt
description: Terminal command using moa provider and free-mix model
resource: agentmemory://observation/obs_mtk5t5dv_47a0fe08a34b
tags: ["hermes CLI", "moa provider", "free-mix model", "LLM inference", "commandrun"]
timestamp: 2026-09-02T13:56:19.455732+00:00
source: agentmemory
session_id: 20260902_080338_bb0260
importance: 2
confidence: 1
---
# Summary

The hermes CLI was invoked with a simple prompt to verify LLM connectivity. It returned "OK" with exit code 0 using the moa provider and free-mix model, confirming successful inference.

## Facts
- Command: hermes -z "Say the word OK only." --provider moa -m free-mix 2&>1 | tail -60
- Output: OK
- Exit code: 0
- Error: null

## Concepts
- hermes CLI
- moa provider
- free-mix model
- LLM inference

_Importance: 2 · Confidence: 1_
