---
type: Fact
title: # Send admin reset email with link to set a new password

source: hermes
session
description: # Send admin reset email with link to set a new password

source: hermes
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
resource: hermes://session/local-2588e74203b
resource: agentmemory://memory/mem_mxpyl0gl_df47dd34932d
tags: ["okf", "okf-hermes", "hermes", "/Users/davec/.hermes/kanban/workspaces/t_3060a0ca"]
timestamp: 2026-12-16T09:59:27.614Z
source: agentmemory
strength: 7
---
# Content

# Send admin reset email with link to set a new password

source: hermes
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
resource: hermes://session/local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5

# Conversation

- **Session ID:** `local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5`
- **Source:** kanban
- **Model:** subquadratic/subq-savant-1.4
- **Started:** 2026-12-15T13:56:30Z
- **Ended:** 2026-12-15T14:30:59Z
- **Messages:** 157
- **CWD:** `/Users/davec/.hermes/kanban/workspaces/t_3060a0ca`
- **Tokens:** 269937 in / 61775 out

---

### 👤 User — 2026-12-15T13:56:47Z

# Kanban task t_3060a0ca: Send admin reset email with link to set a new password

Assignee: default
Status:   running
Workspace: scratch @ /Users/davec/.hermes/kanban/workspaces/t_3060a0ca

## Body
Goal: deliver the password reset email to the admin inbox.
Approach: create a reusable email template with subject 'Reset your Carlton TC password', a plain-text and an HTML body, the reset link built from the configured public base URL plus /reset-password?token=..., and an expiry note. Wire it to the SMTP or provider settings already used by the project (environment variables, do not hardcode credentials). Recipient is the account email; for the built-in admin that is admin@carltontc.com (the ticket says .con, use .com).
Acceptance criteria: a sending failure does not leak account existence to the caller and is logged; the link uses the configured base URL, not localhost, in production; no token appears in server logs; a local mail catcher shows a working link during development; the template renders correctly in plain text and HTML.

## Parent task results
_Handoffs from upstream tasks, captured when each parent completed (see age below). These are point-in-time snapshots, not live state — if a result drives your current work and it's not recent, re-verify against the source before acting on it as current._
### t_895d5f81 (completed 3m ago)
Implemented and deployed the password reset API on the Carlton Crafted admin login: POST /auth/forgot-password (generic 200 for known/unknown emails, per-IP and per-email throttling, reset email) and POST /auth/reset-password (hash+expiry verification, existing 12-char password policy, single-use token that kills all other tokens for the user, admin session revocation). Tokens are 32 CSPRNG bytes and only their SHA-256 hash is stored outside the webroot; nothing logs the token. 23/23 tests pass on pve and live endpoint behaviour was verified with curl.
_metadata_: `{"changed_files": ["/alpha/sites/cc/auth/auth-lib.php (new)", "/alpha/sites/cc/auth/forgot-password.php (new)", "/alpha/sites/cc/auth/reset-password.php (new)", "/alpha/sites/cc/auth/.htaccess (new)", "/alpha/sites/cc/auth/auth.test.php (new)", "/alpha/sites/cc/admin/admin-lib.php (added cc_admin_revoke_sessions)", "/alpha/sites/cc-admin/README.md (API docs)"], "decisions": ["Endpoints implemented as PHP 8.4 in /auth/ matching the existing admin PHP stack; JSON-in/JSON-out with form and field aliases", "Token store is a JSON file outside the webroot (/alpha/sites/cc-admin/reset-tokens.json); only sha256 hashes persisted", "TTL 30 min default, clamped 30-60 min", "Password policy reuses /admin/password.php rules (12+ chars, confirmation, differs from current)", "Session revocation added to admin-lib.php as cc_admin_revoke_sessions()", "Throttle keys use submitted values only so 429 never leaks account existence", "Account email admin@carltontc.com (ticket typo .con corrected), overridable via CC_ADMIN_EMAIL / config email key"], "deployed": "pve root@10.1.2.1; files owned www-data:www-data, php -l clean", "notes": ["Postfix on pve is the mailer; earlier bounce to iCloud was Spamhaus PBL - delivery to admin@carltontc.com is unverified until the email card", "Real /auth/reset-password page path defaults to /admin/reset-password.php (CC_RESET_PAGE_PATH) - the UI card owns the page"], "tests_run": "php /alpha/sites/cc/auth/auth.test.php -> 23 passed, 0 failed (valid, expired, reused, unknown email, weak password, mismatch, token invalidation, no plaintext token in store/audit, per-IP and per-email throttle). Live curl on https://carltoncrafted.c
