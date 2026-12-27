---
type: CommandRun
title: Located _request_agent_overrides function in gateway platform
description: grep search found the function definition in api_server_request_options.py
resource: agentmemory://observation/obs_mxucyhe4_b1b4dddded1d
tags: ["gateway request options", "model provider override", "virtual model hermes-agent", "api_server_request_options.py", "commandrun"]
timestamp: 2026-12-19T11:52:56.716470+00:00
source: agentmemory
session_id: local-04cb204837b331f3a6c6aed025cac4dba385b7696444f1861b8368c3044cfcb3
importance: 5
confidence: 1
---
# Summary

A terminal grep command located the _request_agent_overrides function in the Hermes gateway platform code. The function extracts per-request model, provider, and model_options overrides from request bodies, handling virtual models, bare models, and explicit providers. This is relevant for understanding how the gateway routes agent requests to specific models and providers.

## Facts
- Function _request_agent_overrides is defined at line 51 of /home/davec/.hermes/hermes-agent/gateway/platforms/api_server_request_options.py
- Function signature: def _request_agent_overrides(body: Any, *, virtual_model: Optional[str] = None, allow_bare_model: bool = True) -> dict[str, Any]
- Function extracts per-request model/provider/options for _run_agent
- Virtual model "hermes-agent" means gateway default; bare model without provider honored only when allow_bare_model is True
- Function returns overrides dict containing requested_provider, requested_model, and model_options keys
- Command exit code was 0, no error

## Concepts
- gateway request options
- model provider override
- virtual model hermes-agent
- api_server_request_options.py

## Files
- `/home/davec/.hermes/hermes-agent/gateway/platforms/api_server_request_options.py`

_Importance: 5 · Confidence: 1_
