---
type: CommandRun
title: Terminal command failed due to invalid himalaya argument
description: Attempted to list himalaya envelopes with incorrect flags
resource: agentmemory://observation/obs_mxobssig_ee560bc64643
tags: ["CLI argument error", "himalaya cli", "command line interface", "commandrun"]
timestamp: 2026-12-15T06:33:54.520059+00:00
source: agentmemory
session_id: local-3b93fa29234d504a15deba2d285e7b229ff73befc5fbb6375af26ea161e4e9f3
importance: 3
confidence: 1
---
# Summary

An attempt was made to list email envelopes for a specific date using the himalaya CLI. The command failed because the '-f' flag is invalid for the 'envelope list' subcommand, requiring a correction to the command syntax.

## Facts
- Command used: timeout 50 himalaya envelope list --account default -f INBOX "date 2026-12-14"
- Error message: unexpected argument '-f' found
- The 'himalaya' CLI does not recognize the '-f' flag for the 'envelope list' command

## Concepts
- CLI argument error
- himalaya cli
- command line interface

_Importance: 3 · Confidence: 1_
