---
type: CommandRun
title: Generated and inspected Apple Music developer JWT token
description: Ran in /Users/davec/apple-music-add-all; token saved to dev-token.txt
resource: agentmemory://observation/obs_mtr2zxz7_da6cc6e5c188
tags: ["JWT", "Apple Music API", "ES256", "developer token", "commandrun"]
timestamp: 2026-09-07T10:12:00.822389+00:00
source: agentmemory
session_id: 20260907_044454_454df7
importance: 5
confidence: 1
---
# Summary

A short-lived Apple Music developer JWT was created and decoded to verify its header and payload structure. The token uses ES256 signing with team issuer BG856GB4D8 and key ID F3XZ4UXFSS, and was persisted to dev-token.txt for subsequent API use.

## Facts
- Generated a 30-day Apple Music API JWT using node make-token.js 30
- Token written to dev-token.txt and base64url-decoded for inspection
- JWT header: alg ES256, kid F3XZ4UXFSS
- JWT payload: iss BG856GB4D8, iat 1788775920, exp 1791367920
- Token length: 206 characters; command exited with code 0

## Concepts
- JWT
- Apple Music API
- ES256
- developer token

## Files
- `/Users/davec/apple-music-add-all/dev-token.txt`
- `/Users/davec/apple-music-add-all/make-token.js`

_Importance: 5 · Confidence: 1_
