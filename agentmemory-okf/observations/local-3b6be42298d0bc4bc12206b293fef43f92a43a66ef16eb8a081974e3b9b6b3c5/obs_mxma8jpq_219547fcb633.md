---
type: CommandRun
title: Searched platform reconciliation logic in run_platform_reconcile.py
description: Inspected ~lines 380-604 of gateway/run_platform_reconcile.py for Discord and adapter availability handling
resource: agentmemory://observation/obs_mxma8jpq_219547fcb633
tags: ["platform reconciliation", "primary and secondary platform adapters", "multiplex routing", "BuildPrint", "profile runtime scope", "reconnect watcher", "Hermes gateway", "commandrun"]
timestamp: 2026-12-13T20:14:38.030054+00:00
source: agentmemory
session_id: local-3b6be42298d0bc4bc12206b293fef43f92a43a66ef16eb8a081974e3b9b6b3c5
importance: 4
confidence: 1
---
# Summary

An exploratory code search was run to understand how the Hermes gateway reconciles primary and secondary platform adapters, especially Discord and missing-adapter cases. The inspection revealed a design with platform signatures, unreadable config caching, multiplex-aware runtime scopes, and a reconnect watcher for adapters that can heal on their own. This context is relevant to debugging platform availability and startup/reconcile behavior.

## Facts
- Command ran in ~/.hermes/hermes-agent, grepping lines 380-560 for discord, _want, wanted, primary_platforms, def, platform_config, and enabled, then grepping "No adapter available" with 30 lines of preceding context.
- Found reconciliation methods including _reconcile_primary_locked, _reconcile_secondary_locked, _reconcile_platforms, reconcile_profile_platforms, answer_platform_reconcile, and _schedule_platform_reconcile, plus a PlatformChangeLedger via platform_change_ledger.
- Includes unreadable platform config tracking: _note_unreadable_platform_config, _unreadable_platform_configs, _primary_config_is_file_backed, and _note_boot_platform_signature to detect config changes at boot.
- Around lines 585-604: _multiplex_on and _platform_has_bot_credential determine whether a warm-pool slot needs login; _primary_build_print runs platform_build_print inside _profile_runtime_scope(home) from gateway.run when multiplexing is on.
- _prepare_primary_adapter creates and wires one primary adapter without connecting, records build prints, flags platforms with no adapter as unavailable, and queues them for the reconnect watcher when self-healable.
- The tool output was truncated after ~line 604, so later adapter wiring details were not captured.

## Concepts
- platform reconciliation
- primary and secondary platform adapters
- multiplex routing
- BuildPrint
- profile runtime scope
- reconnect watcher
- Hermes gateway

## Files
- `~/.hermes/hermes-agent/gateway/run_platform_reconcile.py`
- `~/.hermes/hermes-agent/gateway/run.py`

_Importance: 4 · Confidence: 1_
