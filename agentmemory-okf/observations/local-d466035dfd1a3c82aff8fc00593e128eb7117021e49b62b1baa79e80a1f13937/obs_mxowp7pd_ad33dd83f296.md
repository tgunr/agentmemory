---
type: CommandRun
title: Install msmtp via Homebrew
description: Installing mail transfer agent and verifying installation
resource: agentmemory://observation/obs_mxowp7pd_ad33dd83f296
tags: ["msmtp", "Homebrew", "SMTP", "GnuTLS", "commandrun"]
timestamp: 2026-12-15T16:18:59.521770+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 4
confidence: 1
---
# Summary

The user installed msmtp using brew to provide SMTP capabilities. Verification confirmed the binary is present and functional, although the sendmail symlink is missing.

## Facts
- msmtp version 1.8.34 installed successfully via Homebrew
- Binary located at /opt/homebrew/bin/msmtp
- TLS/SSL library used is GnuTLS
- /opt/homebrew/bin/sendmail does not exist
- Platform is aarch64-apple-darwin

## Concepts
- msmtp
- Homebrew
- SMTP
- GnuTLS

## Files
- `/opt/homebrew/bin/msmtp`

_Importance: 4 · Confidence: 1_
