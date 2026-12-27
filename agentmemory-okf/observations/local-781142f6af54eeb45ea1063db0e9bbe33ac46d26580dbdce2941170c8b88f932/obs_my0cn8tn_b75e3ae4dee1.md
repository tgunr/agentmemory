---
type: CommandRun
title: Read Smithery security notice email (message 370013)
description: Smithery disclosed Dec 16 unauthorized database access potentially exposing account details and API keys
resource: agentmemory://observation/obs_my0cn8tn_b75e3ae4dee1
tags: ["Smithery", "security incident", "data breach", "API key exposure", "unauthorized access", "commandrun"]
timestamp: 2026-12-23T16:30:49.451657+00:00
source: agentmemory
session_id: local-781142f6af54eeb45ea1063db0e9bbe33ac46d26580dbdce2941170c8b88f932
importance: 6
confidence: 1
---
# Summary

The command read a Smithery security notice email. It reports a December 16 unauthorized database access incident that may have exposed account details and Smithery API keys, though no evidence of data exfiltration was found. Access was blocked and the investigation remains ongoing.

## Facts
- Terminal command read Himalaya message 370013 from account default.
- Email dated Wed, 23 Dec 2026 01:48 UTC from Smithery Security Team to davec@mac.com.
- Subject: "Security notice: your Smithery account details".
- Unauthorized access occurred approximately Dec 16, 12:30 am to 12:30 pm Pacific.
- An unauthorized party obtained login to the database holding Smithery account details.
- Potentially exposed data includes email address, account name, Smithery API keys, and names of connected services.
- Smithery found no evidence that a copy of the information was taken but cannot rule it out.
- All discovered unauthorized access was blocked as of Dec 16, 8:15 pm Pacific.
- Investigation is ongoing; questions should go to security@smithery.ai.

## Concepts
- Smithery
- security incident
- data breach
- API key exposure
- unauthorized access

_Importance: 6 · Confidence: 1_
