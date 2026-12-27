---
type: CommandRun
title: Listed Apple Mail V10 directory structure
description: Terminal enumeration of ~/Library/Mail/V10 on macOS
resource: agentmemory://observation/obs_mx7fypm8_4bb856a89d6b
tags: ["Apple Mail", "mbox", "macOS", "email storage", "~/Library/Mail/V10", "commandrun"]
timestamp: 2026-12-03T10:58:24.176142+00:00
source: agentmemory
session_id: local-5db4292f0bb17b5b7072e951984ead871809562a1365f88041da1c147f1edb7b
importance: 3
confidence: 1
---
# Summary

A terminal command enumerated the Apple Mail V10 directory on a macOS system, revealing four UUID-named account directories each containing mbox files for mailboxes such as INBOX, Sent, Drafts, Junk, and provider-specific folders like [Gmail] and Government. The command succeeded, exposing the local email storage layout for user davec.

## Facts
- Command: ls ~/Library/Mail/V10/ 2>&1; echo ===; ls ~/Library/Mail/V10/*/ 2>&1 | head -40
- User home directory: /Users/davec/
- Mail application version: V10 (Apple Mail)
- Four UUID-named account directories found: 30012714-CFA4-4EDA-8F29-6F30C6EA5717, 5C7C2487-79E5-4187-8B9E-45F2474ACD4A, 93D09F21-7DC2-4FF3-9332-2C4AE2EE6F54, C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F
- MailData directory present alongside account folders
- mbox files observed include INBOX.mbox, Deleted Messages.mbox, Sent Messages.mbox, Drafts.mbox, Junk.mbox, Outbox.mbox, Archive.mbox
- Provider/special folders include [Gmail].mbox, [Airmail].mbox, Government.mbox, Guardio - Malicious.mbox, Recoverd Messages (iCloud).mbox
- Command exit code: 0, no error, duration 139ms

## Concepts
- Apple Mail
- mbox
- macOS
- email storage
- ~/Library/Mail/V10

## Files
- `~/Library/Mail/V10/`
- `/Users/davec/Library/Mail/V10/`

_Importance: 3 · Confidence: 1_
