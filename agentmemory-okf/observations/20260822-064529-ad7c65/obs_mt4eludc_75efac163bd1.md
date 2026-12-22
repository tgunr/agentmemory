---
type: CommandRun
title: Shell argument quoting bug fix test for $1 substitution
description: Python test comparing buggy vs fixed replacement in Hermes agent config command
resource: agentmemory://observation/obs_mt4eludc_75efac163bd1
tags: ["shell argument quoting", "shlex.quote", "command injection prevention", "Hermes agent command execution", "commandrun"]
timestamp: 2026-08-22T13:18:16.317319+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 4
confidence: 1
---
# Summary

A test was run to demonstrate and verify a shell argument quoting bug fix in the Hermes agent. The buggy code replaced only $1 while leaving surrounding escaped quotes intact, resulting in nested/malformed command arguments. The fixed code replaces the entire \"$1\" sequence including quotes, so shlex.quote properly wraps the user input. Both attempts failed to execute the temp file due to a path concatenation artifact (scripts//var/...), but the quoting difference was clearly demonstrated.

## Facts
- Test verifies fix for replacing $1 in config_cmd: python3 ~/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py \"$1\"
- BUGGY approach replaces only $1, leaving surrounding escaped quotes, producing malformed argument: "'hermes update show warnings, should i be concerned?'\"
- FIXED approach replaces entire \"$1\" including quotes, allowing shlex.quote to produce properly quoted argument: 'hermes update show warnings, should i be concerned?'
- Both test runs failed to open temp file due to path replacement producing scripts//var/folders/... double slash
- User input tested: hermes update show warnings, should i be concerned?

## Concepts
- shell argument quoting
- shlex.quote
- command injection prevention
- Hermes agent command execution

## Files
- `/Users/davec/.hermes/skills/autonomous-ai-agents/classify/scripts/optimize.py`

_Importance: 4 · Confidence: 1_
