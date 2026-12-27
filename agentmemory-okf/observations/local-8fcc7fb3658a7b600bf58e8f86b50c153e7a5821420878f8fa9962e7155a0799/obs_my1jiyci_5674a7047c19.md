---
type: CommandRun
title: Read email via himalaya CLI
description: Retrieved message 370099 from default account
resource: agentmemory://observation/obs_my1jiyci_5674a7047c19
tags: ["himalaya CLI", "email retrieval", "HTML email", "commandrun"]
timestamp: 2026-12-24T12:31:12.738209+00:00
source: agentmemory
session_id: local-8fcc7fb3658a7b600bf58e8f86b50c153e7a5821420878f8fa9962e7155a0799
importance: 3
confidence: 1
---
# Summary

The terminal tool executed himalaya to read email message 370099 from the default account. It returned an HTML email dated December 23, 2026 from samhouston@smarthub.coop to davec@mac.com with the subject "Your Bills are Available". The command completed successfully with exit code 0 in 1288ms.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account default 370099 2>&1 | head -40
- Tool: terminal, exit code 0, status ok, duration 1288ms
- Email From: samhouston@smarthub.coop
- Email To: davec@mac.com
- Subject: Your Bills are Available
- Date: Wed, 23 Dec 2026 20:10:05 +0000
- Body: text/html, 10.45 KiB, quoted-printable

## Concepts
- himalaya CLI
- email retrieval
- HTML email

_Importance: 3 · Confidence: 1_
