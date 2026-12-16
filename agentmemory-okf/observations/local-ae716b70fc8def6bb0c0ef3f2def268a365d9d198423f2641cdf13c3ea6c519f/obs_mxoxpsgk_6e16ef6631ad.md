---
type: discovery
title: System environment and Himalaya configuration discovery
description: Investigating Himalaya installation and local data directories
resource: agentmemory://observation/obs_mxoxpsgk_6e16ef6631ad
tags: ["himalaya configuration", "cron directory structure", "rustls-ring", "email protocols (IMAP, JMAP, SMTP)", "discovery"]
timestamp: 2026-12-15T16:47:26.036711+00:00
source: agentmemory
session_id: local-ae716b70fc8def6bb0c0ef3f2def268a365d9d198423f2641cdf13c3ea6c519f
importance: 4
confidence: 1
---
# Summary

The system executed a multi-command shell script to inspect the Himalaya configuration, locate the binary, and list contents of the Hermes cron directory. This provides a map of the application's runtime data, configuration, and installation path.

## Facts
- Himalaya version: v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Himalaya binary location: /opt/homebrew/bin/himalaya
- Configuration file: ~/.config/himalaya/config.toml
- Cron/data directory: ~/.hermes/cron/ contains multiple .db, .json, and .jsonl files (deliveries.db, executions.db, jobs.json, etc.)
- Hostname: Mini.local

## Concepts
- himalaya configuration
- cron directory structure
- rustls-ring
- email protocols (IMAP, JMAP, SMTP)

## Files
- `~/.config/himalaya/config.toml`
- `~/.hermes/cron/deliveries.db`
- `~/.hermes/cron/executions.db`
- `~/.hermes/cron/jobs.json`

_Importance: 4 · Confidence: 1_
