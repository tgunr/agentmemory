---
type: CommandRun
title: himalaya envelope list failed: --folder unsupported
description: Attempted to list emails in Junk folder
resource: agentmemory://observation/obs_mxzufxng_718ad7156fb8
tags: ["himalaya CLI", "email folder listing", "command argument error", "commandrun"]
timestamp: 2026-12-23T08:01:15.292510+00:00
source: agentmemory
session_id: local-1c2561cc90bb1d325ed92219d14bb90c085b1b0fe4eb5aced5572ade8b30f7ca
importance: 3
confidence: 1
---
# Summary

The agent tried to list emails in the Junk folder using himalaya's --folder flag, but this version of himalaya does not accept --folder as an argument. The command must be retried using the supported syntax, likely via a different mechanism for selecting folders.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account default --folder Junk --page-size 25
- Error: unexpected argument '--folder' found
- Supported usage: himalaya envelope list --account <NAME>
- Exit code reported 0 despite error in output

## Concepts
- himalaya CLI
- email folder listing
- command argument error

_Importance: 3 · Confidence: 1_
