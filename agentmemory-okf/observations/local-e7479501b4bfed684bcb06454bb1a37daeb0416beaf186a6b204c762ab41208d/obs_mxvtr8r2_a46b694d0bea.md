---
type: discovery
title: Inspected JSON email envelope files in /tmp
description: Ran head -c 600 on /tmp/def.json and /tmp/gm.json
resource: agentmemory://observation/obs_mxvtr8r2_a46b694d0bea
tags: ["JSON email envelope export", "メールエンベロープJSONエクスポート", "discovery"]
timestamp: 2026-12-20T12:30:58.572077+00:00
source: agentmemory
session_id: local-e7479501b4bfed684bcb06454bb1a37daeb0416beaf186a6b204c762ab41208d
importance: 2
confidence: 1
---
# Summary

Read the first 600 bytes of two JSON files in /tmp to inspect their structure. Both files contain email envelope data exported as JSON with an "envelopes" top-level array, showing message metadata such as subjects, sender/recipient addresses, dates, and sizes. This confirms both files are structured email dumps usable for further processing.

## Facts
- Command: head -c 600 /tmp/def.json; echo; echo ---; head -c 600 /tmp/gm.json
- /tmp/def.json contains an "envelopes" array with email entries including ID 369780, subject "I Bought the ANTI-MacBook One Year Ago..." from Medium Daily Digest
- /tmp/gm.json contains an "envelopes" array with email entries including IDs 114795, 114793, 114792, subjects "Re: Hermes Agent" from davec@mac.com
- Both files are JSON exports of email metadata with fields: id, message-id, flags, subject, from, to, date, size, has-attachment
- Exit code was 0 with no errors

## Concepts
- JSON email envelope export
- メールエンベロープJSONエクスポート

## Files
- `/tmp/def.json`
- `/tmp/gm.json`

_Importance: 2 · Confidence: 1_
