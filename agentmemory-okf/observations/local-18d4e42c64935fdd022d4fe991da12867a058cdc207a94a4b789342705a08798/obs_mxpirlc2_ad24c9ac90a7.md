---
type: CommandRun
title: Explore himalaya envelope CLI
description: Running help command for himalaya envelope
resource: agentmemory://observation/obs_mxpirlc2_ad24c9ac90a7
tags: ["CLI help", "message envelopes", "mail protocols", "himalaya", "commandrun"]
timestamp: 2026-12-16T02:36:42.050431+00:00
source: agentmemory
session_id: local-18d4e42c64935fdd022d4fe991da12867a058cdc207a94a4b789342705a08798
importance: 2
confidence: 1
---
# Summary

The user executed the help command for the himalaya envelope tool to understand its interface and capabilities. This reveals the CLI structure for managing message metadata across various mail backends.

## Facts
- The command used was /opt/homebrew/bin/himalaya envelope --help
- An envelope is defined as a message headers subset containing metadata about a message
- Available subcommands: list (ls), search (sr), and help
- Supports multiple backends including imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, and smtp
- Configuration can be managed via HIMALAYA_CONFIG environment variable or -c flag
- Supports JSON output via the --json flag

## Concepts
- CLI help
- message envelopes
- mail protocols
- himalaya

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
