---
type: discovery
title: Investigate Himalaya CLI configuration and accounts
description: Running diagnostic commands to inspect email client setup
resource: agentmemory://observation/obs_mxnslsxv_557c0182a119
tags: ["CLI configuration", "IMAP/SMTP", "himalaya email client", "TOML configuration", "discovery"]
timestamp: 2026-12-14T21:36:35.779107+00:00
source: agentmemory
session_id: local-0d04c60c94b5c70764dffe2738a53f81a9d351c32fa565704cc85d7957837812
importance: 3
confidence: 1
---
# Summary

The user executed a series of commands to audit the Himalaya email client installation. This included listing accounts, checking CLI help documentation, and inspecting the configuration directory and TOML file to understand the current email environment.

## Facts
- Himalaya CLI has two configured accounts: 'default' (imap, smtp) and 'gmail' (imap, smtp).
- 'default' is set as the default account.
- Configuration is stored in ~/.config/himalaya/config.toml.
- Himalaya supports multiple backends including imap, smtp, jmap, gmail, msgraph, maildir, and m2dir.

## Concepts
- CLI configuration
- IMAP/SMTP
- himalaya email client
- TOML configuration

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
