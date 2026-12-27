---
type: CommandRun
title: Grep found profiles contract method definitions
description: Searched tui_gateway/contracts for profiles RPC methods
resource: agentmemory://observation/obs_mvuh6ipq_49097c5bda50
tags: ["RPC method registration", "profiles contract", "foreign subagents", "commandrun"]
timestamp: 2026-10-30T04:31:45.467045+00:00
source: agentmemory
session_id: 20261029_233055_974394
importance: 4
confidence: 1
---
# Summary

A terminal grep command searched the contracts directory for profile-related RPC method definitions and found six registered methods in the foreign subagents vault contract file, confirming the available profile management endpoints.

## Facts
- Command ran from /Users/davec/.hermes/hermes-agent
- Searched for method("profiles." patterns in tui_gateway/contracts/*.py
- Found 6 method definitions in profiles_vault_complete_foreign_subagents.py
- Methods: profiles.list, profiles.create, profiles.describe, profiles.configure, profiles.set_asset, profiles.get_asset
- Each method has corresponding params and result types

## Concepts
- RPC method registration
- profiles contract
- foreign subagents

## Files
- `/Users/davec/.hermes/hermes-agent/tui_gateway/contracts/profiles_vault_complete_foreign_subagents.py`

_Importance: 4 · Confidence: 1_
