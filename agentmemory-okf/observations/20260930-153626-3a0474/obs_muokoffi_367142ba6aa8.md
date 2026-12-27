---
type: file_edit
title: Updated CHANGELOG with CSRF and web server bind changes
description: imgtagplus CHANGELOG.md modified via patch tool
resource: agentmemory://observation/obs_muokoffi_367142ba6aa8
tags: ["CHANGELOG update", "CSRF origin validation", "web server bind address (0.0.0.0)", "environment variables IMGTAGPLUS_HOST, IMGTAGPLUS_LOOPBACK", "file_edit"]
timestamp: 2026-09-30T20:43:20.474886+00:00
source: agentmemory
session_id: 20260930_153626_3a0474
importance: 5
confidence: 1
---
# Summary

The CHANGELOG.md was patched to document updated CSRF origin validation rules (accepting loopback and same-origin via Host-header match, rejecting foreign origins with 403) and a new default web server bind address of 0.0.0.0 with environment variable overrides. This records security and network behavior changes for the imgtagplus project.

## Facts
- Path: /Users/davec/Desktop/DXF/imgtagplus/CHANGELOG.md
- CSRF entry changed from "only localhost origins accepted" to "loopback and same-origin (Host-header match) accepted, foreign origins rejected with 403"
- New entry added: Web UI server binds to 0.0.0.0 by default for LAN reachability; IMGTAGPLUS_HOST overrides bind address; IMGTAGPLUS_LOOPBACK=1 restores loopback-only binding
- Patch succeeded; lint skipped (no linter for .md files)
- Warning: file was previously read with offset/limit pagination (partial view)

## Concepts
- CHANGELOG update
- CSRF origin validation
- web server bind address (0.0.0.0)
- environment variables IMGTAGPLUS_HOST, IMGTAGPLUS_LOOPBACK

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/CHANGELOG.md`

_Importance: 5 · Confidence: 1_
