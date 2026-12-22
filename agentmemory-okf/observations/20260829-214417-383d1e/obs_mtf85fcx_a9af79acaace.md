---
type: FileRead
title: Read TUI gateway methods for completions and model options
description: Lines 449-508 of methods_complete.py cover completion, model.options, and model.save_key handlers.
resource: agentmemory://observation/obs_mtf85fcx_a9af79acaace
tags: ["TUI gateway", "model options", "API key management", "agent session configuration", "Python method handlers", "fileread"]
timestamp: 2026-08-30T03:03:00.605625+00:00
source: agentmemory
session_id: 20260829_214417_383d1e
importance: 3
confidence: 1
---
# Summary

The read exposed TUI gateway handlers for command completions and model configuration, including model.options and the start of model.save_key. The code shows layered config behavior where live agent session state can override disk settings but must not blank them. The file was truncated, so the save_key implementation continues beyond line 508.

## Facts
- Read lines 449-508 of /Users/davec/.hermes/hermes-agent/tui_gateway/methods_complete.py; the file has 626 lines and is 25,653 bytes, with output truncated and continuation at offset=509.
- The completion handler builds items, calls _details_completions(text), and returns _ok with items and replace_from; replace_from uses text.rfind(' ') + 1 when a space exists, otherwise len(text) or 1 depending on the branch, and exceptions return _err(rid, 5020, str(e)).
- The @method('model.options') handler at lines 469-489 imports build_model_options_payload from hermes_cli.inventory, resolves session and agent via _sessions, applies _model_picker_context(agent), and forwards explicit_only, include_unconfigured, and refresh params; errors use _err(rid, 5033, str(e)).
- A comment states agent-session state overlays disk config: after an agent spawns it owns the live provider/model/base_url, and empty agent attributes must not clobber disk config because with_overrides is truthy-only.
- The @method('model.save_key') handler at lines 492-508 saves an API key for a provider slug and returns refreshed models; it imports PROVIDER_REGISTRY from hermes_cli.auth, is_managed from hermes_cli.config, and build_models_payload from hermes_cli.inventory, and its docstring says success returns the provider dict with models populated in the same shape as model.options entries.

## Concepts
- TUI gateway
- model options
- API key management
- agent session configuration
- Python method handlers

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/methods_complete.py`

_Importance: 3 · Confidence: 1_
