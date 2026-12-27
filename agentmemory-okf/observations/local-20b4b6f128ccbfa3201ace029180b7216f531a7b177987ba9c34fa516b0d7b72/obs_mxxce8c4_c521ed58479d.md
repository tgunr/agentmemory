---
type: Observation
title: Viewed productivity-tools skill documentation for Himalaya Email CLI
description: references/himalaya.md via skill_view tool
resource: agentmemory://observation/obs_mxxce8c4_c521ed58479d
tags: ["Himalaya CLI", "email client IMAP SMTP", "folder aliases v1.2.0", "Hermes integration", "productivity-tools skill", "observation"]
timestamp: 2026-12-21T14:00:30.388086+00:00
source: agentmemory
session_id: local-20b4b6f128ccbfa3201ace029180b7216f531a7b177987ba9c34fa516b0d7b72
importance: 4
confidence: 1
---
# Summary

The agent retrieved the productivity-tools skill documentation describing the Himalaya Email CLI. The notes cover installation, configuration, a critical v1.2.0 folder alias syntax change that can cause duplicate emails on Gmail, and Hermes integration patterns for reading versus composing mail.

## Facts
- skill_view returned success for the productivity-tools skill at references/himalaya.md
- Himalaya is a terminal email client supporting IMAP, SMTP, Notmuch, and Sendmail backends
- It is separate from the Hermes Email gateway adapter and requires the external himalaya CLI
- Config lives at ~/.config/himalaya/config.toml; installation via curl script, Homebrew, or cargo
- himalaya v1.2.0+ uses folder.aliases.X dotted keys; the old singular [accounts.NAME.folder.alias] form is silently ignored, breaking Gmail save-to-Sent and causing duplicate emails on retry
- Hermes integration supports read/list/search/move/delete directly; composing via piped input is recommended over interactive editor mode

## Concepts
- Himalaya CLI
- email client IMAP SMTP
- folder aliases v1.2.0
- Hermes integration
- productivity-tools skill

## Files
- `references/himalaya.md`

_Importance: 4 · Confidence: 1_
