---
type: CommandRun
title: Inspected Himalaya CLI help output
description: Terminal command ran `/opt/homebrew/bin/himalaya --help` successfully.
resource: agentmemory://observation/obs_mxzq4n9e_9f592f287c81
tags: ["Himalaya CLI", "email management", "IMAP/JMAP/Gmail/MSGraph APIs", "TOML configuration", "CLI subcommand structure", "commandrun"]
timestamp: 2026-12-23T06:00:30.146423+00:00
source: agentmemory
session_id: local-020a03729a783769e316e82f0f54ee5ea9f36ac6b813dc99ed76d1844da87bad
importance: 2
confidence: 1
---
# Summary

The terminal command successfully displayed the Himalaya CLI help, revealing its email management capabilities and configuration/account options. This establishes the available subcommand surface for later email-related automation or investigation.

## Facts
- Himalaya is a CLI for managing email, with top-level commands including mailbox, envelope, flag, message, attachment, imap, jmap, gmail, msgraph, maildir, m2dir, smtp, configure, account, completion, manual, json-schema, and help.
- Running `himalaya` with no command offers to generate an account discovered from the email address, and `himalaya configure` performs configuration later.
- The `-c` or `--config` option overrides the default configuration file path and supports shell-expanded, canonicalized, colon-delimited multiple paths; `HIMALAYA_CONFIG` is an environment variable for config.
- The `-a` or `--account` option selects an account; the command exited with code 0.

## Concepts
- Himalaya CLI
- email management
- IMAP/JMAP/Gmail/MSGraph APIs
- TOML configuration
- CLI subcommand structure

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 2 · Confidence: 1_
