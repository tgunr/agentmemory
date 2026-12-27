---
type: CommandRun
title: Himalaya 'folder list' subcommand unrecognized
description: CLI version does not support 'folder' subcommand
resource: agentmemory://observation/obs_my1r10bm_be483d18b8fb
tags: ["himalaya CLI", "email folder listing", "commandrun"]
timestamp: 2026-12-24T16:01:12.418373+00:00
source: agentmemory
session_id: local-d2acf493ff7a6080c7995747f45c5b54a53071f8d1427376844bce853327df42
importance: 2
confidence: 1
---
# Summary

The 'himalaya folder list' command failed because this installed Himalaya version does not recognize the 'folder' subcommand. An alternative subcommand (such as 'mailbox' or 'folders') is likely needed to list mail folders.

## Facts
- Command: /opt/homebrew/bin/himalaya folder list --account default
- Exit code 0 but output reports error: unrecognized subcommand 'folder'
- Himalaya CLI usage hint printed instead of folder listing

## Concepts
- himalaya CLI
- email folder listing

_Importance: 2 · Confidence: 1_
