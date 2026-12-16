---
type: CommandRun
title: Inspect SecurityAgent and securityd logs
description: Analyzing system security logs for recent activity
resource: agentmemory://observation/obs_mxos43mc_0420a62a999a
tags: ["macOS system logs", "code signing verification", "securityd", "SecTrustCopyAppleTrustAnchors", "error -67050", "commandrun"]
timestamp: 2026-12-15T14:10:35.988537+00:00
source: agentmemory
session_id: local-bf8e0f948c58ea7efb555fbfea9ac8eb0fdd2aa5c000a3205dbb89cb87d55591
importance: 5
confidence: 1
---
# Summary

The user executed a command to retrieve the last 8 minutes of logs for SecurityAgent and securityd. The logs reveal code signature verification failures where non-Apple-signed clients are being rejected by the security daemon.

## Facts
- Multiple 'code requirement check failed (-67050)' errors observed in securityd
- The errors indicate the client is not Apple-signed
- securityd is performing KCdb decoding and SecTrustCopyAppleTrustAnchors operations
- SystemKey is being read from /var/db/SystemKey

## Concepts
- macOS system logs
- code signing verification
- securityd
- SecTrustCopyAppleTrustAnchors
- error -67050

## Files
- `/var/db/SystemKey`

_Importance: 5 · Confidence: 1_
