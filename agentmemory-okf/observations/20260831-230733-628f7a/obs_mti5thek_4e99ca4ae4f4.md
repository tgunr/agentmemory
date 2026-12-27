---
type: discovery
title: Inspected projects and light_metadata directories
description: Found 11 project JSON files and 2 metadata files (users, login_history)
resource: agentmemory://observation/obs_mti5thek_4e99ca4ae4f4
tags: ["data exploration", "project metadata", "JSON schema", "discovery"]
timestamp: 2026-09-01T04:21:02.681492+00:00
source: agentmemory
session_id: 20260831_230733_628f7a
importance: 3
confidence: 1
---
# Summary

Explored two data directories to understand their schemas. The projects directory holds small project metadata records, while light_metadata-000 holds a single user record and a login event history. This establishes the source data layout for further processing.

## Facts
- /Users/davec/Downloads/projects contains 11 JSON files, each a project object with keys: uuid, name, description, is_private, is_starter_project, prompt_template, created_at, updated_at, creator, docs
- Project names range 3-11 chars; some have empty descriptions or prompt_templates; sizes ~364-628 bytes
- /Users/davec/Downloads/light_metadata-000 contains users.json (1 user with email_address, full_name, uuid, verified_phone_number) and login_history.json (top-level key login_events, 16,878 bytes)

## Concepts
- data exploration
- project metadata
- JSON schema

## Files
- `/Users/davec/Downloads/projects`
- `/Users/davec/Downloads/light_metadata-000/users.json`
- `/Users/davec/Downloads/light_metadata-000/login_history.json`

_Importance: 3 · Confidence: 1_
