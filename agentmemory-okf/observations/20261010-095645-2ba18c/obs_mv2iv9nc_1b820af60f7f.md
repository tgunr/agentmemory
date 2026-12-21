---
type: Search
title: Kilo Code integration and ports across Hermes agent
description: Search for Kilo Code and Jev references in Python files found provider wiring, pricing, model aliases, and issue-derived ports.
resource: agentmemory://observation/obs_mv2iv9nc_1b820af60f7f
tags: ["Kilo Code provider integration", "Kilo Gateway API", "provider aliases and normalization", "model pricing fetch and cache", "startup preflight repair-or-refuse", "termination signal handling", "Jev request error handling", "issue-based ports from Kilo-Org/kilocode", "search"]
timestamp: 2026-10-10T15:01:26.801063+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 4
confidence: 1
---
# Summary

The search shows Kilo Code is deeply integrated as a provider and gateway, including model aliases, pricing fetching, authentication, connectivity checks, and model catalogs. Several features are explicit ports from Kilo-Org/kilocode issues, and an eval harness has a Jev request failure path. These details are useful for tracing provider behavior and issue-derived implementations.

## Facts
- Search covered 15 Python files under /Users/davec/.hermes/hermes-agent and found 30 matches for Jev request failed, kilocode, ki lo, or kilo code.
- Kilo Code is a provider using https://api.kilo.ai/api/gateway with KILOCODE_API_KEY and KILOCODE_BASE_URL; kilo, kilo-code, and kilo-gateway are aliases mapped to kilocode in hermes_cli/auth.py and hermes_cli/models_catalog_static.py.
- hermes_cli/models_pricing.py implements _fetch_kilocode_pricing with an 8-second timeout, uses _kilo_pricing_scope for the provider cache key, and includes kilocode among aggregator providers alongside deepinfra and fireworks.
- Kilo Code ports appear for termination signals from Kilo-Org/kilocode#12698 in tools/terminal_tool_result.py and startup preflight from kilocode#12508 in hermes_state_repair.py and hermes_cli/web_server_sessions.py, where repair-or-refuse happens before first use.
- agent/auxiliary_client.py maps kilocode to google/gemini-3.6-flash; agent/models_dev.py maps kilocode to kilo and fireworks to fireworks-ai.
- hermes_cli/models.py references Kilo-Org/kilocode#9068 at lines 598 and 711; hermes_cli/model_normalize.py includes kilocode in a provider set; doctor_connectivity.py and main_provider_setup.py include kilocode among supported providers.
- hermes_cli/dump.py maps KILOCODE_API_KEY to provider kilocode alongside other provider env keys; hermes_cli/models_catalog_static.py lists kilocode in model and provider catalogs and in the aggregator set.
- evals/compaction/jev_arm.py line 443 raises RuntimeError with a Jev request failed message including the exception code and first 200 decoded characters from the response.
- agent/context_compressor.py line 4923 comments that an old image matches the problem kilocode#9434 set out to solve.

## Concepts
- Kilo Code provider integration
- Kilo Gateway API
- provider aliases and normalization
- model pricing fetch and cache
- startup preflight repair-or-refuse
- termination signal handling
- Jev request error handling
- issue-based ports from Kilo-Org/kilocode

## Files
- `/Users/davec/.hermes/hermes-agent/tools/terminal_tool_result.py`
- `/Users/davec/.hermes/hermes-agent/hermes_state_repair.py`
- `/Users/davec/.hermes/hermes-agent/agent/auxiliary_client.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/web_server_sessions.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/auth.py`
- `/Users/davec/.hermes/hermes-agent/agent/models_dev.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/main_provider_setup.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/models_pricing.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/models.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/models_catalog_static.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/dump.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/doctor_connectivity.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_normalize.py`
- `/Users/davec/.hermes/hermes-agent/agent/context_compressor.py`

_Importance: 4 · Confidence: 1_
