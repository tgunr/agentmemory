---
type: Error
title: PyYAML module missing when reading config.yaml
description: Attempt to inspect quick_commands.optimize.command failed
resource: agentmemory://observation/obs_mt3dzvz5_df6e30699171
tags: ["PyYAML", "config parsing", "quick_commands", "error"]
timestamp: 2026-08-21T20:13:25.790415+00:00
source: agentmemory
session_id: 20260821_090052_235c9e
importance: 2
confidence: 1
---
# Summary

A Python one-liner attempted to load /Users/davec/.hermes/config.yaml using PyYAML to inspect the optimize quick command template, but PyYAML is not installed in the active interpreter, so the import failed and no value was printed.

## Facts
- Command: python3 one-liner inserting /Users/davec/.hermes/hermes-agent into sys.path then importing yaml
- Target file: /Users/davec/.hermes/config.yaml
- Goal: print cfg['quick_commands']['optimize']['command']
- Failure: ModuleNotFoundError: No module named 'yaml'
- No command template value was retrieved

## Concepts
- PyYAML
- config parsing
- quick_commands

## Files
- `/Users/davec/.hermes/config.yaml`

_Importance: 2 · Confidence: 1_
