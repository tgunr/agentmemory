---
type: CommandRun
title: Check session collisions and turboquant live config references
description: Inspected ~/.hermes sessions and TurboQuant endpoint/model references
resource: agentmemory://observation/obs_muqo2rff_fa585ddc358e
tags: ["session migration", "TurboQuant", "local LLM endpoint", "commandrun"]
timestamp: 2026-10-02T07:54:00.409011+00:00
source: agentmemory
session_id: 20261002_020829_e592e5
importance: 4
confidence: 1
---
# Summary

The command verified the root sessions store exists with 613 sessions and that personal profile sessions do not collide with root session filenames. It also found active TurboQuant configuration in the default and ollama profiles, including localhost/127.0.0.1 port 8000 endpoints and qwen3-14b-tq4 defaults, while root config.yaml had no matching references.

## Facts
- Root sessions directory exists at /Users/davec/.hermes/sessions and contains 613 entries
- No basename collisions were found from /Users/davec/.hermes/profiles/personal/sessions into /Users/davec/.hermes/sessions
- Root config.yaml had no matching TurboQuant references in the scanned patterns
- profiles/default/config.yaml references tq_switch.sh commands and TurboQuant at http://127.0.0.1:8000/v1
- profiles/default/config.yaml uses qwen3-14b-tq4 as default model and lists tq4 model paths
- profiles/ollama/config.yaml references TurboQuant at http://localhost:8000/v1 and http://127.0.0.1:8000/v1
- profiles/ollama/config.yaml uses qwen3-14b-tq4 as default model

## Concepts
- session migration
- TurboQuant
- local LLM endpoint

## Files
- `/Users/davec/.hermes/sessions`
- `/Users/davec/.hermes/profiles/personal/sessions`
- `/Users/davec/.hermes/profiles/default/config.yaml`
- `/Users/davec/.hermes/profiles/ollama/config.yaml`

_Importance: 4 · Confidence: 1_
