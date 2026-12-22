---
type: CommandRun
title: List Gmail envelopes via himalaya email client
description: Terminal command showing 25 recent Gmail message headers
resource: agentmemory://observation/obs_mxy23yvt_39f3ca237c46
tags: ["himalaya email client", "Gmail envelope listing", "terminal command", "commandrun"]
timestamp: 2026-12-22T02:00:21.593308+00:00
source: agentmemory
session_id: local-dd4b17c1edeb2a7c38c7daf44d07e704959de709cfae9e8a1732823bec1d7c21
importance: 3
confidence: 1
---
# Summary

A terminal command used the himalaya email client to list 25 recent Gmail envelope headers. The command completed successfully in 832 ms, displaying a mix of personal correspondence (Re: Hermes Agent threads with davec@mac.com), newsletters, and service notifications such as a WebCatalog sign-in code and Starlink promotion.

## Facts
- Executed: cd ~ && /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25 2>&1 | head -60
- Tool: terminal, status: ok, duration: 832 ms, error: none
- Email account: gmail via himalaya CLI client
- Senders include davec@mac.com (Re: Hermes Agent threads), Ground News, WebCatalog, MyMiniFactory, Quora Digest, Starlink
- Message dates range from 2026-12-21 to 2026-12-22

## Concepts
- himalaya email client
- Gmail envelope listing
- terminal command

_Importance: 3 · Confidence: 1_
