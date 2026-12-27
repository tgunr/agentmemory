---
type: CommandRun
title: Read Smithery security breach notice email
description: Cron task used Himalaya to read mailbox message 370013 and returned the security notice.
resource: agentmemory://observation/obs_my09fua7_862c99937dff
tags: ["security breach notification", "API key exposure", "Himalaya email CLI", "cron task", "commandrun"]
timestamp: 2026-12-23T15:01:05.167170+00:00
source: agentmemory
session_id: local-a8f89beb762fc93265eed5359e49c8836c77f8f0f7cf23ef61b26a28a212f077
importance: 4
confidence: 1
---
# Summary

The agent read a cron-triggered email about a Smithery security incident. The notice warns that account details and possibly API keys may have been exposed and advises identity-protection steps.

## Facts
- Command read message 370013 for account default with /opt/homebrew/bin/himalaya message read and limited output to the first 40 lines; exit code was 0 after 1290 ms.
- Email is dated Wed, 23 Dec 2026 01:48:00 +0000, from updates@security.smithery.ai to davec@mac.com, with subject Security notice: your Smithery account details.
- Smithery reported unauthorized access to its systems from approximately 12:30 am to 12:30 pm Pacific on December 16, obtaining the login to the database holding account details.
- Potential exposed data includes email address, account name, Smithery API keys, and names of connected services; Smithery found no evidence of a copy being taken but cannot rule it out.
- Smithery blocked discovered unauthorized access as of December 16, 8:15pm Pacific, is still investigating, and directs questions to security@smithery.ai; the message also points to an FTC guide on credit freezes and fraud alerts.
- The message contains a text/plain part of 1.10 KiB and a text/html part of 5.05 KiB.

## Concepts
- security breach notification
- API key exposure
- Himalaya email CLI
- cron task

_Importance: 4 · Confidence: 1_
