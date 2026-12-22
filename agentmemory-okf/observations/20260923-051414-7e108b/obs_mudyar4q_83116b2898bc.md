---
type: CommandRun
title: Kilo model list and beta/balanced keyword scan
description: Ran grep on /tmp/kilo_llms.txt and queried https://api.kilo.ai/api/gateway/models
resource: agentmemory://observation/obs_mudyar4q_83116b2898bc
tags: ["model routing", "auto model selection", "Kilo API gateway", "beta features", "commandrun"]
timestamp: 2026-09-23T10:19:09.142395+00:00
source: agentmemory
session_id: 20260923_051414_7e108b
importance: 4
confidence: 1
---
# Summary

Scanned local documentation and the live Kilo gateway API for beta and balanced model references. Found seven auto/beta/balanced routing models including kilo-auto/balanced and openrouter/auto-beta, confirming available model selection options for the agent.

## Facts
- grep found inception/mercury-coder-small-beta at line 1752 of /tmp/kilo_llms.txt
- Document mentions Kilo Code review styles: Strict, Balanced, Lenient, and limited beta with review capacity throttling
- curl saved model list from https://api.kilo.ai/api/gateway/models to /tmp/kilo_models.json
- API returned 391 models total
- Models matching auto/beta/balanced: kilo-auto/efficient, kilo-auto/free, openrouter/auto-beta, openrouter/auto, kilo-auto/frontier, kilo-auto/balanced, kilo-auto/small

## Concepts
- model routing
- auto model selection
- Kilo API gateway
- beta features

## Files
- `/tmp/kilo_llms.txt`
- `/tmp/kilo_models.json`

_Importance: 4 · Confidence: 1_
