---
type: CommandRun
title: Himalaya envelope list command failed
description: Attempting to list envelopes using the terminal
resource: agentmemory://observation/obs_mx3c599n_ae49c5f5cc48
tags: ["CLI configuration", "backend configuration", "himalaya CLI", "commandrun"]
timestamp: 2026-11-30T14:00:26.411245+00:00
source: agentmemory
session_id: local-c14787bcb7fb73bf86111f675c9a0b155fe83c678631300fda8215ca3a231b33
importance: 4
confidence: 1
---
# Summary

The attempt to list envelopes via the Himalaya CLI failed because no backend is configured for the 'default' account. The tool suggested using --log-level for more verbosity to debug the configuration issue.

## Facts
- Command executed: himalaya envelope list --account default --page-size 20
- Error: No backend matching `auto` is configured for this account
- Exit code: 1

## Concepts
- CLI configuration
- backend configuration
- himalaya CLI

_Importance: 4 · Confidence: 1_
