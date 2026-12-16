---
type: decision
title: Gmail SMTP Integration Plan
description: Host-specific configuration strategy for pve.root and mini
resource: agentmemory://observation/obs_mxovxhtn_ff84e37163fe
tags: ["Postfix SASL relayhost", "msmtp configuration", "SMTP STARTTLS", "credential security (0600 permissions)", "decision"]
timestamp: 2026-12-15T15:57:26.267616+00:00
source: agentmemory
session_id: local-1a6470f9520f16e7a71c29dcfff2786eb52469f7179967f499fcb97cfcb6edbe
importance: 7
confidence: 1
---
# Summary

The agent has finalized a plan for Gmail SMTP integration tailored to two different operating systems. It decided to leverage existing Postfix on the Debian host and install msmtp via Homebrew on the macOS host to avoid configuration conflicts.

## Facts
- pve.root (Debian 13/Trixie): Use existing Postfix 3.10.13 with SASL relayhost; do not install msmtp.
- mini (macOS): Use Homebrew msmtp 1.8.34; do not rely on Apple's unconfigured /usr/sbin/sendmail.
- Security: Credentials must be stored in 0600 permission files (/etc/postfix/sasl_passwd on pve.root, ~/.msmtprc on mini).
- Connectivity: smtp.gmail.com ports 587 (STARTTLS) and 465 (fallback) are reachable on both hosts.
- Blocker: Writing to pveroot/AGENTS.md was blocked due to OS version mismatch (Dossier says Debian 12, live is Debian 13/Trixie).

## Concepts
- Postfix SASL relayhost
- msmtp configuration
- SMTP STARTTLS
- credential security (0600 permissions)

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_7634bf1a/gmail-smtp-plan.md`
- `pveroot/AGENTS.md`

_Importance: 7 · Confidence: 1_
