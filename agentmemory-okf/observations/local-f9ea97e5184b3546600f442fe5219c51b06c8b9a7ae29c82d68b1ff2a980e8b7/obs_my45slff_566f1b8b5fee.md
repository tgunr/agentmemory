---
type: CommandRun
title: himalaya envelope list fails with unexpected --folder argument
description: Terminal command attempted to list envelopes using unsupported flag
resource: agentmemory://observation/obs_my45slff_566f1b8b5fee
tags: ["CLI argument parsing", "himalaya email client", "command-line tool error", "commandrun"]
timestamp: 2026-12-26T08:30:06.459780+00:00
source: agentmemory
session_id: local-f9ea97e5184b3546600f442fe5219c51b06c8b9a7ae29c82d68b1ff2a980e8b7
importance: 5
confidence: 1
---
# Summary

A terminal command was run to check himalaya version and list envelopes from the INBOX folder. The version check succeeded (v2.1.0 on macOS aarch64), but the envelope list subcommand rejected the --folder flag, exiting with code 2 because this version only accepts --account as an argument for envelope list.

## Facts
- Command: /opt/homebrew/bin/himalaya --version; echo "---"; /opt/homebrew/bin/himalaya envelope list --account default --folder INBOX --page-size 15
- himalaya v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64
- Error: unexpected argument '--folder' found; usage is himalaya envelope list --account <NAME>
- Exit code: 2, duration: 804ms

## Concepts
- CLI argument parsing
- himalaya email client
- command-line tool error

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
