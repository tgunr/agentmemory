---
type: CommandRun
title: Failed to build semantic merge prompt from agent memory summaries
description: REST API call succeeded but Python parsing failed because summary is a string, not a dict
resource: agentmemory://observation/obs_mrtoj6fl_4b11bb91790b
tags: ["AgentMemory REST API", "episodic memory consolidation", "semantic merge prompt", "JSON parsing type error", "commandrun"]
timestamp: 2026-07-20T20:30:57.870035+00:00
source: agentmemory
session_id: 20260720_151652_9240be
importance: 4
confidence: 1
---
# Summary

A bash script pulled 114 sessions via the AgentMemory REST API and found 69 with summaries, then attempted to build a consolidation prompt from up to 20 summaries. The Python step crashed because each summary is a string rather than a dict with title/narrative/concepts keys, so no prompt file was generated.

## Facts
- Retrieved 114 sessions from http://127.0.0.1:3111/agentmemory/sessions?limit=200 with Bearer auth
- 69 of the 114 sessions have a summary field
- Python error: AttributeError: 'str' object has no attribute 'get' at line 15, because sm is a string not a dict
- The summary field contains a plain string, not an object with title/narrative/concepts keys
- /tmp/sem_prompt.txt was not written; script exited with code 1
- Bash variable B=http://127.0.0.1:3111; secret read from /Users/davec/.agentmemory/.env

## Concepts
- AgentMemory REST API
- episodic memory consolidation
- semantic merge prompt
- JSON parsing type error

## Files
- `/tmp/sess.json`
- `/tmp/sem_prompt.txt`
- `/Users/davec/.agentmemory/.env`

_Importance: 4 · Confidence: 1_
