---
type: CommandRun
title: himalaya envelope list rejects --folder argument
description: Cron task probed Himalaya email CLI v2.1.0 on macOS aarch64
resource: agentmemory://observation/obs_my3qsi3y_38fadd6871bc
tags: ["himalaya CLI", "envelope list command", "email client", "commandrun"]
timestamp: 2026-12-26T01:30:07.918686+00:00
source: agentmemory
session_id: local-0cc4f4330cc735e0efc4dfeffbc8e3cc57774505f26b54a96e725380b117ca1d
importance: 5
confidence: 1
---
# Summary

A cron-triggered terminal command checked the Himalaya CLI version and attempted to list envelopes from the INBOX folder. The version check succeeded, but the envelope list subcommand does not accept a --folder argument, revealing that folder selection is not part of this subcommand's interface in v2.1.0.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya, build: macos aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command `himalaya envelope list --account default --folder INBOX --page-size 25` failed with: error: unexpected argument '--folder' found
- Correct usage per CLI: himalaya envelope list --account <NAME> (no --folder flag supported)
- Overall terminal exit_code was 0 because output was piped through head; himalaya itself returned an error

## Concepts
- himalaya CLI
- envelope list command
- email client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
