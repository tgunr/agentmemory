---
type: CommandRun
title: Verify parent_id definitions across contracts
description: Running Ruff checks and grepping for parent_id usage in contracts
resource: agentmemory://observation/obs_mwwjniga_49b6fecdeaa7
tags: ["linting", "contract definitions", "type consistency", "generated code", "commandrun"]
timestamp: 2026-11-25T19:56:12.202907+00:00
source: agentmemory
session_id: local-cd5c857e25f50226fcaf6d2cfb6c84761a5478ae08310bee68f7ec05a040f33d
importance: 4
confidence: 1
---
# Summary

The command checks code quality with Ruff and searches for occurrences of 'parent_id' in gateway contracts and generated TypeScript files. This confirms the field's presence and type definitions across the Python backend and TypeScript frontend/gateway layers.

## Facts
- Ruff linting passed successfully.
- parent_id is defined as str | None in tui_gateway/contracts/*.py
- parent_id is defined as string | null in apps/shared/src/gateway-contract.generated.ts
- Affected files include billing_delegation_pets.py, events.py, and profiles_vault_complete_foreign_subagents.py

## Concepts
- linting
- contract definitions
- type consistency
- generated code

## Files
- `tui_gateway/contracts/billing_delegation_pets.py`
- `tui_gateway/contracts/events.py`
- `tui_gateway/contracts/profiles_vault_complete_foreign_subagents.py`
- `apps/shared/src/gateway-contract.generated.ts`

_Importance: 4 · Confidence: 1_
