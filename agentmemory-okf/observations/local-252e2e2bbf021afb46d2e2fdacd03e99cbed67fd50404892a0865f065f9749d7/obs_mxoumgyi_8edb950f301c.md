---
type: FileRead
title: Read README.md via SSH
description: Extracting configuration and testing documentation for cc-admin
resource: agentmemory://observation/obs_mxoumgyi_8edb950f301c
tags: ["SMTP configuration", "DMARC policy", "Environment variables", "Security sandboxing", "PHP unit testing", "fileread"]
timestamp: 2026-12-15T15:20:52.314932+00:00
source: agentmemory
session_id: local-252e2e2bbf021afb46d2e2fdacd03e99cbed67fd50404892a0865f065f9749d7
importance: 4
confidence: 1
---
# Summary

The user executed a remote sed command via SSH to read a specific range of lines from the cc-admin README.md. The file provides critical details on authentication security, mailer environment variables, and the existing test suite for the authentication and mailing layers.

## Facts
- Admin account username is `admin`, configured in `config.php`
- Sensitive data (tokens/audit/throttle) is stored in `/alpha/sites/cc-admin/` outside the webroot
- Mail configuration uses environment variables like `CC_SMTP_HOST`, `CC_MAIL_FROM`, and `CC_PUBLIC_BASE_URL`
- Production mail delivery requires an authorized SMTP relay due to Spamhaus PBL and DMARC `p=quarantine` policies
- Tests are located in `/alpha/sites/cc/auth/auth.test.php` and `mail.test.php`

## Concepts
- SMTP configuration
- DMARC policy
- Environment variables
- Security sandboxing
- PHP unit testing

## Files
- `/alpha/sites/cc-admin/README.md`
- `/alpha/sites/cc/auth/auth.test.php`
- `/alpha/sites/cc/auth/mail.test.php`

_Importance: 4 · Confidence: 1_
