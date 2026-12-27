---
type: CommandRun
title: Listed Gmail envelopes with Himalaya CLI
description: Terminal command fetched and sliced Gmail mail envelopes for the middle range of a 100-message page
resource: agentmemory://observation/obs_mxzwkbb1_cb93cf0ea5f2
tags: ["Himalaya email CLI", "Gmail account mail envelope listing", "terminal pipe with sed line slicing", "mailbox pagination", "commandrun"]
timestamp: 2026-12-23T09:00:38.845536+00:00
source: agentmemory
session_id: local-0b2ffe407970f988a52e0cd253944826424c560bcec9a73649d1e4722c281845
importance: 2
confidence: 1
---
# Summary

The agent ran a Himalaya mail command to enumerate Gmail envelopes and printed a sliced range of the listing. The result is a routine mailbox inspection showing recent emails, but the full output was truncated after the visible rows.

## Facts
- Command used: /opt/homebrew/bin/himalaya envelope list --account gmail --page-size 100 2>&1 | sed -n '25,120p'
- Tool status was ok after 1046 ms with no error message.
- Output listed Gmail envelope IDs around 114921 down to 114900, including recent Re: Hermes Agent messages and notifications/digests.
- Entries included senders such as davec@mac.com, Quora Digest, Alerts in Northridge, MyMiniFactory, The Termly Team, and Plex.
- Displayed dates span 2026-12-22 and sizes from roughly 7.84 KiB to 99.31 KiB in the visible excerpt.

## Concepts
- Himalaya email CLI
- Gmail account mail envelope listing
- terminal pipe with sed line slicing
- mailbox pagination

_Importance: 2 · Confidence: 1_
