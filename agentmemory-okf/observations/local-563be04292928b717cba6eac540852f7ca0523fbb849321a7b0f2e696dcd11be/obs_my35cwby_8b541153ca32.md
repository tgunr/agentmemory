---
type: CommandRun
title: Himalaya email client version verification
description: Terminal command executed to check himalaya version and build features
resource: agentmemory://observation/obs_my35cwby_8b541153ca32
tags: ["himalaya email client", "IMAP SMTP JMAP", "maildir", "version check", "commandrun"]
timestamp: 2026-12-25T15:30:07.918309+00:00
source: agentmemory
session_id: local-563be04292928b717cba6eac540852f7ca0523fbb849321a7b0f2e696dcd11be
importance: 3
confidence: 1
---
# Summary

A terminal command was run to verify the himalaya email client installation. The output confirms himalaya v2.1.0 is built for macOS aarch64 with support for SMTP, IMAP, JMAP, Gmail, m2dir, rustls-ring, msgraph, maildir, and pimdir. The command completed successfully with exit code 0.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya
- Build features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Platform: macOS aarch64
- Command: /opt/homebrew/bin/himalaya --version; echo "---"; date
- Exit code: 0, duration: 1210ms, no error
- Local time: Fri Dec 25 09:30:07 CST 2026

## Concepts
- himalaya email client
- IMAP SMTP JMAP
- maildir
- version check

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
