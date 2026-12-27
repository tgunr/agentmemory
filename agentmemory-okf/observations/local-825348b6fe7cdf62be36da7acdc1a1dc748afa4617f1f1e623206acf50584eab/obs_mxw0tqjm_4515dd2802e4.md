---
type: FileRead
title: Read config.py validation and coercion logic (lines 380-470)
description: freefall project config module
resource: agentmemory://observation/obs_mxw0tqjm_4515dd2802e4
tags: ["config validation", "type coercion", "Python dataclass config", "fileread"]
timestamp: 2026-12-20T15:48:52.258311+00:00
source: agentmemory
session_id: local-825348b6fe7cdf62be36da7acdc1a1dc748afa4617f1f1e623206acf50584eab
importance: 4
confidence: 1
---
# Summary

Inspected the middle section of freefall's config.py covering value type validation, the ollama sub-table checker, the internal-field filter, the _apply dispatcher that routes config keys to their handlers, and the beginning of string-to-type coercion for environment overrides. This reveals how config loading enforces types and normalizes keys.

## Facts
- File: /Users/davec/Work/freefall/src/freefall/config.py, lines 380-470
- _checked() validates typed config values: int, float (coercing to float), str, list of str, dict; rejects bool for numeric fields
- _checked_ollama() validates [ollama] table with only 'think' key; think accepts bool or list of model-name strings
- INTERNAL_FIELDS = {"named", "kept_local", "provider_note"} excluded from applied settings tracking
- _apply() maps config data onto Config instance: handles keys (env names), base_urls (update dict), ollama (update with validation), and typed fields via _checked
- Hyphenated keys are normalized to underscores in _apply
- _coerce() parses raw string env values into typed values: bool from truthy strings, int/float with ConfigError on failure, float checks math.isfinite

## Concepts
- config validation
- type coercion
- Python dataclass config

## Files
- `/Users/davec/Work/freefall/src/freefall/config.py`

_Importance: 4 · Confidence: 1_
