---
type: CommandRun
title: Grep reveals selection_error function and error message contract
description: Searched Hermes agent codebase for provider selection error patterns
resource: agentmemory://observation/obs_mudtrt41_268bfc295c90
tags: ["provider selection error handling", "tool backend configuration", "honest-error contract", "commandrun"]
timestamp: 2026-09-23T08:12:26.784203+00:00
source: agentmemory
session_id: 20260923_030643_624d32
importance: 5
confidence: 1
---
# Summary

Ran a terminal grep command to locate error message patterns related to provider selection in the Hermes agent codebase. Found the selection_error function that implements the uniform honest-error contract for selected-but-broken providers, and confirmed tests reference this pattern with the "image_gen is configured to use nous" message. This reveals the standardized error format used when a configured tool provider fails.

## Facts
- Command found test files at tests/tools/test_strict_provider_selection.py line 119 asserting "image_gen is configured to use nous" in error message
- selection_error function defined at /Users/davec/.hermes/hermes-agent/tools/tool_backend_helpers.py:267
- selection_error signature: def selection_error(section: str, selection_name: str, failure: str) -> str
- Function returns formatted message: "{section} is configured to use {selection_name} (set via hermes tools), but {failure}. Run 'hermes tools' to change it."
- Function calls removed_backend_note(section, selection_name) to optionally override failure message
- Exit code 0, no errors

## Concepts
- provider selection error handling
- tool backend configuration
- honest-error contract

## Files
- `/Users/davec/.hermes/hermes-agent/tools/tool_backend_helpers.py`
- `/Users/davec/.hermes/hermes-agent/tests/tools/test_strict_provider_selection.py`
- `/Users/davec/.hermes/hermes-agent/.kilo/worktrees/foil-mailman/tests/tools/test_strict_provider_selection.py`

_Importance: 5 · Confidence: 1_
