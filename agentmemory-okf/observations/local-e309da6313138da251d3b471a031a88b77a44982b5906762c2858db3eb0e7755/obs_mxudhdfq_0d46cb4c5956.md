---
type: CommandRun
title: Inspected hermes fallback config schema and references
description: Ran sed/grep on hermes_cli config files to review FallbackSection and fallback defaults
resource: agentmemory://observation/obs_mxudhdfq_0d46cb4c5956
tags: ["configuration schema", "fallback section", "min_switch_reset_seconds", "commandrun"]
timestamp: 2026-12-19T12:07:38.054835+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 4
confidence: 1
---
# Summary

An agent ran a terminal command to inspect the Hermes config schema, focusing on the FallbackSection definition and fallback references across config files. It confirmed min_switch_reset_seconds is a float field defaulting to 0 (disabled) under the fallback section, with additional fallback logic in config_defaults.py and config.py. This is configuration exploration with no changes made.

## Facts
- FallbackSection defined in hermes_cli/config_schema.py with SECTION_PATH=("fallback",)
- FallbackSection.FIELDS contains min_switch_reset_seconds: float, default 0, min_value=0, hint "Set fallback.min_switch_reset_seconds to a non-negative number (0 disables)."
- Fallback references found in hermes_cli/config_defaults.py:1277 (unpinned child fallback inheritance) and hermes_cli/config.py:210 (back-compat fallback comment)
- User-guide grep for min_switch_reset_seconds/fallback returned no results
- Command completed successfully (exit_code 0, no error)

## Concepts
- configuration schema
- fallback section
- min_switch_reset_seconds

## Files
- `hermes_cli/config_schema.py`
- `hermes_cli/config_defaults.py`
- `hermes_cli/config.py`

_Importance: 4 · Confidence: 1_
