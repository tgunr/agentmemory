---
type: file_write
title: DNS resolver check script created
description: Diagnostic script for hermes.polymicro.net written to /tmp/resolver-check.sh
resource: agentmemory://observation/obs_muf8hadh_b4d31eb15864
tags: ["DNS troubleshooting", "dig", "scutil", "curl --resolve", "file_write"]
timestamp: 2026-09-24T07:51:56.223901+00:00
source: agentmemory
session_id: 20260924_022823_c4c4f5
importance: 3
confidence: 1
---
# Summary

A diagnostic bash script was written to /tmp/resolver-check.sh to investigate DNS resolution of hermes.polymicro.net. It compares the macOS system resolver (scutil --dns), Cloudflare's 1.1.1.1, the authoritative Cloudflare nameserver nelly.ns.cloudflare.com, the LAN resolver, and an HTTPS request pinned to the home IP 98.96.55.218 using curl --resolve. This helps determine whether resolution failures are local resolver issues or authoritative/routing issues.

## Facts
- Wrote 583-byte bash script to /tmp/resolver-check.sh (resolved to /private/tmp/resolver-check.sh on macOS)
- Script tests DNS for hermes.polymicro.net via scutil, dig @1.1.1.1, dig @nelly.ns.cloudflare.com, LAN resolver, and curl --resolve pinned to 98.96.55.218
- Verification passed; no linter available for .sh files (lint skipped)

## Concepts
- DNS troubleshooting
- dig
- scutil
- curl --resolve

## Files
- `/tmp/resolver-check.sh`

_Importance: 3 · Confidence: 1_
