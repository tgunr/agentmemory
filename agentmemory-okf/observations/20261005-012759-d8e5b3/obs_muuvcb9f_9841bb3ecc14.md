---
type: Search
title: Search for MoA/free references across repository
description: Results truncated after 119 total matches (lower bound)
resource: agentmemory://observation/obs_muuvcb9f_9841bb3ecc14
tags: ["MoA", "presets", "configuration", "search"]
timestamp: 2026-10-05T06:28:28.033082+00:00
source: agentmemory
session_id: 20261005_012759_d8e5b3
importance: 4
confidence: 1
---
# Summary

The search found broad MOA-related usage, especially configuration, auth, inventory, and command handling. Output was truncated, so only the first grouped matches are visible and additional matches remain unshown.

## Facts
- Search pattern was moa/free|moa-free|MOA/|moa_presets|presets\\b.*moa.
- Matched at least 119 results across the repository.
- hermes_cli/inventory.py lines 567-575 inspect config["moa"]["presets"] and enabled state.
- hermes_cli/auth.py lines 1253-1259 checks _moa_block_matches for MOA config and preset blocks.
- hermes_cli/moa_cmd.py lines 125-133 configures an MOA preset and reference models.
- hermes_cli/config_defaults.py line 1414 appears in a truncated match context.

## Concepts
- MoA
- presets
- configuration

## Files
- `hermes_cli/inventory.py`
- `hermes_cli/auth.py`
- `hermes_cli/moa_cmd.py`
- `hermes_cli/config_defaults.py`

_Importance: 4 · Confidence: 1_
