---
type: FileRead
title: Read model_switch.py lines 116-185
description: Hermes CLI model discovery and config persistence logic
resource: agentmemory://observation/obs_mt9y5a7g_a6ca294bcd29
tags: ["model discovery allowlist gating", "config persistence", "backward compatibility sentinel", "descubrimiento de modelos", "fileread"]
timestamp: 2026-08-26T10:24:06.889773+00:00
source: agentmemory
session_id: 20260826_035235_b6afaf
importance: 3
confidence: 1
---
# Summary

Read lines 116-185 of model_switch.py, revealing the model discovery gating logic. The code distinguishes between user-pinned allowlists and Hermes-discovered model catalogs, supports legacy sentinel shapes for backward compatibility, and persists discovered models to config.yaml keyed by base_url. This matters because dict-shaped model metadata was previously misclassified as allowlists, causing pickers to show only saved defaults instead of live-probed models.

## Facts
- File path: /Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py
- Function _entry_models_discovered checks entry-level models_discovered flag or legacy __discovered_model_catalog__ sentinel for backward compatibility
- Function _models_config_is_allowlist returns False for dict shapes (per-model metadata), True only for non-empty string/list shapes; discovered catalogs are never treated as user pins
- Function _save_discovered_models_to_config persists probed model IDs to config.yaml matched by trailing-slash-normalised base_url; failed writes are swallowed
- File is 3989 lines total, 172360 bytes; read was truncated at line 185

## Concepts
- model discovery allowlist gating
- config persistence
- backward compatibility sentinel
- descubrimiento de modelos

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/model_switch.py`

_Importance: 3 · Confidence: 1_
