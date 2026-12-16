---
type: Error
title: Command execution blocked by security policy
description: Terminal command failed due to dangerous file operation restriction
resource: agentmemory://observation/obs_mxowr2ak_5c088a36b24b
tags: ["security policy enforcement", "msmtp configuration", "single-query mode restrictions", "SMTP relay", "error"]
timestamp: 2026-12-15T16:20:25.820514+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 6
confidence: 1
---
# Summary

The agent attempted to configure msmtp for Gmail relaying by writing to the user's home directory config file. The execution was intercepted and blocked by the security layer because it performs a potentially destructive file operation in a single-query mode without a human-in-the-loop approval.

## Facts
- The command attempted to overwrite <~/.msmtprc> with new Gmail SMTP configurations.
- The operation was blocked because it involves a sensitive system configuration path.
- Security policy prevents dangerous commands in single-query mode (-q) without explicit user approval.
- The command attempted to extract a password from <~/.hermes/.env> via grep.

## Concepts
- security policy enforcement
- msmtp configuration
- single-query mode restrictions
- SMTP relay

## Files
- `~/.msmtprc`
- `~/.hermes/.env`

_Importance: 6 · Confidence: 1_
