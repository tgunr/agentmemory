---
type: CommandRun
title: Check Himalaya email client version and list inbox envelopes
description: Terminal command run for task cron:4146a8cc1cca:e85940b4b4f64259a02cf53e19aeff1c
resource: agentmemory://observation/obs_my1kk6xg_da8b0446ce62
tags: ["Himalaya CLI email client", "envelope list", "cron notifications", "Sanoid/Syncoid monitoring", "ZFS syncoid cleanup", "commandrun"]
timestamp: 2026-12-24T13:00:10.132871+00:00
source: agentmemory
session_id: local-02e8c57b72bc915f60d711f17c8d003e3ad171c3df3cd35c6382d4041fef12c5
importance: 3
confidence: 1
---
# Summary

The agent checked the installed Himalaya email client version and listed recent inbox messages for the default account. The output confirms the tool is functional and shows a mix of system cron notifications, monitoring alerts, and routine newsletters. This is relevant for any email-processing or inbox-scanning workflow in the environment.

## Facts
- Himalaya email client version v2.1.0 with features: smtp, imap, jmap, gmail, m2dir, rustls-ring, msgraph, maildir, pimdir
- Build target: macOS aarch64 (Apple Silicon)
- Command used: /opt/homebrew/bin/himalaya envelope list --account default --page-size 20
- Inbox shows 20+ recent messages including cron job reports from davec@carltontc.com (anacron test, syncoid-runner --cleanup for datasets alpha/sources, alpha/data, beta/ai, rpool/ROOT/pve-1, alpha/work)
- Other emails include: Houston Chronicle news (713 Morning), Readwise daily digest, Navigraph AIRAC Cycle 2613 aviation chart update, USAA bank debit alert, Sanoid/Syncoid monitoring warnings and critical issues, Affinity newsletter
- Command completed successfully (status ok, no errors), duration ~1953ms

## Concepts
- Himalaya CLI email client
- envelope list
- cron notifications
- Sanoid/Syncoid monitoring
- ZFS syncoid cleanup

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 3 · Confidence: 1_
