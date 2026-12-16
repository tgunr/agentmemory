---
type: file_write
title: Create msmtp setup script
description: Automating Gmail SMTP relay configuration via msmtp
resource: agentmemory://observation/obs_mxowvpvj_a0d205fcf7e8
tags: ["msmtp configuration", "SMTP relay", "bash automation", "shell symlinking", "secure credential handling", "file_write"]
timestamp: 2026-12-15T16:24:03.007414+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 5
confidence: 1
---
# Summary

A bash script was created to automate the configuration of msmtp for Gmail relay. It handles sensitive password retrieval from an environment file and sets up the necessary configuration and symlinks for system compatibility.

## Facts
- Script extracts GMAIL_APP_PW from $HOME/.hermes/.env
- Writes ~/.msmtprc with 0600 permissions
- Configures SMTP host smtp.gmail.com on port 587 with TLS
- Creates a symlink from ~/.local/bin/sendmail to /opt/homebrew/bin/msmtp

## Concepts
- msmtp configuration
- SMTP relay
- bash automation
- shell symlinking
- secure credential handling

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_931bf912/setup_msmtp.sh`

_Importance: 5 · Confidence: 1_
