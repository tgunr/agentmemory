---
type: CommandRun
title: Verify Postfix Gmail configuration changes
description: Comparison of live Postfix config against backup
resource: agentmemory://observation/obs_mxoxl7zz_3806210294cf
tags: ["Postfix configuration", "SMTP relay", "SASL authentication", "TLS encryption", "sender canonical maps", "commandrun"]
timestamp: 2026-12-15T16:43:52.895935+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 6
confidence: 1
---
# Summary

The command executed a diff between the current Postfix configuration and a backup created before the Gmail integration. It confirms that relay settings, SASL authentication, TLS requirements, and canonical maps have been correctly applied to enable outbound mail via Gmail.

## Facts
- relayhost changed from empty to [smtp.gmail.com]:587
- smtp_sasl_password_maps set to hash:/var/lib/postfix-gmail/sasl_passwd
- smtp_tls_security_level set to encrypt
- sender_canonical_maps set to hash:/var/lib/postfix-gmail/sender_canonical
- master.cf changes applied to smtp and relay services
- Permissions for /var/lib/postfix-gmail/ are 700 root:root
- msmtp is not installed on the system

## Concepts
- Postfix configuration
- SMTP relay
- SASL authentication
- TLS encryption
- sender canonical maps

## Files
- `/etc/postfix/main.cf`
- `/etc/postfix/master.cf`
- `/var/lib/postfix-gmail/sasl_passwd`
- `/var/lib/postfix-gmail/sender_canonical`

_Importance: 6 · Confidence: 1_
