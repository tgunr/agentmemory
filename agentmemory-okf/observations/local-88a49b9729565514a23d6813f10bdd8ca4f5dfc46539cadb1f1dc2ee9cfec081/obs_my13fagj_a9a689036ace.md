---
type: CommandRun
title: himalaya folder list failed: unrecognized subcommand 'folder'
description: Attempted to list mail folders via himalaya CLI for accounts default and gmail
resource: agentmemory://observation/obs_my13fagj_a9a689036ace
tags: ["himalaya CLI mail client", "unrecognized subcommand error", "mail folder listing", "CLI usage output", "commandrun"]
timestamp: 2026-12-24T05:00:27.955264+00:00
source: agentmemory
session_id: local-88a49b9729565514a23d6813f10bdd8ca4f5dfc46539cadb1f1dc2ee9cfec081
importance: 2
confidence: 1
---
# Summary

A terminal command tried to list mail folders using the himalaya CLI for the default and gmail accounts, but the installed binary rejected the 'folder' subcommand. This means folder enumeration needs a different himalaya command or a newer/older version, and the exit code should not be trusted when piping through tail.

## Facts
- Command ran /opt/homebrew/bin/himalaya folder list --account default and --account gmail, piping output through tail -20 with a 120s timeout.
- Both invocations returned "error: unrecognized subcommand 'folder'" followed by himalaya usage text, indicating the installed himalaya version lacks a 'folder' subcommand.
- Reported exit_code was 0 because the pipeline's final tail command succeeded, masking the underlying failure.

## Concepts
- himalaya CLI mail client
- unrecognized subcommand error
- mail folder listing
- CLI usage output

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
