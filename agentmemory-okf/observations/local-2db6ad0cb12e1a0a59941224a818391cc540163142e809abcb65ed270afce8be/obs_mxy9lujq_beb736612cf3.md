---
type: CommandRun
title: himalaya v2.1.0 version check and envelope list
description: Terminal command listing 20 emails from default account
resource: agentmemory://observation/obs_mxy9lujq_beb736612cf3
tags: ["himalaya CLI", "email envelope listing", "IMAP JMAP client", "commandrun"]
timestamp: 2026-12-22T05:30:13.094939+00:00
source: agentmemory
session_id: local-2db6ad0cb12e1a0a59941224a818391cc540163142e809abcb65ed270afce8be
importance: 4
confidence: 1
---
# Summary

The terminal executed /opt/homebrew/bin/himalaya --version followed by envelope list for the default account. Output confirmed himalaya v2.1.0 is built for macOS aarch64 with IMAP, JMAP, SMTP, and multiple backend backends enabled, and successfully retrieved 20 email headers with subjects, senders, dates, and sizes.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya with +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir support
- Build: macOS aarch64, git revision unknown
- Command completed successfully in 2426ms with no error
- Listed 20 envelopes including cron syncoid jobs, D-Wave SEC filing, Houston Chronicle, Aikido digest, Prime Video, and Amazon order notifications

## Concepts
- himalaya CLI
- email envelope listing
- IMAP JMAP client

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
