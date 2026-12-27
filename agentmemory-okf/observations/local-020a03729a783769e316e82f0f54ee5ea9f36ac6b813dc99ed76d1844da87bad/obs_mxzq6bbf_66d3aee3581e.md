---
type: CommandRun
title: Listed emails via himalaya envelope list with spam filtering
description: post_tool_call hook, cron task cron:4146a8cc1cca:be83e34c88484ea09a5752068fc87211
resource: agentmemory://observation/obs_mxzq6bbf_66d3aee3581e
tags: ["himalaya email CLI", "envelope list", "cron task", "commandrun"]
timestamp: 2026-12-23T06:01:47.979261+00:00
source: agentmemory
session_id: local-020a03729a783769e316e82f0f54ee5ea9f36ac6b813dc99ed76d1844da87bad
importance: 2
confidence: 1
---
# Summary

A terminal command was executed to enumerate recent email envelopes from two himalaya accounts, applying an extensive exclusion filter to remove newsletters and marketing mail. The command returned successfully, showing a mix of system monitoring alerts (root), financial/transactional messages (Klarna, Robinhood, GoDaddy), and personal correspondence. The output was truncated after the default account listing.

## Facts
- Ran /opt/homebrew/bin/himalaya envelope list for accounts "default" and "gmail" with -s 150 flag
- Output filtered with grep -viE to exclude newsletters and marketing senders including Amazon, Etsy, Kickstarter, Quora, GoDaddy, and many others
- Results cut to 160 characters per line and limited to 30 lines per account via head -30
- Command completed successfully in 2498ms with no error
- Visible emails include system monitoring alerts from root, Klarna, TMDB, Robinhood, GoDaddy Renewals, and various personal/transactional messages

## Concepts
- himalaya email CLI
- envelope list
- cron task

_Importance: 2 · Confidence: 1_
