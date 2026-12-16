---
type: discovery
title: Investigate himalaya CLI and config
description: Exploring email management tool capabilities and existing configuration
resource: agentmemory://observation/obs_mtfa81t6_f2e79e1d10d3
tags: ["CLI email client", "IMAP/SMTP configuration", "command-based authentication", "himalaya CLI", "discovery"]
timestamp: 2026-08-30T04:01:02.247641+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260829_230021
importance: 4
confidence: 1
---
# Summary

The user inspected the 'himalaya' command-line tool help documentation and examined the local configuration file. This reveals the tool's ability to filter and sort emails and shows how the existing IMAP/SMTP accounts are set up using command-based authentication.

## Facts
- himalaya is an email client CLI tool.
- The 'envelope list' command supports complex filter/sort queries (date, from, to, subject, body, flag).
- The default account is configured via IMAP (imap.gmail.com) and SMTP (smtp.gmail.com).
- Authentication uses an 'auth.cmd' mechanism executing 'echo' for credentials.

## Concepts
- CLI email client
- IMAP/SMTP configuration
- command-based authentication
- himalaya CLI

## Files
- `~/.config/himalaya/config.toml`

_Importance: 4 · Confidence: 1_
