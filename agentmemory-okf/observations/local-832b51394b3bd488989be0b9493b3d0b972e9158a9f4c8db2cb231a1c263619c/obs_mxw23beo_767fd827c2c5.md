---
type: file_write
title: Wrote classify_user.txt prompt template
description: Created LLM classification prompt in opportunity_scanner workspace
resource: agentmemory://observation/obs_mxw23beo_767fd827c2c5
tags: ["prompt template", "LLM classification", "kanban workspace", "file_write"]
timestamp: 2026-12-20T16:24:18.816754+00:00
source: agentmemory
session_id: local-832b51394b3bd488989be0b9493b3d0b972e9158a9f4c8db2cb231a1c263619c
importance: 3
confidence: 1
---
# Summary

A prompt template was written to the opportunity_scanner kanban workspace under prompts/v1/. The template instructs an LLM to classify items based on source, title, URL, posted date, and body text, returning only a JSON object. The write succeeded with directory creation and verification.

## Facts
- Tool: write_file, duration: 163ms, status: ok
- Path: /home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/prompts/v1/classify_user.txt
- Bytes written: 171, dirs_created: true, verified: true
- Task ID: a6e7c928-02a0-49ff-99ff-3c796c031d9d
- Content: JSON classification prompt template with source/title/url/created/text placeholders

## Concepts
- prompt template
- LLM classification
- kanban workspace

## Files
- `/home/davec/.hermes/kanban/workspaces/t_2f9f127b/opportunity_scanner/prompts/v1/classify_user.txt`

_Importance: 3 · Confidence: 1_
