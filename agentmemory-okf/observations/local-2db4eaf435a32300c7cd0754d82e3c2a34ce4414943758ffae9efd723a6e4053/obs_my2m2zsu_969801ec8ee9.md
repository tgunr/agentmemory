---
type: CommandRun
title: himalaya email search query parse error
description: Terminal command searched for subject Sanoid but --page-size was parsed as query filter
resource: agentmemory://observation/obs_my2m2zsu_969801ec8ee9
tags: ["himalaya CLI", "email search query parsing", "command-line argument parsing", "commandrun"]
timestamp: 2026-12-25T06:30:33.150204+00:00
source: agentmemory
session_id: local-2db4eaf435a32300c7cd0754d82e3c2a34ce4414943758ffae9efd723a6e4053
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to search emails by subject "Sanoid" with a --page-size flag, but himalaya interpreted --page-size as part of the search query string, producing a parse error at the hyphen. The shell exit code was 0 because output was piped through tail, though himalaya itself failed to parse the query and suggested enabling --log-level for verbose logging.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope search --account default 'subject Sanoid' --page-size 15 2&>1 | tail -22
- himalaya error: cannot parse search emails query `subject Sanoid --page-size 15`
- Parse error at query:1:16 found '-' expected space between filters, `and`, `or`, or end of input
- Tool duration 944ms, outer exit_code 0 via pipe to tail, is_error false
- Task ID: cron:4146a8cc1cca:ab51521feb17411c87fd3cc85ff520ba

## Concepts
- himalaya CLI
- email search query parsing
- command-line argument parsing

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
