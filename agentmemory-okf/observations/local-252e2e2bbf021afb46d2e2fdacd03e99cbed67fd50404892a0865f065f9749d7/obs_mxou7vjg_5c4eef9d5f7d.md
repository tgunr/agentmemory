---
type: CommandRun
title: Extract password reset token via SSH
description: Remote command execution on 10.1.2.1 to parse email content
resource: agentmemory://observation/obs_mxou7vjg_5c4eef9d5f7d
tags: ["password reset token", "quoted-printable decoding", "SSH remote command execution", "regex extraction", "commandrun"]
timestamp: 2026-12-15T15:09:31.372662+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 6
confidence: 1
---
# Summary

A remote SSH command was executed to parse a specific .eml file on the target server. The operation successfully extracted a password reset token and the associated URL fragment needed for authentication/reset flows.

## Facts
- Target host: 10.1.2.1
- Source file: /tmp/cc-e2e-2948540/mail/msg-1797347341017640187-2948653.eml
- Extracted [REDACTED_SECRET]
- The command used PHP to decode quoted-printable content and regex the reset URL

## Concepts
- password reset token
- quoted-printable decoding
- SSH remote command execution
- regex extraction

## Files
- `/tmp/cc-e2e-2948540/mail/msg-1797347341017640187-2948653.eml`

_Importance: 6 · Confidence: 1_
