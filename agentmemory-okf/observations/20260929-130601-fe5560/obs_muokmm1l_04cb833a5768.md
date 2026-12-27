---
type: CommandRun
title: Inspected prompt_voice.py contract and project tests directory
description: Ran shell commands via execute_code to read Hermes agent source files
resource: agentmemory://observation/obs_muokmm1l_04cb833a5768
tags: ["wire contracts", "PromptSubmitParams", "truncation consent", "registry tables", "commandrun"]
timestamp: 2026-09-30T20:41:55.733626+00:00
source: agentmemory
session_id: 20260929_130601_fe5560
importance: 4
confidence: 1
---
# Summary

Read lines 25-40 of tui_gateway/contracts/prompt_voice.py revealing the PromptSubmitParams dataclass and its truncation consent fields. Also inspected the contracts __init__.py registry imports and listed the scripts/tests directory, finding PowerShell test install scripts. This establishes the wire contract structure used by the TUI gateway.

## Facts
- PromptSubmitParams extends SessionParams with fields: text, display_kind, interrupted, queued, surface, voice_context, title_preview, truncate_before_user_ordinal
- Truncation requires confirm_truncate plus a durable target (truncate_before_row_id preferred, truncate_before_message_id, or legacy truncate_before_user_ordinal)
- __init__.py imports wire contract modules including billing_delegation_pets to fill registry tables
- scripts/tests/ contains test-install-ps1-longpath.ps1 and test-install-ps1-node-compatibility.ps1
- Command exited with code 0, captured 1452 bytes of output

## Concepts
- wire contracts
- PromptSubmitParams
- truncation consent
- registry tables

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/prompt_voice.py`
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/__init__.py`
- `/Users/davec/.hermes/hermes-agent/scripts/tests/`

_Importance: 4 · Confidence: 1_
