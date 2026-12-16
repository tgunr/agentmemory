---
type: CommandRun
title: Execute e2e test and validate token state
description: SSH command to run e2e.sh and compare auth/tokens.json before and after
resource: agentmemory://observation/obs_mxoruig4_b4ed349c0f59
tags: ["e2e testing", "auth token lifecycle", "token rotation", "SSH automation", "commandrun"]
timestamp: 2026-12-15T14:03:08.644567+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

The user executed an end-to-end test script and used an inline Python script to diff the auth token state. This confirms that new tokens are being correctly generated and marked as used in the tokens.json registry.

## Facts
- Command ran via SSH on 10.1.2.1 in /tmp/cc-reset-test
- A new token 'fbfbdca8' was generated during the e2e test
- The new token record in tokens.json shows 'used': True for admin@carltontc.com
- Total token records count after execution is 22

## Concepts
- e2e testing
- auth token lifecycle
- token rotation
- SSH automation

## Files
- `/tmp/cc-reset-test/auth/tokens.json`

_Importance: 5 · Confidence: 1_
