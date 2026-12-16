---
type: file_edit
title: Update mail header stripping logic
description: Improving RFC-5322 compliance in mail-lib.php
resource: agentmemory://observation/obs_mxosghbl_03de39545773
tags: ["RFC-5322", "PHP mail()", "email header stripping", "SMTP compliance", "file_edit"]
timestamp: 2026-12-15T14:20:13.617423+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

The function cc_mail_headers_for_mail was updated to filter out 'Subject:' headers in addition to 'To:' headers. This ensures that when using PHP's mail() function, duplicate headers are not sent, preventing email rejection by strict SMTP servers.

## Facts
- Modified cc_mail_headers_for_mail function to strip both 'To:' and 'Subject:' headers.
- PHP's mail() function automatically provides these headers.
- Preventing duplicate headers avoids non-RFC-5322 compliance which causes rejection by providers like Google.

## Concepts
- RFC-5322
- PHP mail()
- email header stripping
- SMTP compliance

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_3060a0ca/mail-lib.php`

_Importance: 5 · Confidence: 1_
