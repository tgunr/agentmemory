---
type: CommandRun
title: SSH command to audit e2e script for secret exposure
description: Analyzing e2e.sh via remote terminal on 10.1.2.1
resource: agentmemory://observation/obs_mxorvv4u_684bf2be182a
tags: ["shell script auditing", "secret exposure", "curl data-urlencode", "CSRF protection", "commandrun"]
timestamp: 2026-12-15T14:04:11.742729+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 6
confidence: 1
---
# Summary

The user executed a remote command to audit an end-to-end test script. The audit revealed that lines 82 and 90 of the script contain curl requests that appear to be encoding sensitive data via --data-urlencode.

## Facts
- Moved /tmp/tokens-archive.json to auth/tokens.json on remote host
- Copied e2e.sh to e2e-dbg7.sh for inspection
- Python script identified lines 82 and 90 containing curl commands with sensitive data-urlencode parameters
- The targeted lines use curl with cookies ($J) and CSRF tokens ($T2)

## Concepts
- shell script auditing
- secret exposure
- curl data-urlencode
- CSRF protection

## Files
- `/tmp/cc-reset-test/e2e.sh`
- `/tmp/cc-reset-test/e2e-dbg7.sh`
- `/tmp/tokens-archive.json`

_Importance: 6 · Confidence: 1_
