---
type: Search
title: Searched Python files for Jev request and kilocode references
description: search_files across /Users/davec/.hermes/hermes-agent with pattern Jev request failed|Jev request|kilocode
resource: agentmemory://observation/obs_mv2ixvho_50e1e2f40208
tags: ["model provider integration", "kilocode provider", "API authentication", "pricing fetch", "code porting", "search"]
timestamp: 2026-10-10T15:03:28.424075+00:00
source: agentmemory
session_id: 20261010_095645_2ba18c
importance: 4
confidence: 1
---
# Summary

A content search across the Hermes agent codebase found 30 matches for Jev request and kilocode patterns in Python files. The results show kilocode is integrated as a model provider across authentication, pricing, model catalog, and CLI modules, with several features explicitly ported from Kilo-Org/kilocode issues and pull requests. A "Jev request failed" error handler appears in the Jev ARM compaction evaluation file.

## Facts
- Search pattern: "Jev request failed|Jev request|kilocode"; target path: /Users/davec/.hermes/hermes-agent; file glob: *.py; limit: 30; output_mode: content
- Total matches: 30 file/path groups
- "Jev request failed" found in evals/compaction/jev_arm.py:443 as a RuntimeError handler
- kilocode provider defined in plugins/model-providers/kilocode/__init__.py:6-11 with name "kilocode", aliases ("kilo-code", "kilo", "kilo-gateway"), env var KILOCODE_API_KEY
- kilocode auth entry in hermes_cli/auth.py:232 with base URL https://api.kilo.ai/api/gateway and env vars KILOCODE_API_KEY / KILOCODE_BASE_URL
- kilocode pricing functions in hermes_cli/models_pricing.py:431 (_fetch_kilocode_pricing), 484 (_fetch_kilocode_pricing_for_provider), 536 and 721 (registry entries)
- Multiple features ported from Kilo-Org/kilocode: issues/PRs #9434, #12508, #12698, #9068 referenced in context_compressor.py, web_server_sessions.py, terminal_tool_result.py, and models.py
- kilocode appears in agent/auxiliary_client.py model mapping, hermes_cli/models.py, models_catalog_static.py, dump.py, doctor_connectivity.py, and providers.py

## Concepts
- model provider integration
- kilocode provider
- API authentication
- pricing fetch
- code porting

## Files
- `/Users/davec/.hermes/hermes-agent/plugins/model-providers/kilocode/__init__.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/auth.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/models_pricing.py`
- `/Users/davec/.hermes/hermes-agent/evals/compaction/jev_arm.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/models.py`
- `/Users/davec/.hermes/hermes-agent/hermes_cli/models_catalog_static.py`
- `/Users/davec/.hermes/hermes-agent/agent/context_compressor.py`

_Importance: 4 · Confidence: 1_
