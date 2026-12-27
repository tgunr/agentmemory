---
type: CommandRun
title: INBOX triage via himalaya CLI with unsupported --search flag
description: terminal command reading gmail message 114978 and listing VoIP.ms envelopes
resource: agentmemory://observation/obs_my1ax4ye_7ba5e6ff1d80
tags: ["himalaya CLI", "email triage", "IMAP", "VoIP.ms", "pve backup monitoring", "Sanoid/Syncoid", "commandrun"]
timestamp: 2026-12-24T08:30:17.942280+00:00
source: agentmemory
session_id: local-da157f0a825c4b36aca96214cfac8734cfc780ef16ac9445714a92450f259194
importance: 5
confidence: 1
---
# Summary

A terminal command ran an INBOX triage workflow using the himalaya CLI, reading a specific gmail message and attempting to list VoIP.ms envelopes. The triage report surfaced a Smithery security breach, an electric co-op bill, a VoIP.ms low balance, and recurring pve backup monitoring failures. The --search argument is not supported by himalaya envelope list, producing a usage error that truncated the envelope listing.

## Facts
- Command: /opt/homebrew/bin/himalaya message read --account gmail 114978 and himalaya envelope list --account gmail --page-size 10 --search 'from "VoIP.ms"', timeout 120s, duration 664ms, status ok
- himalaya IMAP v2.1.0; accounts checked: default (iCloud, davec@mac.com) and gmail (davec@carltontc.com), window 2026-12-22 through now, ~190 envelopes scanned, 8 non-newsletter senders read in full
- INBOX TRIAGE 2026-12-24 02:00 CST flags Smithery Security breach (unauthorized access 12-16, account details/API keys exposed), Sam Houston Electric Co-op bill due, and VoIP.ms low balance $9.21 below $10 threshold sent to davec@polymicro.net
- Halo Collar warranty returns AW-20261113-149146 (serial 25h4382886rt) and AW-20261113-149184 (serial 25h4325037rt); TECHY CONROE and The Fix - The Woodlands repair requests acknowledged 12-23
- Sanoid/Syncoid monitoring on pve reports Critical Issues: destination root@syncoid.polymicro.net:data1/{data,repository,sources} not accessible, no snapshots on tank/alpha/{media,sites} or tank/dpool; repeated nightly
- himalaya envelope list returned error: unexpected argument '--search'; the flag is unsupported by that subcommand
- No messages were sent, deleted, or archived during this job

## Concepts
- himalaya CLI
- email triage
- IMAP
- VoIP.ms
- pve backup monitoring
- Sanoid/Syncoid

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 5 · Confidence: 1_
