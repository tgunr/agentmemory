---
type: Search
title: Search found agentmemory permanent server config in apply_classify.py
description: Pattern preserve|agentmemory|KEEP matched 3 locations in classify/scripts/apply_classify.py
resource: agentmemory://observation/obs_mu77vmlz_d103215c49a3
tags: ["agentmemory", "permanent servers", "apply classification", "server preservation", "search"]
timestamp: 2026-09-18T17:12:56.373531+00:00
source: agentmemory
session_id: 20260830_105235_9cc2d6
importance: 4
confidence: 1
---
# Summary

A file search for preservation-related patterns located three references in apply_classify.py, revealing that agentmemory is configured as a permanent server that apply operations must never disable, while related command/args/env/secrets state is preserved untouched.

## Facts
- Search path: /Users/davec/.hermes/skills/autonomous-ai-agents, file glob: apply_classify.py
- Line 6: "(command, args, env, secrets) is preserved untouched"
- Line 51 comment: "Servers that an apply must NEVER disable. User rule: agentmemory is permanent"
- Line 54: PERMANENT_SERVERS = {"agentmemory"} designates agentmemory as a permanent server
- Total matches: 3, all in classify/scripts/apply_classify.py

## Concepts
- agentmemory
- permanent servers
- apply classification
- server preservation

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/apply_classify.py`

_Importance: 4 · Confidence: 1_
