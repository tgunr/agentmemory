---
type: FileRead
title: config.py _coerce_config_set_value and container type guardrails
description: hermes_cli/config.py lines 3379-3428
resource: agentmemory://observation/obs_muo2h6i9_02f8da70a7d3
tags: ["config coercion", "YAML safe load", "container type guardrail", "fileread"]
timestamp: 2026-09-30T12:13:49.227936+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 5
confidence: 1
---
# Summary

Read the tail of hermes_cli/config.py exposing the coercion logic for `config set` values and the known container-type guardrails. These ensure structured settings are parsed into real lists/mappings and invalid literals are rejected rather than stored as ignored strings.

## Facts
- Function `_coerce_config_set_value(key, value)` auto-coerces `hermes config set` strings to bool/None/int/float/list/dict while preserving string-typed settings verbatim.
- If the default value for key is a str, returns value unchanged so enum members like approvals.mode="off" are not coerced to booleans.
- Scalar words are mapped via `_SCALAR_WORDS`; numeric coercion via `_coerce_int` and `_coerce_float`.
- Structured values are parsed with `yaml.safe_load`; invalid YAML/JSON is refused via `_exit_invalid` instead of silently storing text (#114471).
- `_KNOWN_CONTAINER_TYPES` maps container roots (custom_providers, providers, model.aliases, model_aliases, plugins.enabled/disabled, model_catalog.excluded_providers) to "list"/"mapping" for shape guardrails.
- `_SCALAR_AS_ONE_ITEM_LIST_KEYS` frozenset contains "agent.disabled_toolsets" and "skills.disabled" where a bare name becomes one list entry.

## Concepts
- config coercion
- YAML safe load
- container type guardrail

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/config.py`

_Importance: 5 · Confidence: 1_
