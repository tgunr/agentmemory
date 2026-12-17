---
type: discovery
title: Himalaya Email CLI Skill Documentation
description: Overview of Himalaya CLI integration for email management
resource: agentmemory://observation/obs_mwnmb5vs_77b4672127db
tags: ["CLI email client", "IMAP/SMTP", "TOML configuration", "folder aliases", "himalaya CLI", "discovery"]
timestamp: 2026-11-19T14:00:39.301560+00:00
source: agentmemory
session_id: local-80bbd7d1e1f2fee3cc61e6d12df67e30ab4cd1f8023f1d08ec90ac04ce5c960e
importance: 5
confidence: 1
---
# Summary

The agent discovered the documentation for the Himalaya Email CLI skill. This provides the technical requirements, configuration patterns (specifically regarding folder aliases to prevent bugs), and command structures for managing emails via the terminal.

## Facts
- Himalaya is a CLI email client supporting IMAP, SMTP, Notmuch, and Sendmail.
- Different from Hermes Email gateway; this skill enables the agent to operate a mailbox via the terminal.
- Configuration requires `~/.config/himalaya/config.toml`.
- Crucial syntax note: Use `folder.aliases.X` (plural) instead of the deprecated `[accounts.NAME.folder.alias]` to avoid duplicate email sends on Gmail.
- Structured data can be obtained using the `--output json` flag.
- Interactive configuration requires `pty=true` in terminal tools.

## Concepts
- CLI email client
- IMAP/SMTP
- TOML configuration
- folder aliases
- himalaya CLI

## Files
- `references/himalaya.md`

_Importance: 5 · Confidence: 1_
