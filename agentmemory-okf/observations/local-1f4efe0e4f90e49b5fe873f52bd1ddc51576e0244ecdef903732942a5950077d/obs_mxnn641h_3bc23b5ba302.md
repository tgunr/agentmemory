---
type: CommandRun
title: Inspect Hermes Configuration and Session State
description: Querying model provider, default model, and session billing details
resource: agentmemory://observation/obs_mxnn641h_3bc23b5ba302
tags: ["hermes configuration", "sqlite3 state management", "billing gateway", "mixed sys.modules warning", "commandrun"]
timestamp: 2026-12-14T19:04:25.589430+00:00
source: agentmemory
session_id: local-1f4efe0e4f90e49b5fe873f52bd1ddc51576e0244ecdef903732942a5950077d
importance: 5
confidence: 1
---
# Summary

The command retrieved Hermes configuration settings and queried the internal SQLite state database for session-specific billing metadata. It revealed that the system is currently configured to use a custom kilocode provider and identified a potential module mismatch warning in the gateway.

## Facts
- model.provider is set to 'custom:kilocode'
- model.default is set to 'subquadratic/subq-savant-1.4'
- Session 'local-1f4efe0e...' uses billing_provider 'custom'
- Billing base URL is 'https://api.kilo.ai/api/gateway'
- Warning detected: Gateways may be serving pre-update modules (mixed sys.modules)

## Concepts
- hermes configuration
- sqlite3 state management
- billing gateway
- mixed sys.modules warning

## Files
- `~/.hermes/state.db`

_Importance: 5 · Confidence: 1_
