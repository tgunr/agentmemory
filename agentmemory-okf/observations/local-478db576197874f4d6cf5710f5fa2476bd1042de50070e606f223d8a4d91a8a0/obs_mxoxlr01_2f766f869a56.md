---
type: task
title: Configure Gmail SMTP relay for Postfix on pve.local
description: Completed configuration of Postfix to relay mail through Gmail via SASL
resource: agentmemory://observation/obs_mxoxlr01_2f766f869a56
tags: ["Postfix SASL relay", "SMTP relayhost", "sender canonicalization", "Postfix chroot disabling", "Gmail SMTP configuration", "task"]
timestamp: 2026-12-15T16:44:17.521809+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 7
confidence: 1
---
# Summary

The user successfully configured the existing Postfix installation on the Proxmox host to relay emails through Gmail using an app password. This involved setting up SASL authentication, sender canonicalization, and disabling chroot to ensure proper access to security files and maps. Testing confirmed successful mail delivery for both root and unprivileged users.

## Facts
- Host pve.local (10.1.2.1) identified as Debian 13 (trixie) running Postfix 3.10.13.
- Configured Postfix to use [smtp.gmail.com]:587 as relayhost.
- Implemented SASL authentication using /var/lib/postfix-gmail/sasl_passwd.
- Implemented sender_canonical_maps to rewrite local addresses to davec@carltontc.com to satisfy Gmail requirements.
- Disabled chroot for cleanup, smtp, and relay daemons in master.cf to allow access to map files and CA certificates.
- Forced smtp_address_preference = ipv4 to bypass IPv6 connection timeouts.
- Created backups of original configs in /root/postfix-pre-gmail-20261215-103743/.

## Concepts
- Postfix SASL relay
- SMTP relayhost
- sender canonicalization
- Postfix chroot disabling
- Gmail SMTP configuration

## Files
- `/etc/postfix/main.cf`
- `/etc/postfix/master.cf`
- `/etc/aliases`
- `/var/lib/postfix-gmail/sasl_passwd`
- `/var/lib/postfix-gmail/sender_canonical`

_Importance: 7 · Confidence: 1_
