---
type: CommandRun
title: himalaya folder list failed - unrecognized subcommand
description: Installed himalaya CLI version doesn't support 'folder' subcommand
resource: agentmemory://observation/obs_my1r105f_78af1f2e7aad
tags: ["himalaya CLI", "email client", "command line", "commandrun"]
timestamp: 2026-12-24T16:01:12.195722+00:00
source: agentmemory
session_id: local-d2acf493ff7a6080c7995747f45c5b54a53071f8d1427376844bce853327df42
importance: 2
confidence: 1
---
# Summary

Attempted to list Gmail folders using the himalaya CLI, but the installed version does not recognize the 'folder' subcommand. Need to inspect available commands via --help to find the correct syntax for listing folders/mailboxes.

## Facts
- Command run: /opt/homebrew/bin/himalaya folder list --account gmail
- Error: "unrecognized subcommand 'folder'"
- Exit code reported as 0 despite error output

## Concepts
- himalaya CLI
- email client
- command line

_Importance: 2 · Confidence: 1_
