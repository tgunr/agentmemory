---
type: CommandRun
title: Run himalaya account check
description: Debugging IMAP/SMTP connections for Gmail
resource: agentmemory://observation/obs_mx7fwo83_cf0b858ca110
tags: ["IMAP", "SMTP", "TLS 1.3", "STARTTLS", "rustls", "himalaya", "commandrun"]
timestamp: 2026-12-03T10:56:49.059138+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 3
confidence: 1
---
# Summary

The user ran a debug check on the 'default' himalaya account to verify connectivity. The logs show successful TLS handshakes and protocol negotiations for both IMAP and SMTP via Gmail servers.

## Facts
- Command executed: himalaya -a default --log-level debug account check
- Successful connection to imap.gmail.com:993 via TLS 1.3
- Successful connection to smtp.gmail.com:587 via STARTTLS upgrade to TLS 1.3
- Ciphersuite used: TLS13_AES_256_GCM_SHA384

## Concepts
- IMAP
- SMTP
- TLS 1.3
- STARTTLS
- rustls
- himalaya

_Importance: 3 · Confidence: 1_
