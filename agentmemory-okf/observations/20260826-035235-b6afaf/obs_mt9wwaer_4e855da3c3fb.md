---
type: FileRead
title: Read /model command handler in slash_commands.py
description: Inspected gateway/slash_commands.py near line 1750 for /model behavior
resource: agentmemory://observation/obs_mt9wwaer_4e855da3c3fb
tags: ["Python gateway slash commands", "model switching", "configuration persistence", "provider model catalog cache", "hermes_cli model_switch module", "fileread"]
timestamp: 2026-08-26T09:49:07.630962+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

A tool read inspected the gateway implementation of the /model slash command in slash_commands.py. The code centralizes argument parsing, persistence decisions, provider cache refresh, and config loading through hermes_cli helpers, which is useful for understanding how model switching is wired into the gateway.

## Facts
- The read covers the async method _handle_model_command(event: MessageEvent) in /Users/davec/.hermes/hermes-agent/gateway/slash_commands.py.
- The method implements the /model slash command, including interactive picker or text list and session-only, next-turn-only, global persistence, and provider-specific switching.
- Supported forms noted in the docstring include /model, /model with a model name, --once, --session, --global, and --provider with a provider value.
- Arguments are parsed by parse_model_switch_args from hermes_cli.model_switch; the method reads target, explicit_provider, is_global, force_refresh, is_session, and is_once from the returned request.
- Parse errors are returned with a gateway decoration prefix using a cross-mark emoji plus the first canonical error message.
- Persistence behavior is resolved by resolve_persist_behavior using the global, session, once, and explicit-provider flags.
- When force_refresh is set, the handler calls clear_provider_models_cache from hermes_cli.models and ignores failures.
- The handler reads config.yaml from either the resolved multiplex profile home or _hermes_home using _load_gateway_config, then reads model default, provider, base_url, providers, and custom compatible providers.

## Concepts
- Python gateway slash commands
- model switching
- configuration persistence
- provider model catalog cache
- hermes_cli model_switch module

## Files
- `/Users/davec/.hermes/hermes-agent/gateway/slash_commands.py`

_Importance: 3 · Confidence: 1_
