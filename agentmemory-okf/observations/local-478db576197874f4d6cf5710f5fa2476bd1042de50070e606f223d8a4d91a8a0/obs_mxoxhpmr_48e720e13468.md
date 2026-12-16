---
type: CommandRun
title: Configure Postfix Gmail SASL Authentication
description: Setting up credentials for smtp.gmail.com on pve.root
resource: agentmemory://observation/obs_mxoxhpmr_48e720e13468
tags: ["Postfix SASL authentication", "SMTP relay", "postmap", "Linux file permissions", "commandrun"]
timestamp: 2026-12-15T16:41:09.123998+00:00
source: agentmemory
session_id: local-478db576197874f4d6cf5710f5fa2476bd1042de50070e606f223d8a4d91a8a0
importance: 6
confidence: 1
---
# Summary

The command configures Postfix to use Gmail's SMTP server for authenticated relaying. It creates a secure directory, writes the SASL password file, generates the database via postmap, and verifies strict permission settings.

## Facts
- Created directory /var/lib/postfix-gmail with 0700 permissions
- Created /var/lib/postfix-gmail/sasl_passwd with [smtp.gmail.com]:587 and user davec@carltontc.com
- Ran postmap to generate /var/lib/postfix-gmail/sasl_passwd.db
- Set file permissions to 0600 for the password and database files
- Verified file metadata and content via stat and postmap -s

## Concepts
- Postfix SASL authentication
- SMTP relay
- postmap
- Linux file permissions

## Files
- `/var/lib/postfix-gmail/sasl_passwd`
- `/var/lib/postfix-gmail/sasl_passwd.db`

_Importance: 6 · Confidence: 1_
