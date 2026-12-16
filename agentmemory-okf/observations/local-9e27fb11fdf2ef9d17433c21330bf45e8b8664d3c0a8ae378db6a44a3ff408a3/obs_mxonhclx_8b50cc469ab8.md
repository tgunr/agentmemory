---
type: FileRead
title: Read Himalaya Email CLI skill documentation
description: Reviewing productivity-tools reference for email management
resource: agentmemory://observation/obs_mxonhclx_8b50cc469ab8
tags: ["CLI email client", "IMAP/SMTP", "TOML configuration", "Himalaya CLI", "folder aliases", "fileread"]
timestamp: 2026-12-15T12:00:56.085450+00:00
source: agentmemory
session_id: local-9e27fb11fdf2ef9d17433c21330bf45e8b8664d3c0a8ae378db6a44a3ff408a3
importance: 4
confidence: 1
---
# Summary

The agent retrieved the documentation for the Himalaya Email CLI skill. This provides the necessary configuration patterns, installation steps, and a critical warning regarding folder alias syntax to prevent duplicate email sending.

## Facts
- Himalaya is a CLI email client supporting IMAP, SMTP, Notmuch, or Sendmail.
- Requires external `himalaya` CLI installed and a configuration file at `~/.config/himalaya/config.toml`.
- Critical syntax warning: Use `folder.aliases.X` (plural) instead of the deprecated `[accounts.NAME.folder.alias]` to avoid duplicate emails on Gmail due to failed folder mapping after SMTP delivery.
- Recommended method for composing/replying is piped input (e.g., `cat << EOF | himalaya template send`).

## Concepts
- CLI email client
- IMAP/SMTP
- TOML configuration
- Himalaya CLI
- folder aliases

## Files
- `references/himalaya.md`

_Importance: 4 · Confidence: 1_
