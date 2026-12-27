---
type: Error
title: Himalaya email read failed: missing message ID
description: Attempted to read email from "Tom Bills" but envelope lookup returned no match
resource: agentmemory://observation/obs_my0maar4_166f76a27f6b
tags: ["email CLI", "himalaya", "cron task", "error"]
timestamp: 2026-12-23T21:00:41.584608+00:00
source: agentmemory
session_id: local-77fdd5c5849e9c665e94341a3eb7f88621b7ab9470b56351c82d67ee0eba74dc
importance: 2
confidence: 1
---
# Summary

A cron-triggered attempt to read an email from "Tom Bills" via himalaya failed because the envelope list did not contain a matching sender. The nested command substitution produced an empty ID, causing himalaya to reject the read command. No email content was retrieved.

## Facts
- Command used himalaya CLI to list envelopes then read a message from sender "Tom Bills"
- The nested envelope list grep for "Tom Bills" returned no match, yielding an empty ID argument
- Himalaya reported error: required argument <ID> not provided
- Exit code was 0 despite error in output

## Concepts
- email CLI
- himalaya
- cron task

_Importance: 2 · Confidence: 1_
