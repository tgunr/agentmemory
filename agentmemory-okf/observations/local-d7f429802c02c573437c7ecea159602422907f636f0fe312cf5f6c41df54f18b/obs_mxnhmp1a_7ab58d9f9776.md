---
type: CommandRun
title: Search for Telegram credentials and environment variables
description: Attempting to locate Telegram-related secrets in keychain and env
resource: agentmemory://observation/obs_mxnhmp1a_7ab58d9f9776
tags: ["macOS Keychain", "environment variables", "credential auditing", "security command line", "commandrun"]
timestamp: 2026-12-14T16:29:21.598278+00:00
source: agentmemory
session_id: local-d7f429802c02c573437c7ecea159602422907f636f0fe312cf5f6c41df54f18b
importance: 4
confidence: 1
---
# Summary

The system executed a series of security commands to audit the presence of Telegram credentials in the macOS keychain and environment variables. While a direct password match wasn't found, specific service blobs related to Telegram passcodes were identified.

## Facts
- The command `security find-generic-password -s telegram` failed to find a matching item in the keychain.
- Keychain dump revealed service blobs for "org.telegram.passcode.v1".
- Environment variables `TELEGRAM_REACTIONS` and `TELEGRAM_ALLOWED_CHATS` are present.

## Concepts
- macOS Keychain
- environment variables
- credential auditing
- security command line

## Files
- `~/Library/Keychains/login.keychain-db`

_Importance: 4 · Confidence: 1_
