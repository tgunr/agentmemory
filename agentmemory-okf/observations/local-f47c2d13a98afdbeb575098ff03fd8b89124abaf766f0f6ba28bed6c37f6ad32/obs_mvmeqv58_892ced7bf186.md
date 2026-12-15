---
type: CommandRun
title: himalaya envelope list command failed
description: Attempted to list envelopes via CLI with invalid arguments
resource: agentmemory://observation/obs_mvmeqv58_892ced7bf186
tags: ["CLI argument error", "himalaya CLI", "commandrun"]
timestamp: 2026-10-24T13:01:26.440120+00:00
source: agentmemory
session_id: local-f47c2d13a98afdbeb575098ff03fd8b89124abaf766f0f6ba28bed6c37f6ad32
importance: 2
confidence: 1
---
# Summary

An attempt was made to list envelopes from the default account using JSON output and pagination. The command failed because the 'himalaya' CLI tool does not recognize the '--output' argument in this context.

## Facts
- Command used: himalaya envelope list --account default --output json --page-size 40 after 2026-10-22
- Error: unexpected argument '--output' found
- The himalaya CLI version being used does not support the '--output' flag for the 'envelope list' subcommand

## Concepts
- CLI argument error
- himalaya CLI

_Importance: 2 · Confidence: 1_
