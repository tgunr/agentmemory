---
type: discovery
title: Kanban Task Details: Gmail SMTP & Sendmail Planning
description: Retrieved task t_7634bf1a from kanban system
resource: agentmemory://observation/obs_mxovccps_192b62594769
tags: ["SMTP configuration", "msmtp", "Postfix relayhost", "sendmail shim", "SASL auth", "kanban task management", "discovery"]
timestamp: 2026-12-15T15:40:59.872639+00:00
source: agentmemory
session_id: local-1a6470f9520f16e7a71c29dcfff2786eb52469f7179967f499fcb97cfcb6edbe
importance: 5
confidence: 1
---
# Summary

The user retrieved the details for an active kanban task focused on designing a mail relay strategy. The task outlines specific technical requirements for SMTP settings, package selection (msmtp vs Postfix), and security protocols for handling credentials.

## Facts
- Goal: Plan Gmail SMTP configuration and sendmail tooling for macOS and Debian/Proxmox.
- SMTP settings: smtp.gmail.com, port 587 (STARTTLS) or 465 (implicit TLS).
- Preferred tool: msmtp (providing /usr/sbin/sendmail).
- Constraint: Gmail app passwords must be stored in 0600 permission files only.
- Potential conflict: Proxmox uses Postfix for local notifications; must decide between msmtp or Postfix relayhost.

## Concepts
- SMTP configuration
- msmtp
- Postfix relayhost
- sendmail shim
- SASL auth
- kanban task management

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_7634bf1a`

_Importance: 5 · Confidence: 1_
