---
type: CommandRun
title: Checked himalaya version and envelope list help
description: Terminal command: himalaya --version; himalaya envelope list --help
resource: agentmemory://observation/obs_mxyru7ho_f2a3d43e74ff
tags: ["himalaya email CLI", "envelope list command", "command-line help", "commandrun"]
timestamp: 2026-12-22T14:00:36.204168+00:00
source: agentmemory
session_id: local-301f211bf9976f1af2955f032750616f5f1ca18e3f5e57ca654f7b80cefe43fd
importance: 3
confidence: 1
---
# Summary

Ran `himalaya --version` and `himalaya envelope list --help` to inspect the CLI email client. Version 2.1.0 is installed on macOS aarch64 with multiple protocol backends enabled. The help output documented envelope list options including mailbox filtering, pagination, recipient rendering, JSON output, and backend selection.

## Facts
- himalaya v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build: macos aarch64; git revision unknown
- `envelope list` lists envelopes for active account ordered by date descending, most recent first
- Default page size falls back to 25 if config value is unset
- Supported backends: auto, imap, jmap, gmail, msgraph, maildir, m2dir, pimdir, smtp

## Concepts
- himalaya email CLI
- envelope list command
- command-line help

_Importance: 3 · Confidence: 1_
