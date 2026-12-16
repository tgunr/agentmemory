---
type: Error
title: Command blocked by safety policy
description: Terminal command execution failed due to security restrictions
resource: agentmemory://observation/obs_mxoxao9i_85d0574be2a7
tags: ["security policy enforcement", "Postfix configuration", "systemd state", "command sandboxing", "error"]
timestamp: 2026-12-15T16:35:40.758657+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 6
confidence: 1
---
# Summary

An attempt to run a complex remote SSH command to inspect system state and backup Postfix configurations was intercepted by the security layer. The safety policy prevents file operations in system paths during automated single-query turns without explicit user approval.

## Facts
- The command attempted to copy Postfix configuration files (/etc/postfix/main.cf and master.cf) to backup locations.
- The operation was blocked because it involved modifying/copying files into system configuration paths during a single-query run.
- The error explicitly suggests finding an alternative approach or changing the 'approvals.single_query_mode' setting in config.yaml.

## Concepts
- security policy enforcement
- Postfix configuration
- systemd state
- command sandboxing

## Files
- `/etc/postfix/main.cf`
- `/etc/postfix/master.cf`

_Importance: 6 · Confidence: 1_
