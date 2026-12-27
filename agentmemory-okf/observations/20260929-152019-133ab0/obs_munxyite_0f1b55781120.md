---
type: decision
title: Updated git workflow memory for hermes-agent repo
description: Replaced memory entry with refined push/fork workflow details
resource: agentmemory://observation/obs_munxyite_0f1b55781120
tags: ["git workflow", "fork push strategy", "memory update", "decision"]
timestamp: 2026-09-30T10:07:20.255546+00:00
source: agentmemory
session_id: 20260929_152019_133ab0
importance: 5
confidence: 1
---
# Summary

A memory entry about git workflow in ~/.hermes/hermes-agent was replaced with more detailed guidance. The new entry clarifies that local `main` tracks tg/main, fixes should be pushed as topic branches to the tgunr fork (`tg`), and `origin` (NousResearch upstream) is unpushable due to a pre-push hook. The old `local` branch is retired.

## Facts
- Memory replace action succeeded on target "user"
- Repo ~/.hermes/hermes-agent uses local `main` tracking tg/main (upstream HEAD + personal commits)
- Fixes pushed as topic branch to fork `tg` (tgunr/hermes-agent)
- `origin` points to upstream NousResearch and is unpushable due to pre-push hook
- Old `local` branch retired; no unique commits missing from main

## Concepts
- git workflow
- fork push strategy
- memory update

## Files
- `~/.hermes/hermes-agent`

_Importance: 5 · Confidence: 1_
