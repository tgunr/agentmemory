---
type: Search
title: HomeBox GitHub features and release notes
description: Search result for sysadminsmedia/homebox features and supported capabilities
resource: agentmemory://observation/obs_muq30mez_a0a930d4c1a4
tags: ["HomeBox inventory management", "self-hosted home inventory", "Go backend", "SQLite", "embedded Web UI", "custom fields", "entity merge", "password reset", "search"]
timestamp: 2026-10-01T22:04:28.664908+00:00
source: agentmemory
session_id: 20261001_170117_bb89aa
importance: 3
confidence: 1
---
# Summary

A web search returned the HomeBox GitHub repository and release page, showing it is a Go-based self-hosted home inventory system using SQLite and an embedded UI. The v0.26.0 notes describe a significant entity merge plus password-reset and experimental export/import changes.

## Facts
- Repository URL: https://github.com/sysadminsmedia/homebox; releases page: https://github.com/sysadminsmedia/homebox/releases.
- Repository sysadminsmedia/homebox is described as a continuation of HomeBox, an inventory and organization system built for home users.
- GitHub metadata: 7,109 stars, 540 forks, default branch main, created 2024-06-17, 2,387 commits.
- HomeBox is written in Go, aims for simplicity and expandability, and has idle memory usage under 50MB for the whole container.
- Deployment uses SQLite and an embedded Web UI, making it portable and easy to back up.
- Key features include organizing items into categories, locations, and tags; custom fields; powerful search; image uploads; document and warranty tracking; purchase and maintenance tracking; and responsive design for desktops, tablets, and smartphones.
- Release v0.26.0 merges items and locations under a single underlying entity structure to share custom fields, attachments, entity types, and templates, with significant database rework.
- v0.26.0 adds password resets: SMTP environment variables enable front-end password reset; otherwise the homebox reset-password --email=<email> command outputs a random new password that can be changed in the UI.
- v0.26.0 also includes better Export/Import (Experimental), using the entity merge to export an entire collection's inventory; source details were truncated.

## Concepts
- HomeBox inventory management
- self-hosted home inventory
- Go backend
- SQLite
- embedded Web UI
- custom fields
- entity merge
- password reset
- export/import

_Importance: 3 · Confidence: 1_
