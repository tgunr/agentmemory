---
type: CommandRun
title: Security Keychain Dump
description: Extracting GrokOAuthTokens from system keychain
resource: agentmemory://observation/obs_mxot2kst_809f843084e1
tags: ["macOS Keychain", "OAuth tokens", "security dump-keychain", "cdhash", "commandrun"]
timestamp: 2026-12-15T14:37:24.557266+00:00
source: agentmemory
session_id: local-1c07f48a12a889e7ada40a97dbc3f418e840ed9b6d6a76c8958aa67c1f026026
importance: 5
confidence: 1
---
# Summary

The user ran a security command to dump the keychain and filter for GrokOAuthTokens. This was used to inspect the metadata and access permissions associated with the Grok authentication tokens within the WarpOss service.

## Facts
- Command executed: security dump-keychain -a | awk '/GrokOAuthTokens/...'
- Found entry for 'GrokOAuthTokens' with service 'dev.warp.WarpOss'
- Application access details include cdhashes and identifiers for WarpOss.app
- Created by 'Apple Development: David Carlton (D8BD4M78SW)'

## Concepts
- macOS Keychain
- OAuth tokens
- security dump-keychain
- cdhash

## Files
- `/Users/davec/Work/OpenWarp/target/debug/bundle/osx/WarpOss.app`

_Importance: 5 · Confidence: 1_
