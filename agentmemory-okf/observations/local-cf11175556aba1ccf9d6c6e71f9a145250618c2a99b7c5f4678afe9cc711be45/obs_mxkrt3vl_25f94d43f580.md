---
type: CommandRun
title: Inspect Hermes update logs
description: Reading tail of ~/.hermes/logs/update.log
resource: agentmemory://observation/obs_mxkrt3vl_25f94d43f580
tags: ["process management", "system update blocking", "Hermes CLI", "commandrun"]
timestamp: 2026-12-12T18:50:58.401894+00:00
source: agentmemory
session_id: local-cf11175556aba1ccf9d6c6e71f9a145250618c2a99b7c5f4678afe9cc711be45
importance: 4
confidence: 1
---
# Summary

The user executed a command to inspect the Hermes update logs. The logs reveal that the update is currently blocked because there are active work units (agents) still running, preventing the gateway from restarting.

## Facts
- The Hermes update process is waiting for idle state.
- Active work units are preventing the update: pid 17774 (chat turn agent) and pid 11416 (process run agent).
- The update can be forced using `hermes update --force` or resumed via `hermes --tui`.

## Concepts
- process management
- system update blocking
- Hermes CLI

## Files
- `~/.hermes/logs/update.log`

_Importance: 4 · Confidence: 1_
