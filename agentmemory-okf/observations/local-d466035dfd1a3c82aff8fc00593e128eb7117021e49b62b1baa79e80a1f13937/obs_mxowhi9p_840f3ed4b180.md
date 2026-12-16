---
type: CommandRun
title: Search email adapter implementation and env vars
description: Investigating SMTP/IMAP configuration and implementation details
resource: agentmemory://observation/obs_mxowhi9p_840f3ed4b180
tags: ["SMTP/IMAP gateway", "environment variable configuration", "email authentication", "starttls/tls", "commandrun"]
timestamp: 2026-12-15T16:12:59.965821+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 5
confidence: 1
---
# Summary

The user ran a grep command to inspect the email platform adapter and its environment variable mapping. This revealed the internal structure of the SMTP/IMAP gateway, specifically how it handles credentials and security settings.

## Facts
- Email adapter uses `smtplib` for sending and IMAP for receiving.
- Configuration is driven by `EMAIL_*` environment variables or `platforms.email` in `config.yaml`.
- Required environment variables include: `EMAIL_ADDRESS`, `EMAIL_PASSWORD`, `EMAIL_IMAP_HOST`, and `EMAIL_SMTP_HOST`.
- SMTP security defaults to `starttls` for port 587 and `tls` for port 465.
- The adapter includes logic for SPF verification and sender authentication via `authserv_id`.

## Concepts
- SMTP/IMAP gateway
- environment variable configuration
- email authentication
- starttls/tls

## Files
- `plugins/platforms/email/adapter.py`
- `plugins/platforms/email/gateway_env.py`

_Importance: 5 · Confidence: 1_
