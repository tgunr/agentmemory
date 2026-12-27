---
type: CommandRun
title: hermes fallback --help shows subcommands
description: CLI help for managing the fallback provider chain
resource: agentmemory://observation/obs_mxudx4ic_15f9c95ce87e
tags: ["fallback providers", "hermes CLI", "provider chain", "commandrun"]
timestamp: 2026-12-19T12:19:52.980778+00:00
source: agentmemory
session_id: local-e309da6313138da251d3b471a031a88b77a44982b5906762c2858db3eb0e7755
importance: 2
confidence: 1
---
# Summary

Ran `hermes fallback --help` to inspect available subcommands for managing the fallback provider chain. The CLI supports listing, adding, removing, clearing, and checking fallback entries, which are tried in order when the primary model fails.

## Facts
- Command: `hermes fallback --help` exited 0 with no error
- Subcommands: list (ls), add, remove (rm), clear, check
- Purpose: manage fallback provider chain tried in order when primary model fails with rate-limit, overload, or connection errors
- `add` picks a provider + model via the same picker as `hermes model` and appends to chain
- `check` verifies each fallback entry is usable without starting an agent session, exits 1 if not

## Concepts
- fallback providers
- hermes CLI
- provider chain

_Importance: 2 · Confidence: 1_
