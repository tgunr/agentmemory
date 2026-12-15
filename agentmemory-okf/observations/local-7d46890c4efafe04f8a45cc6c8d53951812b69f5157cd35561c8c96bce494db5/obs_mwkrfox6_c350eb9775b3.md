---
type: CommandRun
title: Himalaya command failure
description: Attempted to list envelopes via CLI
resource: agentmemory://observation/obs_mwkrfox6_c350eb9775b3
tags: ["CLI syntax error", "himalaya cli", "commandrun"]
timestamp: 2026-11-17T14:00:50.150606+00:00
source: agentmemory
session_id: local-7d46890c4efafe04f8a45cc6c8d53951812b69f5157cd35561c8c96bce494db5
importance: 2
confidence: 1
---
# Summary

The attempt to list envelopes using the Himalaya CLI failed because the --output flag is not a valid global argument for the command provided. The tool's syntax needs to be adjusted according to its help documentation.

## Facts
- Command executed: himalaya --output json envelope list --account default --page-size 40 after 2026-11-15
- Error: unexpected argument '--output' found
- Exit code: 2

## Concepts
- CLI syntax error
- himalaya cli

_Importance: 2 · Confidence: 1_
