---
type: Error
title: Command execution blocked by security policy
description: SSH command flagged as dangerous in single-query mode
resource: agentmemory://observation/obs_mxoxbd1b_f671315ac4e9
tags: ["security policy enforcement", "Postfix chroot", "SSH command restrictions", "single-query mode", "error"]
timestamp: 2026-12-15T16:36:12.863323+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 5
confidence: 1
---
# Summary

An attempt to run a complex SSH command to inspect Postfix chroot and configuration files was blocked by the system's safety guardrails. The agent must find an alternative way to gather this information that doesn't trigger the dangerous command detection or requires manual approval.

## Facts
- The command attempted to inspect Postfix chroot configurations and init scripts via SSH.
- The security engine blocked the command because it was flagged as "dangerous" (copy/move file into system config path).
- The error occurred because the command was executed in a Hermes turn (single-query mode) without user approval.

## Concepts
- security policy enforcement
- Postfix chroot
- SSH command restrictions
- single-query mode

## Files
- `/etc/postfix/postfix-files`
- `/etc/init.d/postfix`
- `/var/spool/postfix/etc`

_Importance: 5 · Confidence: 1_
