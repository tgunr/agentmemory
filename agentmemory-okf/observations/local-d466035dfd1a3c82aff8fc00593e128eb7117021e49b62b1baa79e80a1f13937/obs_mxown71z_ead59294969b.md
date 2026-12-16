---
type: Error
title: Command blocked by security policy
description: Attempted Postfix configuration via terminal
resource: agentmemory://observation/obs_mxown71z_ead59294969b
tags: ["Postfix configuration", "SMTP relay", "SASL authentication", "security policy enforcement", "error"]
timestamp: 2026-12-15T16:17:25.367075+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 7
confidence: 1
---
# Summary

An attempt to configure Postfix for Gmail SMTP relay was blocked by the security engine. The system prevents single-query automated runs from performing sensitive file operations in system configuration paths like /etc/postfix/ without explicit user approval.

## Facts
- The command attempted to move files into /etc/postfix/ using sudo and install.
- The operation was blocked because it was a single-query run (-q) without user presence to approve dangerous system config changes.
- The blocked script intended to configure Gmail SMTP relay, SASL authentication, and generic address mapping for Postfix.

## Concepts
- Postfix configuration
- SMTP relay
- SASL authentication
- security policy enforcement

## Files
- `/etc/postfix/main.cf`
- `/etc/postfix/sasl_passwd`
- `/etc/postfix/generic`

_Importance: 7 · Confidence: 1_
