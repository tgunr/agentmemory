---
type: CommandRun
title: Remote file discovery via SSH
description: Scanning /alpha/sites/cc for PHP and HTML files with specific markers
resource: agentmemory://observation/obs_mxnusga4_fe0698d00b68
tags: ["RapidWeaver", "remote file discovery", "codebase classification", "SSH command execution", "commandrun"]
timestamp: 2026-12-14T22:37:45.196974+00:00
source: agentmemory
session_id: local-1f72ab3b1e4caac267c2daf901f547ff313b76580d5590707eefa90ddb5ed823
importance: 5
confidence: 1
---
# Summary

The agent performed a remote scan of a web directory to differentiate between RapidWeaver-generated files and hand-coded files. This helps categorize the codebase for future editing or migration tasks.

## Facts
- Command executed via SSH on host 10.1.2.1
- Scanned files in /alpha/sites/cc for patterns: 'rw_common', 'stacks_in_', or 'RapidWeaver'
- Identified files as either 'RW' (RapidWeaver related) or 'HAND' (hand-coded)
- Found several RapidWeaver files including index.php, contact.php, and geometric.php

## Concepts
- RapidWeaver
- remote file discovery
- codebase classification
- SSH command execution

## Files
- `/alpha/sites/cc/designs/index.php`
- `/alpha/sites/cc/index.php`
- `/alpha/sites/cc/oauth/callback.php`
- `/alpha/sites/cc/oauth/test_token.php`
- `/alpha/sites/cc/pages/aboutus.html`
- `/alpha/sites/cc/pages/coming-soon.html`
- `/alpha/sites/cc/pages/contact_files/stacks_in_1155_fdy-form.php`
- `/alpha/sites/cc/pages/contact.php`
- `/alpha/sites/cc/signs/signs.html`
- `/alpha/sites/cc/test.php`
- `/alpha/sites/cc/test_php.php`
- `/alpha/sites/cc/wall/wall/geometric.html`
- `/alpha/sites/cc/wall/wall/geometric.php`
- `/alpha/sites/cc/wall/wall.html`

_Importance: 5 · Confidence: 1_
