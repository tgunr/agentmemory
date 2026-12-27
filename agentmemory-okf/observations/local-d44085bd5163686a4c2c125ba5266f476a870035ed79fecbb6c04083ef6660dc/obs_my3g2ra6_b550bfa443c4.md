---
type: CommandRun
title: himalaya email client lists envelopes for default account
description: Terminal command checked himalaya version and listed recent emails
resource: agentmemory://observation/obs_my3g2ra6_b550bfa443c4
tags: ["himalaya email client", "IMAP/JMAP email protocols", "command line interface", "commandrun"]
timestamp: 2026-12-25T20:30:10.590174+00:00
source: agentmemory
session_id: local-d44085bd5163686a4c2c125ba5266f476a870035ed79fecbb6c04083ef6660dc
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to check the himalaya email client version and list recent envelopes for the default account. The output confirmed himalaya v2.1.0 with multiple protocol backends and displayed a table of ~25 emails from December 25, 2026, including subjects like "Service was terrible" and "Christmas Wish List." The command ran without error.

## Facts
- himalaya v2.1.0 built for macOS aarch64 with smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir support
- Command: /opt/homebrew/bin/himalaya --version; himalaya envelope list --account default | head -40
- Listed ~25 emails dated 2026-12-25 from senders including GoDaddy, Nextcloud, Canva, Etsy, Kickstarter, ACME DOLL
- Command completed successfully in 1670ms with no errors

## Concepts
- himalaya email client
- IMAP/JMAP email protocols
- command line interface

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
