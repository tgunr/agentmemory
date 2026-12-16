---
type: CommandRun
title: Postfix Gmail Relay Configuration Completed
description: Configured pve.local to route mail via Gmail SMTP relay
resource: agentmemory://observation/obs_mxoxo4f5_f23be1983447
tags: ["Postfix relayhost", "SMTP SASL authentication", "Sender canonicalization", "TLS security", "IPv4 preference", "commandrun"]
timestamp: 2026-12-15T16:46:08.225040+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 7
confidence: 1
---
# Summary

Successfully configured Postfix on pve.local to use Gmail as a relay. This involved setting up SASL authentication, TLS encryption, sender canonicalization, and forcing IPv4 to avoid IPv6 connectivity issues. Verified delivery with a test sendmail command.

## Facts
- Host: pve.local (Debian 13 trixie, Proxmox 9.2.24)
- Relayhost configured to [smtp.gmail.com]:587 with SASL and TLS
- Used sender_canonical_maps to rewrite local addresses to davec@carltontc.com
- Added smtp_address_preference = ipv4 to bypass 30s IPv6 connection timeouts
- Master.cf chroot setting changed from y to n to allow access to CA bundle and maps
- Backup of original config stored in /root/postfix-pre-gmail-20261215-103743/

## Concepts
- Postfix relayhost
- SMTP SASL authentication
- Sender canonicalization
- TLS security
- IPv4 preference

## Files
- `/etc/postfix/main.cf`
- `/etc/postfix/master.cf`
- `/var/lib/postfix-gmail/sasl_passwd`
- `/var/lib/postfix-gmail/sender_canonical`
- `pve-gmail-sendmail-relay-report.md`

_Importance: 7 · Confidence: 1_
