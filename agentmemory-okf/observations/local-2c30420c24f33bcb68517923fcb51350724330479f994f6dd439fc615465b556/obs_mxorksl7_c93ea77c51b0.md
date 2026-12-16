---
type: CommandRun
title: Deploy and verify mock API and web server
description: Remote deployment via SCP/SSH to test auth router
resource: agentmemory://observation/obs_mxorksl7_c93ea77c51b0
tags: ["mock api", "php built-in web server", "remote deployment", "integration testing", "commandrun"]
timestamp: 2026-12-15T13:55:35.227563+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 5
confidence: 1
---
# Summary

The agent deployed a PHP-based router and a mock API to a remote server to verify authentication flows. The test successfully retrieved a security token from the API and confirmed the web server is responding correctly.

## Facts
- Copied /tmp/cc-reset-test.aT5xlW/auth/router.php to remote host 10.1.2.1
- Started a mock API on port 8098 using php -S
- Started a web server on port 8099 using php -S with CC_RESET_API_BASE pointing to the mock API
- API endpoint /auth/test-last-mail returned a valid JSON token
- Web page /admin/login.php returned HTTP 200

## Concepts
- mock api
- php built-in web server
- remote deployment
- integration testing

## Files
- `/tmp/cc-reset-test.aT5xlW/auth/router.php`
- `/tmp/cc-reset-test/auth/router.php`
- `/tmp/cc-mock-api.log`
- `/tmp/cc-reset-test-server.log`

_Importance: 5 · Confidence: 1_
