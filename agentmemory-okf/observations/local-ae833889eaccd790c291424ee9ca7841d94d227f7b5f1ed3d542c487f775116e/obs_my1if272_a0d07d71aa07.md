---
type: CommandRun
title: Listed Gmail mail envelopes via Himalaya CLI
description: Post-tool observation for terminal command listing Gmail envelopes
resource: agentmemory://observation/obs_my1if272_a0d07d71aa07
tags: ["Himalaya CLI", "mail envelope listing", "Gmail account", "terminal command execution", "commandrun"]
timestamp: 2026-12-24T12:00:11.486952+00:00
source: agentmemory
session_id: local-ae833889eaccd790c291424ee9ca7841d94d227f7b5f1ed3d542c487f775116e
importance: 2
confidence: 1
---
# Summary

The terminal command successfully listed the latest 30 Gmail mail envelopes through the Himalaya CLI. The output confirms account activity with several Hermes Agent replies plus marketing, digest, and security/notification emails, though the full table was truncated.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 30 2>&1
- Status ok, no error; duration 836 ms
- Output is a table of email envelope metadata with columns ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Recent entries include ID 114985 Re: Hermes Agent from davec@mac.com, 114984 Quora Digest, 114983 Re: Hermes Agent from davec@mac.com, 114982 MyMiniFactory promo, 114981 Re: Hermes Agent from davec@mac.com, 114980 Plex sign-in notice, and 114977 Quora Digest
- Some entries carry an asterisk flag, including 114984, 114982, 114980, 114977, 114975, 114974, and 114973
- Output was truncated after entry 114973, a Re: [aquamacs-devel] message

## Concepts
- Himalaya CLI
- mail envelope listing
- Gmail account
- terminal command execution

_Importance: 2 · Confidence: 1_
