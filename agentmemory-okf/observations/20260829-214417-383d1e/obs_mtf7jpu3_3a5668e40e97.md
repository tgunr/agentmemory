---
type: CommandRun
title: Inspected Hermes quick_commands and staged router.py changes
description: Checked config.yaml quick_command counts and a staged diff for model-selection-routing router.py
resource: agentmemory://observation/obs_mtf7jpu3_3a5668e40e97
tags: ["Hermes config.yaml", "quick_commands", "model-selection-routing", "router.py", "dotenv loading", "provider availability", "staged diff", "standalone CLI env inheritance", "commandrun"]
timestamp: 2026-08-30T02:46:07.751094+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 6
confidence: 1
---
# Summary

A terminal check enumerated quick_commands across Hermes profile configs and reviewed the staged router.py diff used by /route. The change adds dotenv key loading and starts provider availability logic, likely to make standalone routing or model switching work with keys not inherited from Hermes startup. This matters for model selection reliability and configuration behavior.

## Facts
- Ten ~/.hermes config locations were scanned; config.yaml has 23 quick_commands, profiles/ai has 16, profiles/cc 20, profiles/default 20, profiles/develop 17, profiles/ollama 17, profiles/personal 16, profiles/ranch 16, profiles/shop 16, and profiles/systems 16.
- The staged diff for skills/autonomous-ai-agents/model-selection-routing/scripts/router.py shows 113 insertions in one file with no deletions.
- The diff adds import time and a _load_dotenv helper that parses $HERMES_HOME/.env or ~/.hermes/.env into a dotenv dictionary, plus _env_has to test ${KEY} or bare KEY against environment variables or parsed dotenv values.
- The diff also begins a Provider availability section in router.py after _load_config.

## Concepts
- Hermes config.yaml
- quick_commands
- model-selection-routing
- router.py
- dotenv loading
- provider availability
- staged diff
- standalone CLI env inheritance

## Files
- `skills/autonomous-ai-agents/model-selection-routing/scripts/router.py`
- `~/.hermes/config.yaml`

_Importance: 6 · Confidence: 1_
