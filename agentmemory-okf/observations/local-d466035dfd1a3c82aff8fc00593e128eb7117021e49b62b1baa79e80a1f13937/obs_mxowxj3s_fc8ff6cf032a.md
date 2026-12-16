---
type: file_write
title: Create remote msmtp setup script
description: Automating Gmail SMTP configuration on remote Mac
resource: agentmemory://observation/obs_mxowxj3s_fc8ff6cf032a
tags: ["msmtp configuration", "SMTP relay", "bash scripting", "shell shim", "security permissions", "file_write"]
timestamp: 2026-12-15T16:25:27.544757+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 5
confidence: 1
---
# Summary

A bash script was created to automate the configuration of msmtp on a remote macOS system. This allows the system to use Gmail as an SMTP relay by creating a ~/.msmtprc config file and a sendmail symlink.

## Facts
- Script reads a 16-character Gmail app password from stdin for security
- Configures ~/.msmtprc with TLS and starttls on port 587
- Creates a sendmail shim at ~/.local/bin/sendmail pointing to /opt/homebrew/bin/msmtp
- Sets strict file permissions (0600) for ~/.msmtprc

## Concepts
- msmtp configuration
- SMTP relay
- bash scripting
- shell shim
- security permissions

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_931bf912/remote_setup_msmtp.sh`

_Importance: 5 · Confidence: 1_
