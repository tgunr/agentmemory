---
type: CommandRun
title: Inspect auth-lib.php and .htaccess via SSH
description: Remote inspection of authentication logic and environment configuration
resource: agentmemory://observation/obs_mxosxq5y_6570ae0fba5c
tags: ["PHP authentication", "Environment variables", "Password reset flow", "Apache configuration", "SSH remote command execution", "commandrun"]
timestamp: 2026-12-15T14:33:38.230271+00:00
source: agentmemory
session_id: local-adb07e72de14bbbc9458907c42322e5d27f40336eedbe8512cdc8fec563b352f
importance: 5
confidence: 1
---
# Summary

The user executed a remote SSH command to read specific lines of the authentication library and the site's .htaccess file. This was done to understand how the public base URL is determined and how password reset links are constructed.

## Facts
- cc_auth_public_base_url() determines the site URL using CC_PUBLIC_BASE_URL env var, HTTP_HOST, or defaults to carltoncrafted.com
- cc_auth_reset_link($token) constructs a password reset URL using the public base URL and a configurable path
- .htaccess defines CC_PUBLIC_BASE_URL as https://carltoncrafted.com via SetEnv
- The auth system uses cc_mail_reset_template and supports a CC_AUTH_MAIL_HOOK for testing

## Concepts
- PHP authentication
- Environment variables
- Password reset flow
- Apache configuration
- SSH remote command execution

## Files
- `/alpha/sites/cc/auth/auth-lib.php`
- `/alpha/sites/cc/.htaccess`

_Importance: 5 · Confidence: 1_
