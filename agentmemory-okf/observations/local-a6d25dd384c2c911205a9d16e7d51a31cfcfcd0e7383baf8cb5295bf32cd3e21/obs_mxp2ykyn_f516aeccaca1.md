---
type: CommandRun
title: DNS security record audit
description: Checking MTA-STS, TLS-RPT, CAA, and DKIM records for carltoncrafted.com
resource: agentmemory://observation/obs_mxp2ykyn_f516aeccaca1
tags: ["DNS security records", "MTA-STS", "TLS-RPT", "CAA", "DKIM", "commandrun"]
timestamp: 2026-12-15T19:14:14.303866+00:00
source: agentmemory
session_id: local-a6d25dd384c2c911205a9d16e7d51a31cfcfcd0e7383baf8cb5295bf32cd3e21
importance: 4
confidence: 1
---
# Summary

The agent executed a shell command to audit domain security DNS records. The scan revealed that MTA-STS, TLS-RPT, CAA, and various DKIM selectors are currently not configured for carltoncrafted.com.

## Facts
- MTA-STS and TLS-RPT records for _mta-sts.carltoncrafted.com and _smtp._tls.carltoncrafted.com are missing or empty.
- CAA records for carltoncrafted.com are missing or empty.
- Broad sweep for DKIM records across common providers (default, mail, resend, sendgrid, etc.) returned no results.

## Concepts
- DNS security records
- MTA-STS
- TLS-RPT
- CAA
- DKIM

_Importance: 4 · Confidence: 1_
