---
type: CommandRun
title: himalaya email client version check and iCloud inbox listing
description: Terminal command executed via tool_call_id call_f1d5c4864c923af244f368ed
resource: agentmemory://observation/obs_mxxxtgua_86b3908c39b1
tags: ["himalaya email client", "IMAP", "iCloud", "terminal command", "commandrun"]
timestamp: 2026-12-22T00:00:13.186926+00:00
source: agentmemory
session_id: local-719207c40e3ef7df69080bb0604cab34a8e84f5fdc3c06b0f3b712a5667619fe
importance: 3
confidence: 1
---
# Summary

A terminal command was executed to verify himalaya version and list the 25 most recent emails from the default iCloud account. The command succeeded, confirming himalaya v2.1.0 is installed on macOS aarch64 with multiple protocol backends enabled. The inbox contains emails from sources including Amazon, Prime Video, FedEx, Aikido Security, and cron jobs from davec@carltontc.com.

## Facts
- himalaya v2.1.0 installed at /opt/homebrew/bin/himalaya, build: macos aarch64
- Enabled features: +smtp +imap +jmap +gmail +m2dir +rustls-ring +msgraph +maildir +pimdir
- Command ran: /opt/homebrew/bin/himalaya --version; date; envelope list --account default -s 25
- System date: Mon Dec 21 18:00:12 CST 2026
- Default account is iCloud; 25 most recent emails listed with ID, flags, subject, from, date, size
- Task ID: cron:4146a8cc1cca:21ae8cc0dddf4fbdafe8f6e74f91d999; duration 1921ms; status ok; no error

## Concepts
- himalaya email client
- IMAP
- iCloud
- terminal command

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
