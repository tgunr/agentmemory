---
type: CommandRun
title: Himalaya envelope list command rejected invalid argument
description: User attempted to filter envelopes by date using unsupported 'after' argument
resource: agentmemory://observation/obs_mxvwygjd_bbe4b931bc5c
tags: ["CLI command syntax", "himalaya email client", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-20T14:00:34.103313+00:00
source: agentmemory
session_id: local-ec0135cb89ec74c7472206261371415fc6d7d9a679d40ed6341d870bf46e5b2d
importance: 3
confidence: 1
---
# Summary

The user tried to list email envelopes from the default account, limited to 30 items, filtered after December 17, 2026. The himalaya CLI rejected the command because 'after' is not a recognized argument for the envelope list subcommand, returning exit code 2. The user should consult 'himalaya envelope list --help' to find the correct date-filtering syntax.

## Facts
- Command: himalaya envelope list -a default -s 30 after 2026-12-17
- Error: unexpected argument 'after' found
- Exit code: 2
- The himalaya CLI does not accept a positional 'after' argument for envelope list

## Concepts
- CLI command syntax
- himalaya email client
- command-line argument parsing

_Importance: 3 · Confidence: 1_
