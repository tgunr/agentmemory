---
type: CommandRun
title: write_file blocked by stale-content protection on last_run.txt
description: write_file attempted to overwrite /home/davec/.hermes/cron/email-inbox-triage/last_run.txt
resource: agentmemory://observation/obs_mxu4qbcy_856a3e5ba5b9
tags: ["stale write protection", "read-before-write", "file overwrite refusal", "patch vs write_file", "commandrun"]
timestamp: 2026-12-19T08:02:38.722730+00:00
source: agentmemory
session_id: local-39220346ec38d0a5053e2e45ae58758f2dc2b67bfc04a5cfd6031f325f053363
importance: 5
confidence: 1
---
# Summary

A write_file call tried to overwrite last_run.txt with a new timestamp but was blocked by the system's stale-write protection. The task had not previously read the file's full current content, so the overwrite was refused to prevent clobbering unrelated changes. The caller must read the file completely, merge the intended edit, and retry (preferably via patch for small edits).

## Facts
- Tool: write_file, path: /home/davec/.hermes/cron/email-inbox-triage/last_run.txt
- Attempted content: "2026-12-19T02:01:00-0600\n"
- Error: file exists but task has not seen its full current content; write refused, file NOT modified
- Task ID: cron:4146a8cc1cca:7676dc0710c14b098ab3207fdcf4e9d5; tool call ID: call_2ff58cb8c2be68b97b0952cb
- Duration: 37ms; status: error; stale_write_blocked: true
- Suggested remediation: read_file all pages, merge change, then write_file again, or use patch for targeted edit

## Concepts
- stale write protection
- read-before-write
- file overwrite refusal
- patch vs write_file

## Files
- `/home/davec/.hermes/cron/email-inbox-triage/last_run.txt`

_Importance: 5 · Confidence: 1_
