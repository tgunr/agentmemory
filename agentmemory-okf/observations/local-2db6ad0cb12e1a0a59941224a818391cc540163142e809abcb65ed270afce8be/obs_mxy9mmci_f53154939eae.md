---
type: CommandRun
title: himalaya folder list fails with unrecognized subcommand
description: Terminal command listing email folders for default and gmail accounts
resource: agentmemory://observation/obs_mxy9mmci_f53154939eae
tags: ["himalaya email CLI", "terminal command execution", "CLI subcommand discovery", "commandrun"]
timestamp: 2026-12-22T05:30:49.122756+00:00
source: agentmemory
session_id: local-2db6ad0cb12e1a0a59941224a818391cc540163142e809abcb65ed270afce8be
importance: 3
confidence: 1
---
# Summary

The agent attempted to list mail folders using the himalaya CLI for two accounts, but the 'folder' subcommand is not recognized by the installed binary. This indicates an incorrect subcommand name or incompatible himalaya version.

## Facts
- Command executed: cd ~; /opt/homebrew/bin/himalaya folder list --account default ... ; /opt/homebrew/bin/himalaya folder list --account gmail ...
- Both accounts returned: error: unrecognized subcommand 'folder'
- Exit code was 0 despite errors; duration 295ms; status ok

## Concepts
- himalaya email CLI
- terminal command execution
- CLI subcommand discovery

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
