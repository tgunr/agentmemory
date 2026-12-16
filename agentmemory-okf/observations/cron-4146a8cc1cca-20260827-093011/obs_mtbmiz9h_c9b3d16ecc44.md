---
type: CommandRun
title: Python script execution for IMAP email retrieval
description: Attempting to list emails from Gmail via IMAP
resource: agentmemory://observation/obs_mtbmiz9h_c9b3d16ecc44
tags: ["IMAP", "Python NameError", "email header decoding", "Gmail IMAP", "commandrun"]
timestamp: 2026-08-27T14:34:22.851235+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260827_093011
importance: 3
confidence: 1
---
# Summary

A Python one-liner was executed to fetch email headers from Gmail using IMAP. The command failed due to a NameError because the helper function 'decode_mime' was defined at the end of the script instead of before its usage.

## Facts
- Script attempts to read credentials from ~/.config/himalaya/config.toml
- Target IMAP server: imap.gmail.com
- Target account: davec@polymicro.net
- Script failed with NameError: name 'decode_mime' is not defined
- The 'decode_mime' function was defined after it was called in the loop

## Concepts
- IMAP
- Python NameError
- email header decoding
- Gmail IMAP

## Files
- `~/.config/himalaya/config.toml`

_Importance: 3 · Confidence: 1_
