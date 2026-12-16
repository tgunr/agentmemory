---
type: CommandRun
title: Setup msmtp for email relay
description: Executing setup_msmtp.sh to configure SMTP client
resource: agentmemory://observation/obs_mxowvuhz_aac3d57589db
tags: ["msmtp configuration", "SMTP relay", "bash scripting", "symlink", "commandrun"]
timestamp: 2026-12-15T16:24:08.999684+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 5
confidence: 1
---
# Summary

The setup script was executed to configure msmtp for sending emails via Gmail. It successfully generated the configuration file and established a sendmail wrapper in the user's local bin.

## Facts
- Created ~/.msmtprc with mode 600
- Configured Gmail relay for davec@carltontc.com using smtp.gmail.com on port 587
- Created a symlink at ~/.local/bin/sendmail pointing to /opt/homebrew/bin/msmtp
- TLS is enabled with tls_starttls and trust file at /etc/ssl/cert.pem

## Concepts
- msmtp configuration
- SMTP relay
- bash scripting
- symlink

## Files
- `~/.msmtprc`
- `~/.local/bin/sendmail`

_Importance: 5 · Confidence: 1_
