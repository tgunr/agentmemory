---
type: CommandRun
title: himalaya email envelope list executed
description: Listed 30 emails from default account via terminal
resource: agentmemory://observation/obs_mxwkj496_3ccac00fd07f
tags: ["himalaya email CLI", "cron job", "syncoid-runner", "ZFS dataset replication", "commandrun"]
timestamp: 2026-12-21T01:00:29.130356+00:00
source: agentmemory
session_id: local-3532813a88c1334014f274fbdfa6598e8d5bd122df50766ed4f8edb5651bb7b7
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to list 30 envelope headers from the default account. The output included a mix of personal/commercial emails and automated cron job notifications from a syncoid-runner managing ZFS datasets. The command completed successfully with no errors.

## Facts
- Command: cd /tmp; /opt/homebrew/bin/himalaya envelope list --account default --page-size 30
- Tool: terminal, status: ok, duration: 1147ms, task_id: cron:4146a8cc1cca:657df174ac9d419bb680510c2a79bee6
- Emails dated 2026-12-20 from senders including FedEx, IMDb, USAA, ROCKLER, PwnCNC, Product Hunt, KSGadgets, Atomm
- Cron emails from syncoid-runner for datasets: alpha/documentation, beta/zips, beta/3cl, alpha/www
- Output truncated after displaying email ID 369805

## Concepts
- himalaya email CLI
- cron job
- syncoid-runner
- ZFS dataset replication

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
