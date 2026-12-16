---
type: task
title: Configure Gmail SMTP relay via msmtp on macOS hosts
description: Setup and verification of sendmail replacement on Mini.local and pro.local
resource: agentmemory://observation/obs_mxox7q09_c3b24cf8406a
tags: ["msmtp", "SMTP relay", "sendmail shim", "macOS Postfix", "Homebrew", "PATH precedence", "task"]
timestamp: 2026-12-15T16:33:23.049777+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 7
confidence: 1
---
# Summary

The agent successfully configured a Gmail SMTP relay using msmtp on two macOS machines. It implemented a shim in ~/.local/bin to ensure local 'sendmail' commands use the new relay without modifying system-wide Postfix configurations.

## Facts
- Installed msmtp 1.8.34 via Homebrew on Mini.local and pro.local
- Created ~/.msmtprc with Gmail SMTP settings (host: smtp.gmail.com:587) and 0600 permissions
- Created shim at ~/.local/bin/sendmail pointing to /opt/homebrew/bin/msmtp
- Verified ~/.local/bin precedes /usr/sbin in PATH to intercept sendmail calls
- Confirmed existing Apple Postfix (/etc/postfix/main.cf) remains untouched and non-functional for relay
- Validated successful delivery via Gmail for both hosts with verified Message-IDs

## Concepts
- msmtp
- SMTP relay
- sendmail shim
- macOS Postfix
- Homebrew
- PATH precedence

## Files
- `~/.msmtprc`
- `~/.local/bin/sendmail`
- `/etc/postfix/main.cf`
- `~/.msmtp.log`

_Importance: 7 · Confidence: 1_
