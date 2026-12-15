---
type: CommandRun
title: Failed himalaya envelope list command
description: Attempted to list envelopes with invalid arguments
resource: agentmemory://observation/obs_mwkrfjv5_de44d2483962
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-11-17T14:00:43.596066+00:00
source: agentmemory
session_id: local-7d46890c4efafe04f8a45cc6c8d53951812b69f5157cd35561c8c96bce494db5
importance: 2
confidence: 1
---
# Summary

An attempt was made to list envelopes via the himalaya CLI using JSON formatting and pagination. The command failed because the '--output' flag is not a valid argument for this specific subcommand.

## Facts
- Command used: himalaya envelope list --account default --output json --page-size 40 after 2026-11-15
- Error: unexpected argument '--output' found
- The 'himalaya' CLI does not support '--output' for the 'envelope list' command

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 2 · Confidence: 1_
