---
type: CommandRun
title: Skill creation failed due to description length limit
description: skill_manage create 'apple-messages-evidence' rejected — 75-char description exceeds 60-char budget
resource: agentmemory://observation/obs_mu5ojfzn_b6db3380beb8
tags: ["skill management", "skill description length limit", "iMessage evidence extraction", "chat.db", "attributedBody NSAttributedString", "SQLite Apple epoch conversion", "~/Library/Messages/chat.db", "commandrun"]
timestamp: 2026-09-17T15:23:49.038412+00:00
source: agentmemory
session_id: 20260917_082221_f3ecf0
importance: 5
confidence: 1
---
# Summary

The skill_manage tool rejected creation of the "apple-messages-evidence" skill because its 75-character description exceeded the 60-character system-prompt budget for new skills. Descriptions must be a single sentence with the trigger first and ending in a period; longer text is truncated to 57 chars + "...", which destroys routing signal. The entire batch was rolled back with no skills created. The skill content details forensic extraction of iMessage/SMS/RCS transcripts from macOS chat.db, including SQL queries, attributedBody blob parsing, phone number masking, and chronological markdown report generation.

## Facts
- Skill name: apple-messages-evidence; operation: create; category: apple
- Error: description is 75 chars; new skills must fit 60-char system-prompt budget (one sentence, trigger first, ends with a period)
- Skill index truncates longer descriptions to 57 chars + "...", destroying routing signal
- failed_index: 0; batch aborted, all touched skills rolled back; completed_before_failure: 0
- Skill body covers iMessage/SMS/RCS transcript extraction from ~/Library/Messages/chat.db for court evidence
- Content includes SQLite queries, Apple epoch nanosecond conversion (date / 1000000000 + 978307200), attributedBody NSAttributedString handling, phone number masking, and chronological markdown output

## Concepts
- skill management
- skill description length limit
- iMessage evidence extraction
- chat.db
- attributedBody NSAttributedString
- SQLite Apple epoch conversion
- ~/Library/Messages/chat.db

## Files
- `~/Library/Messages/chat.db`

_Importance: 5 · Confidence: 1_
