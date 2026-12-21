---
type: CommandRun
title: Parse Apple Mail .emlx file with forwarded Apple order confirmation
description: Terminal python3 email extraction from Sent Messages.mbox
resource: agentmemory://observation/obs_mtk8zi2i_1f56f6f3dcc9
tags: ["email parsing", ".emlx format", "Apple Mail", "quoted-printable", "MIME multipart", "commandrun"]
timestamp: 2026-09-02T15:25:14.675273+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 4
confidence: 1
---
# Summary

A python3 one-liner was executed in the terminal to read and decode an Apple Mail .emlx message from the Sent Messages.mbox store. Because the script started parsing at the first blank line, the RFC822 header block was skipped, returning None for Subject, To, and Date. The decoded body revealed a forwarded Apple Store order confirmation (order W959717177, April 2020) for a refurbished MacBook Pro totaling $2,666.11, shipped to Dave Carlton in Menifee, CA.

## Facts
- Command ran python3 to parse .emlx file: ~/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/7/2/Messages/27896.emlx
- Script split raw bytes on first \n\n and parsed only the body, so SUBJ, TO, and DATE headers printed as None
- Extracted body is a forwarded Apple Store order confirmation from April 7, 2020, order W959717177, for a refurbished 15.4-inch MacBook Pro 2.4GHz 8-core Intel Core i9 (Space Gray) at $2,447.00
- Order total $2,666.11, shipping to Dave Carlton, 30159 Old Mill Rd, Menifee CA 92584-1316, United States; recipient davec@mac.com
- Exit code 0; body content is quoted-printable encoded text/plain charset=utf-8

## Concepts
- email parsing
- .emlx format
- Apple Mail
- quoted-printable
- MIME multipart

## Files
- `/Users/davec/Library/Mail/V10/C6E3F5E0-5850-4E8C-A3FE-6F6C3F3BF71F/Sent Messages.mbox/76948943-1228-488C-90DF-AD815F39083F/Data/7/2/Messages/27896.emlx`

_Importance: 4 · Confidence: 1_
