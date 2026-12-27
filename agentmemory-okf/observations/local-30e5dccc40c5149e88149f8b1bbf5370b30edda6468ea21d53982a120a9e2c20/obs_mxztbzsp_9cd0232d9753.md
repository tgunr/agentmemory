---
type: CommandRun
title: Himalaya email client version and envelope list
description: Terminal command run via task cron:4146a8cc1cca:f5a826edd50847949c6bad24e3e2501f
resource: agentmemory://observation/obs_mxztbzsp_9cd0232d9753
tags: ["himalaya email client", "IMAP envelope listing", "terminal command execution", "commandrun"]
timestamp: 2026-12-23T07:30:11.833825+00:00
source: agentmemory
session_id: local-30e5dccc40c5149e88149f8b1bbf5370b30edda6468ea21d53982a120a9e2c20
importance: 3
confidence: 1
---
# Summary

A terminal command verified the himalaya email client version and listed 15 recent email envelopes from the default account. The output showed messages from various senders with dates on Dec 22-23, 2026, confirming the client is functional and configured with multiple protocol backends including IMAP, SMTP, JMAP, Gmail, and msgraph.

## Facts
- Command: /opt/homebrew/bin/himalaya --version followed by himalaya envelope list --account default --page-size 15
- himalaya v2.1.0 build macos aarch64 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- 15 envelopes listed from default account; senders include Fidelity Investments, Polymaker, root, Harbor Freight, Bill O'Reilly, Klarna, Smithery Security Team
- Email dates range from 2026-12-22 to 2026-12-23; message sizes range from ~8.39 KiB to ~153.30 KiB
- Status: ok, duration 1723ms, no error

## Concepts
- himalaya email client
- IMAP envelope listing
- terminal command execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
