---
type: CommandRun
title: Verify Himalaya installation and configuration
description: Checking version, config location, and relevant environment variables
resource: agentmemory://observation/obs_mxnp6oik_82f35b84c172
tags: ["himalaya email client", "imap/smtp configuration", "environment variables", "commandrun"]
timestamp: 2026-12-14T20:00:51.356219+00:00
source: agentmemory
session_id: local-5bad0fe3fe6a19b4695e3f0865dff443a879fe502d5ca31b407c2053f505efe3
importance: 3
confidence: 1
---
# Summary

The agent executed a diagnostic command to verify the Himalaya email client's environment. It successfully identified the binary path, version features, existing config files, and relevant environment variables.

## Facts
- Himalaya version 2.1.0 is installed at /opt/homebrew/bin/himalaya
- Supported features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Configuration file is located at ~/.config/himalaya/config.toml
- GMAIL_APP_PW environment variable is present

## Concepts
- himalaya email client
- imap/smtp configuration
- environment variables

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
