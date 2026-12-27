---
type: CommandRun
title: Hermes substitution verification script executed
description: Ran python3 /tmp/hermes-verify-subst.py to test prompt variable substitution across quoting styles
resource: agentmemory://observation/obs_mtokutob_b635884dc564
tags: ["shell variable substitution", "prompt templating", "$@ parameter expansion", "Hermes agent framework", "commandrun"]
timestamp: 2026-09-05T16:08:36.534932+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 6
confidence: 1
---
# Summary

The verification script tests how prompt variable substitution behaves under different shell quoting styles. Three styles (double-quoted, single-quoted, bare) all pass with exactly 3 tokens and intact prompts. The $@ form fails, emitting 6 raw tokens instead of performing proper substitution, suggesting the substitution mechanism does not handle $@ parameter expansion correctly.

## Facts
- Command: python3 /tmp/hermes-verify-subst.py, exit code 0
- Double-quoted test: 3 tokens, prompt intact, no leftover placeholder, result OK
- Single-quoted test: 3 tokens, prompt intact, no leftover placeholder, result OK
- Bare test: 3 tokens, prompt intact, no leftover placeholder, result OK
- $@ form test: 6 tokens (['python3', '~/.hermes/scripts/am.py', 'search', 'my', 'query', 'here']), result FAIL
- The $@ form produces literal token expansion instead of substituted prompt, indicating a substitution bug or limitation

## Concepts
- shell variable substitution
- prompt templating
- $@ parameter expansion
- Hermes agent framework

## Files
- `/tmp/hermes-verify-subst.py`

_Importance: 6 · Confidence: 1_
