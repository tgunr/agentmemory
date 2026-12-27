---
type: FileRead
title: Read kanban_worker_preflight.py task_model resolution logic
description: Inspected first 140 lines of hermes_cli/kanban_worker_preflight.py to understand model resolution for claimed kanban cards
resource: agentmemory://observation/obs_mxyksqe7_754557a110cb
tags: ["kanban worker preflight", "model resolution", "provider routing", "fallback chain", "self-hosted loopback LAN detection", "OAuth provider alias mismatch", "fileread"]
timestamp: 2026-12-22T10:43:30.079639+00:00
source: agentmemory
session_id: local-be2cb76ffba8afe9eb0c0d456f13bfe3935d0790e6d70bb10bfc16aead0bcebe
importance: 5
confidence: 1
---
# Summary

A terminal command read the preflight module to understand how the dispatcher pre-spawn refusal and the owner's launch policy resolve a card's model. The logic prioritizes explicit overrides, trial defaults, named custom endpoints, and provider catalog defaults while deferring auto/self-hosted cases to the gateway.

## Facts
- File is /home/davec/.hermes/hermes-agent/hermes_cli/kanban_worker_preflight.py; a terminal sed command printed lines 1-140.
- Function task_model(task, config) returns a tuple (model, unresolved) for the model a claimed card runs, without importing a gateway runner.
- Resolution order: task.model_override, then a non-empty string config['model'], then model.default or model.model from the config block, then trial_model() for the claimed welcome trial.
- Next it checks a named custom provider entry model via _get_named_custom_provider with resolve_credentials=False, then falls back to get_default_model_for_provider(identity).
- Returns '' unresolved when identity is 'auto' or the resolved base_url is self-hosted (loopback/LAN), leaving resolution to the turn/gateway before any catalog default; a fallback chain can answer an empty primary.
- Helper _turn_provider maps a held provider name through auth.resolve_provider, noting qwen is Alibaba in the catalog but Qwen OAuth for the turn whose catalog is empty, catching AuthError and returning identity.
- Helper _route_base_url resolves base_url from the entry or held config, or via _builtin_base_url using get_secret_str, and treats custom/openrouter as honoring scoped .env.
- Imports include gateway.session_route_identity.profile_route_identity, hermes_cli.anon_auth.trial_model, hermes_cli.fallback_config.get_fallback_chain, hermes_cli.models.get_default_model_for_provider, and hermes_cli.runtime_provider_custom._get_named_custom_provider.

## Concepts
- kanban worker preflight
- model resolution
- provider routing
- fallback chain
- self-hosted loopback LAN detection
- OAuth provider alias mismatch

## Files
- `/home/davec/.hermes/hermes-agent/hermes_cli/kanban_worker_preflight.py`

_Importance: 5 · Confidence: 1_
