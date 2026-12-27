---
type: CommandRun
title: List Gmail envelopes via himalaya (cron task)
description: Page-size 25 envelope listing for gmail account
resource: agentmemory://observation/obs_my0hzfdw_995cc41c8f5c
tags: ["himalaya CLI", "email inbox triage", "cron task", "commandrun"]
timestamp: 2026-12-23T19:00:15.908793+00:00
source: agentmemory
session_id: local-85a91fafda6ad320e00ea7cdc3b44c474541ff2dbc4ab9d1c6337c552963c940
importance: 3
confidence: 1
---
# Summary

A cron job listed the latest 25 Gmail envelopes using himalaya. The inbox is dominated by an ongoing "Re: Hermes Agent" thread with davec@mac.com plus several starred marketing/digest emails and a VoIP.ms low-balance notice; output was truncated.

## Facts
- Command: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 25, tail -40
- Returned ~25 envelopes; output truncated at end
- Multiple "Re: Hermes Agent" threads from davec@mac.com (IDs 114940-114963)
- Marketing/newsletter senders present: Atomm, Makera, Quora Digest, Internxt, Harvey Tools
- VoIP.ms low balance alert (ID 114954, starred)
- Execution duration ~894ms, status ok, no error

## Concepts
- himalaya CLI
- email inbox triage
- cron task

_Importance: 3 · Confidence: 1_
