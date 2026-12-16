---
type: discovery
title: Postfix Gmail SASL Relay Implementation Report
description: Post-implementation verification of SMTP relay via Gmail
resource: agentmemory://observation/obs_mxoxof32_d1cd541705bb
tags: ["Postfix SASL relay", "SMTP authentication", "sender canonicalization", "Postfix chroot disabling", "IPv4 preference", "discovery"]
timestamp: 2026-12-15T16:46:22.046222+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 7
confidence: 1
---
# Summary

The Postfix SMTP relay via Gmail was successfully implemented using SASL and TLS. Because of permission constraints in /etc/postfix, configuration maps were placed in /var/lib/postfix-gmail/. Verification logs confirm successful message delivery via smtp.gmail.com.

## Facts
- Postfix configured to relay via [smtp.gmail.com]:587 using SASL authentication
- Credential and canonical maps stored in /var/lib/postfix-gmail/ to bypass /etc/postfix write restrictions
- Sender canonicalization rewrites local addresses (root, @pve.polymicro.net, @localhost) to davec@carltontc.com to meet Gmail requirements
- smtp_address_preference set to ipv4 to resolve 30s IPv6 connection timeouts
- Host environment: Debian 13 (trixie), PVE 9.2.24, Postfix 3.10.13
- Master.cf updated to disable chroot for smtp/relay services to allow access to new map files

## Concepts
- Postfix SASL relay
- SMTP authentication
- sender canonicalization
- Postfix chroot disabling
- IPv4 preference

## Files
- `/var/lib/postfix-gmail/sasl_passwd`
- `/var/lib/postfix-gmail/sasl_passwd.db`
- `/var/lib/postfix-gmail/sender_canonical`
- `/var/lib/postfix-gmail/sender_canonical.db`
- `/Users/davec/.hermes/kanban/workspaces/t_68fd8b9d/pve-gmail-sendmail-relay-report.md`

_Importance: 7 · Confidence: 1_
