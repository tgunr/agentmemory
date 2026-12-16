---
type: CommandRun
title: Remote msmtp setup via SSH
description: Executing remote_setup_msmtp.sh on pro.local
resource: agentmemory://observation/obs_mxowxxa0_5b13f325793c
tags: ["msmtp configuration", "SSH remote execution", "Gmail App Password", "bash scripting", "commandrun"]
timestamp: 2026-12-15T16:25:45.912809+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 5
confidence: 1
---
# Summary

An attempt was made to configure msmtp on a remote host (pro.local) using a local Gmail app password. The setup failed because the provided password length (28 chars) did not match the expected 16-character format required by the remote setup script.

## Facts
- Command attempts to read GMAIL_APP_PW from ~/.hermes/.env and pipe it to a remote script via SSH.
- The remote script failed with: "FAIL: expected a 16-char app password on stdin, got 28 chars".
- SSH exit code was 0, but the internal script logic failed due to password length mismatch.

## Concepts
- msmtp configuration
- SSH remote execution
- Gmail App Password
- bash scripting

## Files
- `~/.hermes/.env`
- `remote_setup_msmtp.sh`

_Importance: 5 · Confidence: 1_
