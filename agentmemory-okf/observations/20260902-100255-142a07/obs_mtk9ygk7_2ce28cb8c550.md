---
type: Error
title: Refused write_file for unmanaged skill macos-integrations
description: post_tool_call hook via skill_manage
resource: agentmemory://observation/obs_mtk9ygk7_2ce28cb8c550
tags: ["skill curation", "autonomous curation refusal", "Apple Mail", ".emlx parsing", "~/Library/Mail/V10", "error"]
timestamp: 2026-09-02T15:52:25.682661+00:00
source: agentmemory
session_id: 20260902_100255_142a07
importance: 3
confidence: 1
---
# Summary

The curator attempted to autonomously write documentation for the skill "macos-integrations" about searching and reading Apple Mail messages on disk (~/Library/Mail/V10/ .emlx files, grep patterns, and Python MIME decoding). The operation was refused because the skill is not curator-managed (created_by=None); user-owned skills cannot be autonomously curated. The user must explicitly adopt the skill before curation writes are permitted.

## Facts
- Skill name: macos-integrations
- Attempted action: write_file (Apple Mail on-disk search/read documentation)
- Error: skill is not curator-managed (created_by=None)
- User-owned skills are off-limits to autonomous curation
- Suggested remediation: run `hermes curator adopt macos-integrations` to opt the skill in
- Content concerned searching ~/Library/Mail/V10/ .emlx files with grep and Python MIME parsing

## Concepts
- skill curation
- autonomous curation refusal
- Apple Mail
- .emlx parsing
- ~/Library/Mail/V10

_Importance: 3 · Confidence: 1_
