---
type: CommandRun
title: Listed PayPal statements zip archive via SSH
description: Ran unzip -l on pro.local for ~/Downloads/paypal-2026.zip
resource: agentmemory://observation/obs_mtbh9r9e_227cc39d970c
tags: ["SSH remote command execution", "zip archive listing", "financial statements", "commandrun"]
timestamp: 2026-08-27T12:07:14.495039+00:00
source: agentmemory
session_id: 20260827_061554_5624c3
importance: 2
confidence: 1
---
# Summary

An SSH command was executed on pro.local to list the contents of ~/Downloads/paypal-2026.zip. The archive holds seven monthly PayPal statement PDFs covering January through July 2026, totaling about 1.9 MB uncompressed. The command completed successfully.

## Facts
- Command: ssh pro.local 'unzip -l ~/Downloads/paypal-2026.zip'
- Archive contains 7 PDF statement files: statement-Jan-2026.pdf through statement-Jul-2026.pdf
- Each file is approximately 271-273 KB
- Total uncompressed size: 1,910,277 bytes across 7 files
- All files dated 08-27-2026 12:04
- Exit code 0, no error

## Concepts
- SSH remote command execution
- zip archive listing
- financial statements

## Files
- `/Users/davec/Downloads/paypal-2026.zip`

_Importance: 2 · Confidence: 1_
