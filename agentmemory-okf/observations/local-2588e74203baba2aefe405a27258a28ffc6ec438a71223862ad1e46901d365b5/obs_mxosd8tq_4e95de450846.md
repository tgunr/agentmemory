---
type: file_edit
title: Refactor mail header handling in mail-lib.php
description: Extracting header processing to a dedicated function for PHP mail() compatibility
resource: agentmemory://observation/obs_mxosd8tq_4e95de450846
tags: ["RFC-5322", "PHP mail() function", "Email header manipulation", "SMTP transport", "file_edit"]
timestamp: 2026-12-15T14:17:42.638979+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

The code was refactored to encapsulate the logic for preparing headers for the PHP `mail()` function. This improves code cleanliness and specifically addresses an issue where duplicate 'To:' headers caused email rejection by Google.

## Facts
- Created a new helper function `cc_mail_headers_for_mail` to strip the 'To:' header from raw message strings.
- This prevents non-RFC-5322 compliant messages that cause rejection by Google due to duplicate 'To:' headers.
- The `cc_mail_send` function now uses this helper for its fallback sendmail/postfix path.

## Concepts
- RFC-5322
- PHP mail() function
- Email header manipulation
- SMTP transport

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_3060a0ca/mail-lib.php`

_Importance: 5 · Confidence: 1_
