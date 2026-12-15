---
type: FileRead
title: Kilo Usage API MD File Read
description: /Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-usage-api.md
resource: agentmemory://observation/obs_mwtbvz8w_717d080693fa
tags: ["Per-session collector architecture", "fileread"]
timestamp: 2026-11-23T13:55:31.755036+00:00
source: agentmemory
session_id: local-8402505f117133dfaae7387a12e60331ba03e0d42ad2989c77d7f6c8f6029650
importance: 7
confidence: 1
---
# Summary

The agent read a markdown file containing API endpoints for querying user balance in Kilo's usage/meter system, highlighting per-session collector architecture and tier-specific behavior (free vs. paid models). The file details procedures like `user.getCreditBlocks` and `kiloPass.getState`, while noting that free tiers bypass the balance endpoint and report token counts from `state.db`.

## Facts
- Path: /Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-usage-api.md
- Tool: read_file
- Content includes API endpoints for user balance, per-session collector architecture, and tier-specific usage metrics

## Concepts
- Per-session collector architecture

## Files
- `/Users/davec/.hermes/skills/research/provider-catalogs/references/kilo-usage-api.md`

_Importance: 7 · Confidence: 1_
