---
type: file_write
title: Create PHP test router
description: Routing logic for PHP built-in server testing
resource: agentmemory://observation/obs_mxorgvjr_545da4c907f5
tags: ["PHP routing", "built-in web server", "request URI parsing", "file_write"]
timestamp: 2026-12-15T13:52:32.439218+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 4
confidence: 1
---
# Summary

A custom PHP router was written to a temporary file to facilitate testing the built-in PHP server. It handles specific URL patterns for authentication and password reset flows, mimicking a web server environment.

## Facts
- Path /auth/* routes to auth/index.php
- Path /reset-password/ routes to reset-password/index.php
- Fallback logic serves static files or directory index.php

## Concepts
- PHP routing
- built-in web server
- request URI parsing

## Files
- `/tmp/cc-reset-test.aT5xlW/router.php`

_Importance: 4 · Confidence: 1_
