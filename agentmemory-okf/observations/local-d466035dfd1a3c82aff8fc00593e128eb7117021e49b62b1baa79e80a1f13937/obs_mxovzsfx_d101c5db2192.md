---
type: CommandRun
title: Investigate Postfix SASL and msmtp availability
description: Checking system mail configuration and libraries
resource: agentmemory://observation/obs_mxovzsfx_d101c5db2192
tags: ["Postfix SASL", "msmtp", "SMTP authentication", "Cyrus SASL", "Dovecot", "commandrun"]
timestamp: 2026-12-15T15:59:13.341920+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 4
confidence: 1
---
# Summary

The agent ran a diagnostic command to check the system's mail capabilities. It verified Postfix SASL support, inspected available SASL shared libraries, and checked the installation status of the msmtp formula.

## Facts
- Postfix SASL support includes cyrus and dovecot
- SASL libraries are present in /usr/lib/sasl2, including libplain.2.so, login.so, and libntlm.so
- msmtp (stable 1.8.34) is available via Homebrew but is currently NOT installed
- ZSH login shell PATH includes /opt/homebrew/bin and /usr/local/bin

## Concepts
- Postfix SASL
- msmtp
- SMTP authentication
- Cyrus SASL
- Dovecot

## Files
- `/usr/lib/sasl2`

_Importance: 4 · Confidence: 1_
