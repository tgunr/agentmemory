---
type: file_edit
title: Update .htaccess.auth security rules
description: Expanding access restrictions to include mail-lib.php
resource: agentmemory://observation/obs_mxos2f6u_e0529c03eeb1
tags: ["Apache .htaccess", "FilesMatch directive", "Regex security patterns", "Access control", "file_edit"]
timestamp: 2026-12-15T14:09:17.670491+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

The security configuration in .htaccess.auth was patched to extend access restrictions from only auth-lib.php to include mail-lib.php. This ensures that both core support files are protected from direct HTTP requests.

## Facts
- Added mail-lib.php to the list of files denied direct web access
- Updated FilesMatch regex to: ^(auth-lib|mail-lib)\.php$|\.test\.php$
- Updated comments to reflect the addition of mail-lib.php

## Concepts
- Apache .htaccess
- FilesMatch directive
- Regex security patterns
- Access control

## Files
- `/Users/davec/.hermes/kanban/workspaces/t_3060a0ca/.htaccess.auth`

_Importance: 5 · Confidence: 1_
