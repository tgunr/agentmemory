---
type: CommandRun
title: Himalaya envelope list rejects unsupported --folder flag
description: Terminal command run on macOS with himalaya v2.1.0
resource: agentmemory://observation/obs_mxz6tsxp_b78d787220a5
tags: ["Himalaya CLI", "email client command-line interface", "CLI argument parsing", "commandrun"]
timestamp: 2026-12-22T21:00:11.581071+00:00
source: agentmemory
session_id: local-cc2efce1e01d9e76b5b10dd93082f4ff80b18dcc0411babfce72754f9bb010b0
importance: 4
confidence: 1
---
# Summary

A terminal command was run to check himalaya version and list email envelopes from INBOX. The version check succeeded (v2.1.0 with smtp, imap, jmap, gmail, maildir, and other features), but the envelope list command failed because himalaya does not accept a --folder argument. The CLI only supports --account <NAME> for listing envelopes.

## Facts
- Himalaya v2.1.0 installed via Homebrew on macOS aarch64
- Command attempted: himalaya envelope list --account default --folder INBOX --page-size 25
- Error returned: "unexpected argument '--folder' found"
- Correct usage per CLI help: himalaya envelope list --account <NAME>
- --folder flag is not supported by the envelope list subcommand
- Exit code was 0 despite error, likely due to piping through tail

## Concepts
- Himalaya CLI
- email client command-line interface
- CLI argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
