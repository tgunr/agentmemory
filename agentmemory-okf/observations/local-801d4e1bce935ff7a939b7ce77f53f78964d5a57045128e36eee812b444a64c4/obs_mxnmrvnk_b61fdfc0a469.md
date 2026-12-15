---
type: discovery
title: Skill documentation for Himalaya Email CLI
description: Retrieving productivity-tools reference file
resource: agentmemory://observation/obs_mxnmrvnk_b61fdfc0a469
tags: ["CLI email client", "IMAP/SMTP configuration", "TOML configuration", "himalaya CLI", "email automation", "discovery"]
timestamp: 2026-12-14T18:53:21.536519+00:00
source: agentmemory
session_id: local-801d4e1bce935ff7a939b7ce77f53f78964d5a57045128e36eee812b444a64c4
importance: 5
confidence: 1
---
# Summary

The agent retrieved the 'productivity-tools' skill documentation from references/himalaya.md. This provides critical setup instructions, configuration requirements, and a major warning regarding folder alias syntax to prevent duplicate email sending.

## Facts
- Himalaya is a CLI email client using IMAP, SMTP, Notmuch, or Sendmail.
- Requires Himalaya CLI installed and configuration at ~/.config/himalaya/config.toml.
- Crucial configuration note: v1.2.0+ requires plural folder alias syntax (e.g., `folder.aliases.sent`) instead of the old singular form to avoid duplicate emails on Gmail.
- Integration with Hermes suggests using piped input for composing emails for better reliability.

## Concepts
- CLI email client
- IMAP/SMTP configuration
- TOML configuration
- himalaya CLI
- email automation

## Files
- `references/himalaya.md`

_Importance: 5 · Confidence: 1_
