---
type: CommandRun
title: Inspect Postfix configuration and systemd units
description: Remote inspection of Postfix installation on pve.root
resource: agentmemory://observation/obs_mxoxc946_9af218d70a21
tags: ["Postfix configuration", "systemd service unit", "SASL authentication", "multi-instance Postfix", "chroot jail", "commandrun"]
timestamp: 2026-12-15T16:36:54.438277+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 5
confidence: 1
---
# Summary

The agent executed a remote SSH command to audit the Postfix installation. This included listing configuration files, inspecting systemd service definitions for both default and multi-instance modes, and checking SASL module availability to troubleshoot mail delivery or authentication.

## Facts
- Postfix configuration files are located in /etc/postfix/
- main.cf and master.cf exist alongside .proto versions
- Postfix uses systemd services: postfix.service (main instance) and postfix@.service (multi-instance)
- The main instance uses MAIL_CONFIG=/etc/postfix
- SASL modules directory identified as /usr/lib/x86_64-linux-gnu/sasl2/

## Concepts
- Postfix configuration
- systemd service unit
- SASL authentication
- multi-instance Postfix
- chroot jail

## Files
- `/etc/postfix/main.cf`
- `/etc/postfix/master.cf`

_Importance: 5 · Confidence: 1_
