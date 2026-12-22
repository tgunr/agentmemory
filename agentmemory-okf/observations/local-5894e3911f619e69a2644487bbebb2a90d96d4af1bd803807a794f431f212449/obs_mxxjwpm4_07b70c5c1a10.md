---
type: CommandRun
title: Himalaya folder list command fails with unrecognized subcommand
description: Terminal command run against gmail and default accounts
resource: agentmemory://observation/obs_mxxjwpm4_07b70c5c1a10
tags: ["email CLI", "himalaya", "subcommand error", "commandrun"]
timestamp: 2026-12-21T17:30:49.900073+00:00
source: agentmemory
session_id: local-5894e3911f619e69a2644487bbebb2a90d96d4af1bd803807a794f431f212449
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email folders using himalaya for the gmail and default accounts, but the installed version does not support the `folder` subcommand, returning usage information instead. This indicates a version mismatch or missing feature in the himalaya installation for folder management.

## Facts
- Himalaya binary located at /opt/homebrew/bin/himalaya
- `folder list` subcommand is not recognized by the installed himalaya version
- Both accounts (gmail and default) returned identical "unrecognized subcommand 'folder'" error
- Exit code was 0 despite the subcommand error, indicating shell-level success

## Concepts
- email CLI
- himalaya
- subcommand error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
