---
type: CommandRun
title: Grep Vercel references in freefall source
description: Terminal command searching src/freefall for Vercel AI Gateway code references
resource: agentmemory://observation/obs_mxw0ydql_26f7ef09988f
tags: ["code search", "grep", "Vercel AI Gateway", "freefall", "commandrun"]
timestamp: 2026-12-20T15:52:28.941539+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 3
confidence: 1
---
# Summary

A terminal command searched the freefall codebase for Vercel-related references while excluding specific files, finding matches across openai_compatible.py, dispatch.py, cli.py, and redact.py. The command also tailed a pytest baseline log showing early test progress. The search completed successfully with exit code 0.

## Facts
- Command searched src/freefall Python files for "vercel" or "Vercel", excluding providers/vercel.py, catalog.py, config.py, providers/__init__
- Matches found in openai_compatible.py:63, dispatch.py:224, cli.py lines 390/404/405/806/1410/1515/1517, redact.py:104
- cli.py references include vendor mapping, env var AI_GATEWAY_API_KEY, choices for --provider, model list docstring, and models subparser
- pytest baseline log tail shows test progress at 2%-4%
- Command exit code 0, no error, status ok

## Concepts
- code search
- grep
- Vercel AI Gateway
- freefall

## Files
- `/Users/davec/Work/freefall/src/freefall/providers/openai_compatible.py`
- `/Users/davec/Work/freefall/src/freefall/server/dispatch.py`
- `/Users/davec/Work/freefall/src/freefall/cli.py`
- `/Users/davec/Work/freefall/src/freefall/redact.py`
- `/tmp/ff-pytest-baseline.log`

_Importance: 3 · Confidence: 1_
