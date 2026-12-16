---
type: discovery
title: Verification of email reset template and mail transport
description: Reviewing self-test script for Carlton TC auth system
resource: agentmemory://observation/obs_mxos4qgj_adc8645b3f08
tags: ["PHP CLI testing", "Email template validation", "Sandboxed testing", "XSS prevention", "HTML entity escaping", "discovery"]
timestamp: 2026-12-15T14:11:05.587921+00:00
source: agentmemory
session_id: local-2588e74203baba2aefe405a27258a28ffc6ec438a71223862ad1e46901d365b5
importance: 5
confidence: 1
---
# Summary

The user provided a PHP self-test script designed to validate the email reset functionality without sending real emails. This script tests the template's correctness, security (preventing XSS via link validation), and proper encoding of URL parameters.

## Facts
- The script /alpha/sites/cc/auth/mail.test.php is a CLI-only self-test for email reset templates.
- It uses a sandboxed environment with a temporary data directory and a custom config file.
- Tests validate subject lines, plain text body content, HTML document structure, and link escaping (e.g., & to &amp;).
- The template includes logic for expiry notes with absolute local time and site timezone (CST/CDT).
- Security checks ensure non-http(s) links (like javascript:) are rejected via InvalidArgumentException.

## Concepts
- PHP CLI testing
- Email template validation
- Sandboxed testing
- XSS prevention
- HTML entity escaping

## Files
- `/alpha/sites/cc/auth/mail.test.php`
- `/alpha/sites/cc/auth/auth-lib.php`

_Importance: 5 · Confidence: 1_
