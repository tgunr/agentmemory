---
type: file_write
title: Write malformed XML test fixture
description: Created test fixture for XML parsing error handling
resource: agentmemory://observation/obs_mxw23x1p_a5cadcffe9c4
tags: ["XML test fixture", "malformed XML", "RSS feed", "test data", "file_write"]
timestamp: 2026-12-20T16:24:46.861855+00:00
source: agentmemory
session_id: local-21cd3f68ed6700e60c648f8421b5d843f1e4f6f72dbb1c19bb0b9b1bc24adc87
importance: 5
confidence: 1
---
# Summary

A write_file operation created a deliberately malformed XML RSS fixture in the tests directory. The XML contains an unescaped ampersand in the channel title and an unclosed item element, making it invalid XML suitable for testing parser error handling and recovery.

## Facts
- Wrote 201 bytes to /home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/fixtures/malformed.xml
- Content is an RSS 2.0 feed with malformed XML: unescaped & in title and unclosed <item> tag
- Task ID: 3eee67bf-4fc3-4fe1-ae29-a918ecec4ac1, Tool call ID: call_5b02e85a30b22ef65f7af134
- Directories created automatically, file verified after write, lint skipped (no linter for .xml)

## Concepts
- XML test fixture
- malformed XML
- RSS feed
- test data

## Files
- `/home/davec/.hermes/kanban/workspaces/t_a432cdc0/tests/fixtures/malformed.xml`

_Importance: 5 · Confidence: 1_
