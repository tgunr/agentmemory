---
type: CommandRun
title: Install msmtp via Homebrew on remote host
description: Executing remote SSH command to install mail transfer agent
resource: agentmemory://observation/obs_mxowxpw7_10f79d2bd0c9
tags: ["msmtp", "Homebrew", "SSH remote execution", "SMTP client", "commandrun"]
timestamp: 2026-12-15T16:25:36.343474+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 4
confidence: 1
---
# Summary

The agent used SSH to run a brew install command on the remote host pro.local. The installation of msmtp succeeded, confirming the binary is available for use.

## Facts
- Command executed via SSH on pro.local
- Package msmtp version 1.8.34 was successfully installed
- Dependencies installed: p11-kit (0.26.6), gnutls (3.8.14)
- Platform: aarch64-apple-darwin27.0.0
- Installation path: /opt/homebrew/Cellar/msmtp/1.8.34

## Concepts
- msmtp
- Homebrew
- SSH remote execution
- SMTP client

_Importance: 4 · Confidence: 1_
