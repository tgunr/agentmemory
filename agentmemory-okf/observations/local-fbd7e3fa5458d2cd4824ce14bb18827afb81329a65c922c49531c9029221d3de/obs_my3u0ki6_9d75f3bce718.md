---
type: CommandRun
title: himalaya envelope list retrieves Gmail emails
description: Terminal command listing 40 email envelopes from Gmail account
resource: agentmemory://observation/obs_my3u0ki6_9d75f3bce718
tags: ["himalaya email CLI", "Gmail envelope listing", "cron task execution", "commandrun"]
timestamp: 2026-12-26T03:00:23.118668+00:00
source: agentmemory
session_id: local-fbd7e3fa5458d2cd4824ce14bb18827afb81329a65c922c49531c9029221d3de
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya CLI to list email envelopes from a Gmail account, returning a table of messages. The inbox contains a thread of "Re: Hermes Agent" emails from davec@mac.com, security alerts from Apple and Facebook, and marketing/newsletter emails. The command completed successfully in 758ms as part of a cron task.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 40 2>&1 | sed -n '1,60p'
- Execution duration: 758ms, status: ok, no error
- Task ID: cron:4146a8cc1cca:1026e54f45f848c192eddecec6fe7bf0
- Multiple "Re: Hermes Agent" emails from davec@mac.com dated 2026-12-25
- Security emails: Apple password reset (IDs 115066-115064), Facebook login alert (ID 115061)
- Marketing emails from MyMiniFactory and VEVOR; newsletter from Ground News

## Concepts
- himalaya email CLI
- Gmail envelope listing
- cron task execution

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
