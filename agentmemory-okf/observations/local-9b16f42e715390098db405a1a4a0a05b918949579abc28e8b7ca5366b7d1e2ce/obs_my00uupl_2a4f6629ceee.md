---
type: CommandRun
title: Read Smithery security breach email via himalaya CLI
description: himalaya message read 370013 revealed unauthorized access to account database
resource: agentmemory://observation/obs_my00uupl_2a4f6629ceee
tags: ["email security breach", "himalaya email client", "API key exposure", "unauthorized access incident", "commandrun"]
timestamp: 2026-12-23T11:00:49.017124+00:00
source: agentmemory
session_id: local-9b16f42e715390098db405a1a4a0a05b918949579abc28e8b7ca5366b7d1e2ce
importance: 6
confidence: 1
---
# Summary

Read email message 370013 via the himalaya CLI, revealing a Smithery security notice about unauthorized access to the account details database on December 16, 2026. The breach may have exposed email addresses, account names, API keys, and connected service names, with no confirmed data exfiltration but access since blocked.

## Facts
- Executed: /opt/homebrew/bin/himalaya --account default message read 370013 2&>1 | head -50
- Email from Smithery Security Team <updates@security.smithery.ai>, subject: Security notice: your Smithery account details
- Unauthorized access discovered December 16, 2026, approximately 12:30 am to 12:30 pm Pacific
- Potentially exposed data includes email address, account name, Smithery API keys, and names of connected services
- No evidence data was copied, but cannot be ruled out; access blocked December 16, 8:15pm Pacific
- Incident contact: security@smithery.ai; command exited with code 0, no error

## Concepts
- email security breach
- himalaya email client
- API key exposure
- unauthorized access incident

_Importance: 6 · Confidence: 1_
