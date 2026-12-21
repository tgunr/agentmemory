---
type: FileRead
title: Read CSRF origin middleware tests in test_server_origin.py
description: 60-line pytest file covering Origin-header CSRF checks on imgtagplus/server.py
resource: agentmemory://observation/obs_muuxnuxl_dfc3c61b68c4
tags: ["CSRF origin middleware / Origin 头校验", "FastAPI TestClient", "pytest monkeypatch", "same-origin policy", "rate limit bypass in tests", "403 Forbidden", "fileread"]
timestamp: 2026-10-05T07:33:25.973667+00:00
source: agentmemory
session_id: 20261005_021022_78c10e
importance: 3
confidence: 1
---
# Summary

This test file verifies the CSRF origin middleware in imgtagplus/server.py. It distinguishes middleware rejection (403 with "Forbidden: cross-origin request") from downstream sandbox path-validation failures (400 or 403 without that message), using a nonexistent input path so both paths return 403 codes but are distinguishable by body text. The suite covers loopback origins, same-host LAN origins, foreign origins, and missing Origin headers, and bypasses rate limiting via monkeypatch on _check_rate_limit.

## Facts
- File: /Users/davec/Desktop/DXF/imgtagplus/tests/test_server_origin.py (60 lines, 2165 bytes)
- Imports imgtagplus.server as server and uses fastapi.testclient.TestClient
- Fixture `client` monkeypatches server._check_rate_limit to return True so tests don't drain the shared per-IP rate-limit budget
- test_origin_loopback_accepted: POST /api/tag with Origin http://localhost:5000; asserts status in (400, 403) and that "Forbidden: cross-origin request" is NOT in response text
- test_origin_same_host_header_accepted: TestClient base_url http://192.168.1.50:5000 with matching Origin http://192.168.1.50:5000 passes the CSRF check (LAN address same-origin case)
- test_origin_foreign_rejected: Origin http://evil.example.com against base_url http://192.168.1.50:5000 returns 403 with "Forbidden: cross-origin request" body
- test_no_origin_header_passes_through: no Origin header must not be blocked; request reaches the sandbox path validation
- All tests POST JSON {"input": "/definitely/not/a/real/path"}; 400/403 from sandbox path validation serves as proof the origin check passed
- CSRF rejection message is exactly "Forbidden: cross-origin request"

## Concepts
- CSRF origin middleware / Origin 头校验
- FastAPI TestClient
- pytest monkeypatch
- same-origin policy
- rate limit bypass in tests
- 403 Forbidden

## Files
- `/Users/davec/Desktop/DXF/imgtagplus/tests/test_server_origin.py`
- `/Users/davec/Desktop/DXF/imgtagplus/imgtagplus/server.py`

_Importance: 3 · Confidence: 1_
