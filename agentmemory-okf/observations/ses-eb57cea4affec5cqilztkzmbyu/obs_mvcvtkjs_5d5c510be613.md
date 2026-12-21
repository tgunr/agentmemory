---
type: CommandRun
title: Query Apple App Store Connect users via JWT-authenticated API
description: Python script executed through bash to list App Store Connect users
resource: agentmemory://observation/obs_mvcvtkjs_5d5c510be613
tags: ["Apple App Store Connect API", "JWT authentication", "ES256 signing", "Bearer token", "REST API user listing", "commandrun"]
timestamp: 2026-10-17T21:01:44.390Z
source: agentmemory
session_id: ses_eb57cea4affec5cqILztKZmbYu
importance: 5
confidence: 1
---
# Summary

The agent executed a Python script to authenticate against Apple's App Store Connect API using an ES256 JWT signed with a local private key, then fetched and displayed details for up to 20 users including their roles and app visibility settings.

## Facts
- Command ran via bash heredoc in /tmp using python3
- Script generates an ES256 JWT signed with a private .p8 key, using kid header and issuer claim for App Store Connect authentication
- Private key read from /Users/davec/Desktop/BoxTap/AuthKey_A67SDP4QFK.p8
- GET request sent to https://api.appstoreconnect.apple.com/v1/users?limit=20 with Authorization Bearer header
- Script prints username, firstName, lastName, roles, and allAppsVisible for each user in the response
- Non-200 responses are handled by printing the first 400 characters of the error body

## Concepts
- Apple App Store Connect API
- JWT authentication
- ES256 signing
- Bearer token
- REST API user listing

## Files
- `/Users/davec/Desktop/BoxTap/AuthKey_A67SDP4QFK.p8`

_Importance: 5 · Confidence: 1_
