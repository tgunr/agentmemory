---
type: discovery
title: Function definitions found in hermes_constants.py
description: grep output showing named profile and reasoning effort APIs
resource: agentmemory://observation/obs_mugc8rs8_59a02adb4ac6
tags: ["Python type hints", "named profile management", "reasoning effort configuration", "WSL path regex", "discovery"]
timestamp: 2026-09-25T02:25:03.652365+00:00
source: agentmemory
session_id: 10aafa537e2b
importance: 4
confidence: 1
---
# Summary

A terminal command searched hermes_constants.py for function definitions and type annotations containing pipe symbols. The output reveals a module with named profile management functions (lines 266-382) and reasoning effort/provider routing functions (lines 1304-1451), plus a WSL path regex at line 1451. This helps understand the module's structure and key APIs for profile and model configuration.

## Facts
- File searched: ~/.hermes/hermes-agent/hermes_constants.py
- Line 215: _default_hermes_root_memo: "tuple[str, str, Path] | None" = None
- Lines 266-382: named_profile_* functions for home, deleted status, identity, live status, and mkdir_under_hermes_home
- Lines 1304-1451: reasoning effort and provider routing functions including parse_reasoning_effort, resolve_per_model_reasoning_effort, resolve_per_model_provider_routing, resolve_reasoning_config
- Line 1451: regex match for WSL paths (r"^\\\\\\\\wsl(?:\\.localhost|\\$)\\\\[^\\\\]+\\\\(.*)$")
- Command used grep to filter lines containing "|" for "def", "->", or ": " patterns, limited to first 40 results

## Concepts
- Python type hints
- named profile management
- reasoning effort configuration
- WSL path regex

## Files
- `~/.hermes/hermes-agent/hermes_constants.py`

_Importance: 4 · Confidence: 1_
