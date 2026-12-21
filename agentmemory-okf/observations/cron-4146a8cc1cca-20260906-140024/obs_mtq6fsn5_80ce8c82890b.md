---
type: Observation
title: Loaded email-inbox-triage skill for inbox triage
description: Skill defines thread-aware email prioritization and safe reply or draft workflow.
resource: agentmemory://observation/obs_mtq6fsn5_80ce8c82890b
tags: ["email inbox triage", "thread-aware classification", "safe reply drafting", "approval-gated provider actions", "SMTP Sent folder verification", "Himalaya", "Google Workspace", "observation"]
timestamp: 2026-09-06T19:00:33.081614+00:00
source: agentmemory
session_id: cron_4146a8cc1cca_20260906_140024
importance: 3
confidence: 1
---
# Summary

The agent loaded the email-inbox-triage skill, which defines a bounded inbox triage workflow. It prioritizes complete threads, classifies dispositions, drafts replies safely, and requires explicit approval before provider mutations. The workflow emphasizes verification and avoiding duplicate sends.

## Facts
- Skill email-inbox-triage version 0.1.0 by Ben Barclay (benbarclay), MIT license, supports linux, macos, and windows; tags are Email, Inbox, Triage, Replies, and Productivity; related skills are himalaya and google-workspace.
- The skill owns thread-aware prioritization and reply policy, while connector skills own provider commands.
- Default scope is read plus draft, not send or delete; resolve account, folders and labels, half-open time window, unread or all status, maximum thread count, and allowed actions before retrieval.
- Retrieve complete threads using himalaya, google-workspace, or the relevant connector; use structured filters, paginate to the stated bound, and read full threads rather than only the newest message.
- Classify threads as urgent reply, reply, action without reply, waiting, reference, or noise; extract sender request, deadline, commitments already made, attachments, and missing information.
- Draft replies in thread context by answering material questions, preserving tone, avoiding invented commitments, stating uncertainty, and resolving attachment or link facts before referencing them.
- Present an approval batch with account, recipient or thread, action, draft summary, deadline, and risk; approval can be individual or a clearly defined batch that maps unambiguously to provider actions.
- Apply and verify only approved sends, labels, archives, or follow-ups; inspect Sent before retrying ambiguous send errors because SMTP may succeed while save-to-Sent fails and causes duplicate mail; read back message, draft, or label state and report provider-confirmed results.
- Required output sections are needs attention now, replies to approve, actions without replies, waiting on others, reference or noise summary, and coverage and failures.
- Pitfalls include treating unread as important, missing earlier unanswered questions in long threads, duplicate mail from blind retries, and claiming inbox zero when pagination or another folder was omitted.
- The skill content was truncated after the pitfalls section, so only the available portion was captured.

## Concepts
- email inbox triage
- thread-aware classification
- safe reply drafting
- approval-gated provider actions
- SMTP Sent folder verification
- Himalaya
- Google Workspace

_Importance: 3 · Confidence: 1_
