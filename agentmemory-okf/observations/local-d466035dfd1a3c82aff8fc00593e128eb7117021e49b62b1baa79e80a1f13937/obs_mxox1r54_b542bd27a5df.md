---
type: CommandRun
title: Failed himalaya email command
description: Attempting to read specific email headers and search inbox
resource: agentmemory://observation/obs_mxox1r54_b542bd27a5df
tags: ["CLI argument error", "himalaya email client", "IMAP message retrieval", "commandrun"]
timestamp: 2026-12-15T16:28:44.584898+00:00
source: agentmemory
session_id: local-d466035dfd1a3c82aff8fc00593e128eb7117021e49b62b1baa79e80a1f13937
importance: 3
confidence: 1
---
# Summary

An attempt to use the himalaya CLI to read email headers and search the inbox failed because the `--header` flag is not supported in the current command context. The search for specific sender messages also yielded no results.

## Facts
- The command `himalaya message read` failed due to an invalid `--header` argument.
- The error message suggests using `-- --header` if passing it as a value or checking usage: `himalaya message read --account <NAME> --mailbox <NAME> <ID>`.
- The second part of the command (`himalaya envelope search`) executed but returned an empty list for messages from 'davec@carltontc.com' in the INBOX.

## Concepts
- CLI argument error
- himalaya email client
- IMAP message retrieval

## Files
- `[Gmail]/All Mail`
- `INBOX`

_Importance: 3 · Confidence: 1_
