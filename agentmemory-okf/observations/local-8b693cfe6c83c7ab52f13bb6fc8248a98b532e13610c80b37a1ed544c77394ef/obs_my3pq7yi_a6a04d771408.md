---
type: CommandRun
title: Himalaya folder list command fails - unrecognized subcommand
description: Terminal command listing email folders via himalaya CLI
resource: agentmemory://observation/obs_my3pq7yi_a6a04d771408
tags: ["himalaya CLI", "email folder listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-26T01:00:21.834161+00:00
source: agentmemory
session_id: local-8b693cfe6c83c7ab52f13bb6fc8248a98b532e13610c80b37a1ed544c77394ef
importance: 4
confidence: 1
---
# Summary

A terminal command attempted to list email folders using himalaya CLI for both default and gmail accounts, but the 'folder' subcommand is not recognized by the installed version of himalaya. The command completed with exit code 0 and status ok, though the output contained errors for both accounts, indicating the folder listing feature may not be available or the subcommand name is incorrect.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya folder list --account default and --account gmail
- Both commands returned "error: unrecognized subcommand 'folder'" with usage hint
- Exit code was 0 despite the error message in output
- Command duration was 350ms, status ok, is_error false
- Task ID: cron:4146a8cc1cca:cfb80f196347467ab3914b330d38c2a9

## Concepts
- himalaya CLI
- email folder listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
