---
type: CommandRun
title: Himalaya email client version check and envelope list
description: Terminal command listing 20 recent emails from default account
resource: agentmemory://observation/obs_my3x7zpu_5b5b9c181720
tags: ["Himalaya email client", "CLI email management", "terminal command execution", "commandrun"]
timestamp: 2026-12-26T04:30:08.274602+00:00
source: agentmemory
session_id: local-ee8d9ab567b5d96fbdf6e005663b9ddfaa9e499209db20fe69bc47bc03940032
importance: 3
confidence: 1
---
# Summary

A terminal command was run to verify the Himalaya email client installation and list recent email envelopes from the default account. Himalaya v2.1.0 is confirmed working on macOS aarch64 with support for IMAP, SMTP, JMAP, Gmail, and multiple mail directory formats. The output shows the client is actively connected and retrieving emails, including automated system notifications and personal messages.

## Facts
- Command executed: /opt/homebrew/bin/himalaya --version; echo "---"; /opt/homebrew/bin/himalaya envelope list --account default --page-size 20 2&>1 | head -40
- Himalaya version: v2.1.0 with features +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Build: macos aarch64, git revision unknown
- Command completed successfully with status ok, no error message, duration 1686ms
- 20 email envelopes listed with columns: ID, FLAGS, SUBJECT, FROM, DATE, SIZE
- Emails include scam warnings, syncoid cron notifications from davec@carltontc.com, Facebook login alerts, and personal correspondence

## Concepts
- Himalaya email client
- CLI email management
- terminal command execution

_Importance: 3 · Confidence: 1_
