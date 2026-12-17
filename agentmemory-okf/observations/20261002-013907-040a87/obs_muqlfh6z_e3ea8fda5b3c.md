---
type: discovery
title: Discovery of Hermes Application Support Files
description: Searching for project and session mapping files
resource: agentmemory://observation/obs_muqlfh6z_e3ea8fda5b3c
tags: ["application support directory", "file system crawling", "session management", "discovery"]
timestamp: 2026-10-02T06:39:54.825270+00:00
source: agentmemory
session_id: 20261002_013907_040a87
importance: 5
confidence: 1
---
# Summary

The agent executed a Python script to crawl the Hermes application support directory for files related to projects, chats, or sessions. This was performed to locate where the desktop application stores its project-to-session mappings.

## Facts
- Hermes application data is stored in ~/Library/Application Support/Hermes
- Identified project-dir.json as a potential mapping file
- Identified connections.json and connection.json as relevant session/connection files
- Identified zoom-state.json and window-state.json as UI state files

## Concepts
- application support directory
- file system crawling
- session management

## Files
- `~/Library/Application Support/Hermes/project-dir.json`
- `~/Library/Application Support/Hermes/connections.json`
- `~/Library/Application Support/Hermes/connection.json`

_Importance: 5 · Confidence: 1_
