---
type: CommandRun
title: Failed himalaya folder list command
description: Attempting to list Gmail folders via himalaya CLI
resource: agentmemory://observation/obs_mxoxqnz4_7a94818a9c6c
tags: ["CLI subcommand error", "himalaya CLI", "Gmail folder management", "commandrun"]
timestamp: 2026-12-15T16:48:06.880184+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 3
confidence: 1
---
# Summary

An attempt was made to list folders in a Gmail account using the himalaya CLI. The command failed because 'folder' is not a valid subcommand for this tool, indicating a syntax error in the usage of himalaya.

## Facts
- Command executed: export PATH=/opt/homebrew/bin:$PATH\nhimalaya folder list --account gmail 2&>1 | head -40
- Error received: unrecognized subcommand 'folder'
- The himalaya CLI tool does not support 'folder' as a subcommand

## Concepts
- CLI subcommand error
- himalaya CLI
- Gmail folder management

_Importance: 3 · Confidence: 1_
