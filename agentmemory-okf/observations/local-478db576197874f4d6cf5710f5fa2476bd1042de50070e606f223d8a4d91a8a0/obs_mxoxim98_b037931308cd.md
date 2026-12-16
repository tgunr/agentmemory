---
type: CommandRun
title: Configure Postfix for Gmail Relay
description: Setting up sender canonical maps and SMTP relay via SSH
resource: agentmemory://observation/obs_mxoxim98_b037931308cd
tags: ["Postfix configuration", "SMTP relay", "Gmail SMTP", "sender canonicalization", "SASL authentication", "commandrun"]
timestamp: 2026-12-15T16:41:51.404659+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 7
confidence: 1
---
# Summary

The user configured Postfix on the remote host 'pve' to relay emails through Gmail. This included setting up sender canonicalization to ensure all local mail is sent from a valid Gmail address and configuring necessary SASL/TLS settings for secure SMTP relay.

## Facts
- Created /var/lib/postfix-gmail/sender_canonical with mappings for root, @pve.polymicro.net, and @localhost to davec@carltontc.com
- Configured relayhost to [smtp.gmail.com]:587
- Enabled SASL authentication and TLS encryption
- Set smtp_sasl_password_maps to hash:/var/lib/postfix-gmail/sasl_passwd
- Applied sender_canonical_maps = hash:/var/lib/postfix-gmail/sender_canonical

## Concepts
- Postfix configuration
- SMTP relay
- Gmail SMTP
- sender canonicalization
- SASL authentication

## Files
- `/var/lib/postfix-gmail/sender_canonical`
- `/var/lib/postfix-gmail/sasl_passwd`

_Importance: 7 · Confidence: 1_
