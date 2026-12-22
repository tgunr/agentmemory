---
type: CommandRun
title: himalaya v2.1.0 version check and email envelope listing
description: Ran himalaya --version and envelope list on default account via terminal
resource: agentmemory://observation/obs_mxvsnqgl_17614e57638b
tags: ["himalaya email CLI", "IMAP", "JMAP", "envelope listing", "commandrun"]
timestamp: 2026-12-20T12:00:15.281920+00:00
source: agentmemory
session_id: local-ff6f5732b2087811565b6601539732c6265b75a2c9e1a3d2148a00c2344b57cc
importance: 3
confidence: 1
---
# Summary

Executed a terminal command to check himalaya version and list email envelopes from the default account. himalaya v2.1.0 is built for macOS aarch64 with broad protocol support including IMAP, JMAP, SMTP, and Gmail. The envelope list showed recent emails from 2026-12-20, primarily marketing newsletters and system cron alerts from a Proxmox VE host.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya, build macos aarch64
- Enabled features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Command: himalaya envelope list --account default --page-size 20, output piped through head -40
- Listed ~20 email envelopes dated 2026-12-20, IDs from 369778 down to 369759 (truncated)
- Senders include Kickstargogo, Internxt, davec@carltontc.com, Harvey Tools, Amazon.com, Wikiloc, root, Harbor Freight, Quora, Apple, Cloudflare
- Cron syncoid-runner alert emails from davec@carltontc.com for datasets beta/ai, alpha/sources, rpool/ROOT/pve-1, alpha/work, alpha/data

## Concepts
- himalaya email CLI
- IMAP
- JMAP
- envelope listing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
