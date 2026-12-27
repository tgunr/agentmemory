---
type: CommandRun
title: Himalaya inbox listing failed on unsupported --folder flag
description: Attempted to list recent mail for default and gmail accounts.
resource: agentmemory://observation/obs_my4a38zx_c390ad2f0a5d
tags: ["himalaya CLI", "email envelope listing", "command usage error", "commandrun"]
timestamp: 2026-12-26T10:30:22.029404+00:00
source: agentmemory
session_id: local-dc74069cc863521ac902c9b6103ad5c11ebe89921f356a9c56ab6a03a567532f
importance: 2
confidence: 1
---
# Summary

A terminal command tried to enumerate recent INBOX messages for the default and gmail mail accounts using himalaya. The himalaya CLI rejected the --folder option, so the inbox listing did not produce email data for either account.

## Facts
- Command ran himalaya envelope list with --account default and --account gmail, folder INBOX, page-size 60, after 2026-12-24.
- Both accounts returned error: unexpected argument '--folder' found; usage shows himalaya envelope list --account <NAME>.
- Tool status was ok with exit_code 0, but output contained two CLI usage errors and no email listing.

## Concepts
- himalaya CLI
- email envelope listing
- command usage error

_Importance: 2 · Confidence: 1_
