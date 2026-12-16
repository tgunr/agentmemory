---
type: Error
title: Terminal command blocked by security policy
description: Attempted Postfix configuration via sudo and tee failed
resource: agentmemory://observation/obs_mxowmw7i_c065831fbf35
tags: ["Postfix configuration", "SMTP relay", "Security policy enforcement", "sudo tee restriction", "SASL authentication", "error"]
timestamp: 2026-12-15T16:17:11.310577+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 6
confidence: 1
---
# Summary

The agent attempted to configure Postfix for Gmail SMTP relay by creating backup files and writing to /etc/postfix/sasl_passwd and /etc/postfix/generic. The operation was blocked by the security engine because it used 'tee' to modify system files during an unapproved single-query execution.

## Facts
- Command attempted to overwrite system files using 'sudo -n tee'
- Security policy blocked the command because it was executed in single-query mode without user approval
- The target configuration involved setting up Gmail SMTP relay via Postfix
- Error message suggests setting 'approvals.single_query_mode: approve' in config.yaml to bypass, or finding an alternative

## Concepts
- Postfix configuration
- SMTP relay
- Security policy enforcement
- sudo tee restriction
- SASL authentication

## Files
- `/etc/postfix/main.cf`
- `/etc/postfix/generic`
- `/etc/postfix/sasl_passwd`

_Importance: 6 · Confidence: 1_
