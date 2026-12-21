---
type: FileRead
title: Viewed Himalaya Email CLI skill documentation
description: skill_view retrieved references/himalaya.md for productivity-tools
resource: agentmemory://observation/obs_mtk8pjdd_da4c7ccf72b3
tags: ["CLI email client", "IMAP/SMTP configuration", "TOML folder aliases", "Hermes integration", "fileread"]
timestamp: 2026-09-02T15:17:29.801950+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 5
confidence: 1
---
# Summary

The skill_view tool loaded the Himalaya Email CLI skill documentation from references/himalaya.md. The document describes a terminal email client distinct from the Hermes gateway, covering installation, configuration, folder alias pitfalls, and Hermes integration patterns for programmatic email operations.

## Facts
- Skill name: productivity-tools, file: references/himalaya.md
- Himalaya is a CLI email client supporting IMAP, SMTP, Notmuch, and Sendmail backends
- This skill is separate from the Hermes Email gateway adapter which uses Hermes' built-in IMAP/SMTP adapter
- Prerequisites: himalaya CLI installed, config at ~/.config/himalaya/config.toml, IMAP/SMTP credentials
- Installation options: pre-built binary via install.sh, Homebrew (brew install himalaya), or cargo install himalaya --locked
- Folder alias syntax uses folder.aliases.X (plural, dotted keys) under [accounts.NAME]; pre-v1.2.0 [accounts.NAME.folder.alias] form is silently ignored
- Himalaya v1.2.0+ ignores the old alias sub-section, causing save-to-Sent failures on Gmail and duplicate emails on retry
- Recommended composition: cat << EOF | himalaya template send; use --output json for structured output
- himalaya account configure requires PTY mode: terminal(command="himalaya account configure", pty=true)

## Concepts
- CLI email client
- IMAP/SMTP configuration
- TOML folder aliases
- Hermes integration

## Files
- `references/himalaya.md`
- `references/configuration.md`
- `references/message-composition.md`

_Importance: 5 · Confidence: 1_
