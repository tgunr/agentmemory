---
type: CommandRun
title: List Himalaya accounts and envelopes
description: Checking account configuration and envelope status via Himalaya CLI
resource: agentmemory://observation/obs_mw6h0sil_0ab0d9770acd
tags: ["CLI configuration", "backend configuration", "Himalaya CLI", "commandrun"]
timestamp: 2026-11-07T14:00:32.345759+00:00
source: agentmemory
session_id: local-1b7166da4a86c4b067c2593ddd740dfc4816cd29cc53ac4dc5aaa95822caa66f
importance: 4
confidence: 1
---
# Summary

The user attempted to list Himalaya accounts and envelopes to inspect the current setup. The command failed because the default account lacks a configured backend, specifically failing on the 'auto' backend selection.

## Facts
- The 'default' account exists and is set as default.
- The 'default' account has no backends configured.
- Command failed with error: No backend matching `auto` is configured for this account.
- No envelopes were returned due to the backend error.

## Concepts
- CLI configuration
- backend configuration
- Himalaya CLI

_Importance: 4 · Confidence: 1_
