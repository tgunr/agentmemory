---
type: Search
title: Inspect selection_error contract and selection key mappings
description: Grepped tool_backend_helpers.py for provider-selection error helper and selection key constants
resource: agentmemory://observation/obs_mudtu7aw_ba7567070b05
tags: ["provider selection backend", "error message contract", "tool_backend_helpers", "credentials resolution FAL_KEY", "dotenv fallback", "search"]
timestamp: 2026-09-23T08:14:18.485876+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 4
confidence: 1
---
# Summary

Inspected the backend selection helper module to understand the uniform error contract for a selected-but-broken tool provider and the per-section selection key mappings. This clarifies how sections like web and browser resolve provider names and what message users get telling them to run 'hermes tools'. The observation also notes there is no write_selection function in this file and confirms FAL_KEY credential resolution behavior.

## Facts
- tool_backend_helpers.py:267 defines selection_error(section, selection_name, failure) -> str: "The uniform honest-error contract for a selected-but-broken provider."
- selection_error calls removed_backend_note(section, selection_name) and falls back to the given failure string if that returns falsy
- Error message format: "{section} is configured to use {selection_name} (set via hermes tools), but {failure}. Run 'hermes tools' to change it."
- Lines 274-277: fal_key_...() returns True when FAL_KEY is set (scoped credential or .env fallback for CLI paths before dotenv loads) to a non-whitespace value, so tool-side and CLI setup-time checks agree
- _EXTRA_SELECTION_KEYS = {"web": ("search_backend", "extract_backend")} (line 196)
- _SELECTION_NAME_KEYS = {"browser": ("cloud_provider",), "web": ("backend",)} (line 199)
- Line 226 iterates _SELECTION_NAME_KEYS.get(section, _DEFAULT_NAME_KEYS); line 240 reads extra from _EXTRA_SELECTION_KEYS.get(section, ())
- Command used grep -n with -A 30 and returned exit_code 0; grep for "def write_selection" returned no matches

## Concepts
- provider selection backend
- error message contract
- tool_backend_helpers
- credentials resolution FAL_KEY
- dotenv fallback

## Files
- `/Users/davec/.hermes/hermes-agent/tools/tool_backend_helpers.py`

_Importance: 4 · Confidence: 1_
