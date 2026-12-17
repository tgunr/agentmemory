---
type: CommandRun
title: Failed himalaya message list command
description: Attempting to list messages for a specific account
resource: agentmemory://observation/obs_mtq5e75h_19d6cd95a8fc
tags: ["CLI subcommand error", "himalaya CLI", "commandrun"]
timestamp: 2026-09-06T18:31:18.899694+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_133020
importance: 2
confidence: 1
---
# Summary

The user attempted to list messages using the 'himalaya' CLI tool, but the tool rejected the 'list' subcommand. The command syntax is incorrect according to the CLI's usage output.

## Facts
- Command executed: himalaya message list --account default envelope 112077
- Command failed with error: unrecognized subcommand 'list'
- Exit code: 0 (though command logic failed)

## Concepts
- CLI subcommand error
- himalaya CLI

_Importance: 2 · Confidence: 1_
