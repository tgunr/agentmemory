---
type: discovery
title: Loaded email-inbox-triage skill for inbox triage
description: Skill metadata and procedure for prioritizing email threads and safely drafting replies
resource: agentmemory://observation/obs_mto8s1fw_d69b961a3143
tags: ["email inbox triage", "thread-aware prioritization", "safe reply drafting", "approval workflow", "SMTP duplicate retry risk", "discovery"]
timestamp: 2026-09-05T10:30:31.242872+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260905_053015
importance: 5
confidence: 1
---
# Summary

The agent loaded the email-inbox-triage skill to understand how to triage a mailbox into a bounded queue of decisions. The skill separates thread-aware prioritization and reply policy from provider connector commands and requires explicit approval before any send or delete action.

## Facts
- Skill is email-inbox-triage version 0.1.0 by Ben Barclay (benbarclay) for Hermes Agent, MIT license, supporting linux, macos, and windows.
- Description: triage an inbox by prioritizing threads and drafting replies safely; related skills are himalaya and google-workspace, which own provider commands.
- Default scope is read plus draft, not send or delete; "handle my inbox" does not imply send or delete permission.
- Procedure: set explicit account, folders/labels, half-open time window, unread/all status, thread cap, and allowed actions; retrieve complete threads and paginate; classify each thread; draft replies; present an approval batch; apply only approved actions and verify provider state.
- Dispositions are urgent reply, reply, action without reply, waiting, reference, and noise, each requiring a stated reason.
- Output shape: needs attention now, replies to approve, actions without replies, waiting on others, reference/noise summary, and coverage and failures.
- Pitfalls include treating unread as important, missing earlier unanswered questions in long threads, blindly retrying after SMTP succeeded but save-to-Sent failed (duplicate mail), and claiming inbox zero when pagination or another folder was omitted.

## Concepts
- email inbox triage
- thread-aware prioritization
- safe reply drafting
- approval workflow
- SMTP duplicate retry risk

_Importance: 5 · Confidence: 1_
