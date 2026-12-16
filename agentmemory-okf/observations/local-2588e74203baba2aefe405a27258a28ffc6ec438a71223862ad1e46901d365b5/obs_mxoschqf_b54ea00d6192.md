---
type: file_edit
title: Fix duplicate To: headers in mail() fallback
description: Patching mail-lib.php to comply with RFC-5322
resource: agentmemory://observation/obs_mxoschqf_b54ea00d6192
tags: ["RFC-5322", "PHP mail() function", "SMTP header manipulation", "Email compliance", "file_edit"]
timestamp: 2026-12-15T14:17:07.527807+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 6
confidence: 1
---
# Summary

The code was modified to prevent duplicate 'To:' headers when using the server's sendmail/postfix fallback. This ensures email compatibility with strict SMTP receivers like Gmail by filtering out existing To: headers from the raw input.

## Facts
- The PHP mail() function automatically adds a 'To:' header.
- Passing a manual 'To:' header causes non-compliance with RFC-5322, leading to rejections by providers like Google.
- Implemented array_filter to strip 'To:' lines from the headers string before passing to mail().

## Concepts
- RFC-5322
- PHP mail() function
- SMTP header manipulation
- Email compliance

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_3060a0ca/mail-lib.php`

_Importance: 6 · Confidence: 1_
