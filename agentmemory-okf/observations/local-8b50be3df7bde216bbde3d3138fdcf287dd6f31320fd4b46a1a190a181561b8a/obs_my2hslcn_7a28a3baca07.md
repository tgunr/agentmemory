---
type: CommandRun
title: Himalaya email CLI search and message read via terminal
description: Ran himalaya envelope search on default account and read message 114993 from gmail
resource: agentmemory://observation/obs_my2hslcn_7a28a3baca07
tags: ["himalaya email CLI", "IMAP envelope search", "cron email notifications", "correo electrónico CLI", "commandrun"]
timestamp: 2026-12-25T04:30:29.399761+00:00
source: agentmemory
session_id: local-8b50be3df7bde216bbde3d3138fdcf287dd6f31320fd4b46a1a190a181561b8a
importance: 4
confidence: 1
---
# Summary

A terminal command used the himalaya email CLI to search the default account for envelopes after 2026-12-23 on page 2 with page size 60, then attempted to read message 114993 from the gmail account. The search succeeded and displayed a table of 2026-12-24 emails spanning cron notifications, shipping digests, marketing, and alerts. The second command's output was not captured before truncation.

## Facts
- Tool: terminal, command ran /opt/homebrew/bin/himalaya envelope search --account default --page 2 --page-size 60 'after 2026-12-23'; then echo ===BILLING; then /opt/homebrew/bin/himalaya message read 114993 --account gmail | head -70
- Status: ok, no error, duration 1921 ms, timeout 120 s
- Task ID: cron:4146a8cc1cca:ccb44672c82947fd816f5c57a9927239; tool call ID: call_28bae473e58ef75709491e1b
- Search returned a table of emails dated 2026-12-24 from senders including Cron (syncoid-runner), USPS Informed Delivery, ChatGPT, T-Mobile, Kickstargogo, EasyBacker, Harbor Freight, Product Hunt Daily, USAA, SpeTool
- Output was truncated; message read portion (===BILLING) not visible in the captured output

## Concepts
- himalaya email CLI
- IMAP envelope search
- cron email notifications
- correo electrónico CLI

## Files
- `/opt/homebrew/bin/himalaya`

_Importance: 4 · Confidence: 1_
