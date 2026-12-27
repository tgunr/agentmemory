---
type: Search
title: Search for /model command and model-related definitions
description: Searched hermes-agent codebase for def model, model_command, or /model references
resource: agentmemory://observation/obs_mt9wu9pc_2e9bfe90e596
tags: ["slash commands", "model switching", "session state", "proveedor/modelo deriva (provider/model drift)", "search"]
timestamp: 2026-08-26T09:47:33.406187+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 5
confidence: 1
---
# Summary

A codebase search for model-related definitions and /model slash command references returned 50 matches across 10+ files. The results show the /model command is centrally handled in gateway/slash_commands.py with session override persistence in gateway/session.py, plus drift guards in cron jobs and a model utility function in utils.py. This establishes where model switching, session state, and provider/model drift logic live in the Hermes agent.

## Facts
- Total of 50 matches found across multiple files
- Main /model command handler is _handle_model_command in gateway/slash_commands.py at line 1751
- /model supports flags: --once, --session, --global, --provider, and interactive picker
- Session-scoped /model override persistence is in gateway/session.py (lines 751, 865, 2358, 3087, 3107)
- utils.py contains def model_forces_max_completion_tokens(model: str) -> bool at line 871
- Cron jobs have a provider/model-drift fail-closed guard in cron/scheduler.py and cron/jobs.py
- gateway/relay/adapter.py references f"/model {name}".strip() lane at lines 1432 and 1552
- README.es.md mentions 300+ models available via backtick command at line 92

## Concepts
- slash commands
- model switching
- session state
- proveedor/modelo deriva (provider/model drift)

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands.py`
- `/Users/davec/.hermes/hermes-agent/gateway/session.py`
- `/Users/davec/.hermes/hermes-agent/gateway/session_state.py`
- `/Users/davec/.hermes/hermes-agent/gateway/relay/adapter.py`
- `/Users/davec/.hermes/hermes-agent/gateway/code_skew.py`
- `/Users/davec/.hermes/hermes-agent/utils.py`
- `/Users/davec/.hermes/hermes-agent/model_tools.py`
- `/Users/davec/.hermes/hermes-agent/cron/scheduler.py`
- `/Users/davec/.hermes/hermes-agent/cron/jobs.py`
- `/Users/davec/.hermes/hermes-agent/README.es.md`

_Importance: 5 · Confidence: 1_
