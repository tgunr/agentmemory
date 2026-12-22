---
type: CommandRun
title: Claude AI export download returned HTML instead of ZIP files
description: Downloaded three export files from claude.ai but all are HTML documents, not valid zips
resource: agentmemory://observation/obs_mti5drpd_1f8f37b6edfe
tags: ["Claude AI data export", "ZIP download failure", "HTML error page instead of binary archive", "commandrun"]
timestamp: 2026-09-01T04:08:49.535211+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 5
confidence: 1
---
# Summary

A shell command created ~/data/claude-export and downloaded three files from claude.ai export endpoints, but the `file` command revealed all three are HTML documents (5698 bytes each) rather than valid ZIP files. This indicates the export download failed—likely due to authentication, expired URLs, or an error page being served instead of the actual data archives.

## Facts
- Created directory ~/data/claude-export and attempted to download three files: light_metadata-000.zip, projects-000.zip, conversations-000.zip
- All three files are exactly 5698 bytes and identified by `file` as HTML document text, ASCII text, with very long lines and no line terminators
- Export source ID in URLs: abff1189-619a-44e1-85dc-40353df7068f
- Command exit code was 0, but downloads contain HTML error/content rather than actual ZIP archives

## Concepts
- Claude AI data export
- ZIP download failure
- HTML error page instead of binary archive

## Files
- `/Users/davec/data/claude-export/light_metadata-000.zip`
- `/Users/davec/data/claude-export/projects-000.zip`
- `/Users/davec/data/claude-export/conversations-000.zip`

_Importance: 5 · Confidence: 1_
