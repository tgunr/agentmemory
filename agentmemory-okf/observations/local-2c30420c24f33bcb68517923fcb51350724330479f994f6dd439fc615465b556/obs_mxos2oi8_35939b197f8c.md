---
type: Error
title: Failed sed command on e2e.sh
description: Attempted mass substitution in end-to-end test script
resource: agentmemory://observation/obs_mxos2oi8_35939b197f8c
tags: ["sed syntax error", "e2e testing", "regex substitution", "curl command refactoring", "error"]
timestamp: 2026-12-15T14:09:29.744833+00:00
source: agentmemory
session_id: local-2c30420c24f33bcb68517923fcb51350724330479f994f6dd439fc615465b556
importance: 4
confidence: 1
---
# Summary

An attempt to refactor the `e2e.sh` test script using a complex `sed` command failed due to syntax errors in the sed expression or improper handling of the filename. This prevented the removal of token-based password reset URLs in the test suite.

## Facts
- The command attempted to use `sed -i` to remove `token` query parameters from multiple `curl` requests in `e2e.sh`
- The `sed` command failed with error: `sed: 1: "e2e.sh\n": invalid command code e`
- Target file: `/tmp/cc-reset-test.aT5xlW/e2e.sh`
- The failed command aimed to change `reset-password/?token=$TOKEN` to `reset-password/`

## Concepts
- sed syntax error
- e2e testing
- regex substitution
- curl command refactoring

## Files
- `/tmp/cc-reset-test.aT5xlW/e2e.sh`

_Importance: 4 · Confidence: 1_
