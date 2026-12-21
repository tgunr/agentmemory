---
type: Search
title: Keychain lookup for Gmail IMAP/SMTP credentials returns no results
description: macOS keychain search found no stored password for davec@polymicro.net
resource: agentmemory://observation/obs_mx7h4m85_e688c657dbc8
tags: ["macOS keychain", "security find-internet-password", "Gmail IMAP/SMTP credentials", "mail authentication", "credential lookup", "search"]
timestamp: 2026-12-03T11:30:59.333807+00:00
source: agentmemory
session_id: local-ca0adc6b774734b52aeb6cb72c85ba3fdace5e4f82b98e223025d9bc7a796252
importance: 3
confidence: 1
---
# Summary

The agent attempted to retrieve Gmail IMAP and SMTP credentials from the macOS keychain using the security CLI, querying the imap.gmail.com, smtp.gmail.com, and "Google" service entries for account davec@polymicro.net. All three searches returned "item could not be found," so no credentials are stored under those service/account combinations. Mail access would need alternative credential sources or keychain entries under different service names.

## Facts
- Command: security find-internet-password -s imap.gmail.com -a davec@polymicro.net (exit 0)
- All three lookups failed with "SecKeychainSearchCopyNext: The specified item could not be found in the keychain."
- Services searched: imap.gmail.com, smtp.gmail.com, and "Google", all for account davec@polymicro.net
- Run via terminal tool as part of cron task cron:4146a8cc1cca:b271c1d7e2b54c2a8ab1c8da8b5f9f59
- No credentials were retrieved; output was piped through head -20

## Concepts
- macOS keychain
- security find-internet-password
- Gmail IMAP/SMTP credentials
- mail authentication
- credential lookup

_Importance: 3 · Confidence: 1_
