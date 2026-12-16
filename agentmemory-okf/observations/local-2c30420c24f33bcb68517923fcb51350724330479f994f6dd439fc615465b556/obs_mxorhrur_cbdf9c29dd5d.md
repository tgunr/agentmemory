---
type: CommandRun
title: Reset and test local PHP server via SSH
description: Remote command execution to restart router.php and verify endpoints
resource: agentmemory://observation/obs_mxorhrur_cbdf9c29dd5d
tags: ["PHP built-in web server", "remote command execution", "process management", "integration testing", "commandrun"]
timestamp: 2026-12-15T13:53:14.307618+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 4
confidence: 1
---
# Summary

The command killed an existing process on port 8099, restarted the PHP router server, and verified the connectivity and status of the auth and admin endpoints. This appears to be a reset/sanity check for the cc-reset-test environment.

## Facts
- Target IP: 10.1.2.1
- Port 8099 was identified with existing PID 2727609
- PHP built-in server started in /tmp/cc-reset-test with CC_RESET_API_BASE=http://127.0.0.1:8099
- /auth/test-last-mail returned {"token":null}
- /admin/login.php returned HTTP 200

## Concepts
- PHP built-in web server
- remote command execution
- process management
- integration testing

## Files
- `/tmp/cc-reset-test/router.php`
- `/tmp/cc-reset-test-server.log`

_Importance: 4 · Confidence: 1_
