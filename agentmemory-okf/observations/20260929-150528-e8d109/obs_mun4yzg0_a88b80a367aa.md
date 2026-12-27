---
type: CommandRun
title: Read desktop i18n remote-override strings from HEAD
description: Inspected HEAD content for apps/desktop/src/i18n/en.ts lines 3185-3215
resource: agentmemory://observation/obs_mun4yzg0_a88b80a367aa
tags: ["i18n localization", "desktop app", "remote host connection", "pluralization rules", "token storage warning", "commandrun"]
timestamp: 2026-09-29T20:35:52.940366+00:00
source: agentmemory
session_id: 20260929_150528_e8d109
importance: 2
confidence: 1
---
# Summary

A terminal command read the desktop app's English localization file at HEAD, revealing UI strings for local install, session status, and connecting a profile to a remote host. This is useful for reviewing or updating desktop localization and remote connection behavior.

## Facts
- Command used git show HEAD:apps/desktop/src/i18n/en.ts and displayed lines 3185-3215 with exit code 0.
- The English i18n source includes installDeviceConfirm set to 'Install locally' and connectExistingInstead set to 'Connect to existing instead'.
- A status object defines pluralized messages for unread, needsInput, and working sessions, using singular and plural forms based on the count.
- remoteOverride contains menu text, host badge, profile connection title and description, remote URL and token labels/placeholders, invalid URL guidance, saved-token hint, a plaintext opt-in warning about no secure key storage and saving the token unencrypted on disk, a gateway collision warning, and confirmation text explaining that new chats will run on the remote host and that host commands/files will execute there.
- remoteOverride also includes connection actions and states: connect, connecting, disconnect, remove remote connection, and back.

## Concepts
- i18n localization
- desktop app
- remote host connection
- pluralization rules
- token storage warning

## Files
- `/Users/davec/.hermes/hermes-agent/apps/desktop/src/i18n/en.ts`

_Importance: 2 · Confidence: 1_
