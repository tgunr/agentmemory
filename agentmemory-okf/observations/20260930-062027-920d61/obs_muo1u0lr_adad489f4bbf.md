---
type: FileRead
title: Read moa_config.py Mixture-of-Agents config helpers
description: Inspected config and slash-command helper module for MOA presets and coercion logic
resource: agentmemory://observation/obs_muo1u0lr_adad489f4bbf
tags: ["Mixture-of-Agents configuration", "config coercion helpers", "fan-out cadence normalization", "privacy filter normalization", "slash-command helpers", "fileread"]
timestamp: 2026-09-30T11:55:48.364399+00:00
source: agentmemory
session_id: 20260930_062027_920d61
importance: 3
confidence: 1
---
# Summary

The agent read the MOA configuration helper module to understand default models, timeout handling, fan-out cadence normalization, and privacy-filter coercion. This is useful for predicting how MOA runtime config values are parsed and normalized, though the read was truncated before the remainder of the file.

## Facts
- File path is /Users/davec/.hermes/hermes-agent/hermes_cli/moa_config.py.
- Module is described as Mixture-of-Agents configuration and slash-command helpers.
- Constants include MOA_MARKER_PREFIX __HERMES_MOA_TURN_V1__ and DEFAULT_MOA_PRESET_NAME default.
- Default reference models are openai-codex/gpt-5.5 and openrouter/deepseek/deepseek-v4-pro.
- Default aggregator is openrouter/anthropic/claude-opus-4.8.
- DEFAULT_MOA_REFERENCE_TIMEOUT is None.
- _default_reference_models copies defaults and adds enabled True to each reference slot.
- _coerce_number casts values to int or float, returns default for blank/invalid/non-finite, and accepts float-looking strings for int with optional positive validation.
- _coerce_reference_timeout requires finite positive float or None; bool falls back to default; None inherits auxiliary.moa_reference.timeout, with no artificial cap for long-thinking models.
- _coerce_fanout normalizes cadence to per_iteration, user_turn, or every_n:N with N at least 2, accepts mapping form with mode every_n and n, maps every_n:1 to per_iteration, and falls back to user_turn for unparseable values.
- The fan-out normalization docstring references issue #67199 and states presets, flattened view, and runtime see one canonical shape.
- coerce_privacy_filter normalizes moa.privacy_filter to empty string, display, or full, with false, None, and unknown values becoming empty string and empty string meaning off by default.
- The tool output was truncated after line 89, so later file contents were not captured in this observation.

## Concepts
- Mixture-of-Agents configuration
- config coercion helpers
- fan-out cadence normalization
- privacy filter normalization
- slash-command helpers

## Files
- `/Users/davec/.hermes/hermes-agent/hermes_cli/moa_config.py`

_Importance: 3 · Confidence: 1_
