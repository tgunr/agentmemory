---
type: CommandRun
title: Inspect HermesCLI constructor signature
description: Introspection of the cli module via Python
resource: agentmemory://observation/obs_mt4cxv01_18cbf08e5511
tags: ["Python introspection", "CLI architecture", "class constructor signature", "commandrun"]
timestamp: 2026-08-22T12:31:37.774768+00:00
source: agentmemory
session_id: 20260822_064529_ad7c65
importance: 5
confidence: 0.9
---
# Summary

The agent ran a Python introspection script to determine the exact initialization parameters for the HermesCLI class. This is necessary to understand how to properly instantiate the CLI for programmatic usage.

## Facts
- The cli module is located at /Users/davec/.hermes/hermes-agent/cli.py
- HermesCLI.__init__ accepts the following parameters: self, model, toolsets, provider, reasoning, api_key, base_url, max_turns, run_budget, verbose, compact, resume, checkpoints, pass_session_id, ignore_rules

## Concepts
- Python introspection
- CLI architecture
- class constructor signature

## Files
- `/Users/davec/.hermes/hermes-agent/cli.py`

_Importance: 5 · Confidence: 0.9_
