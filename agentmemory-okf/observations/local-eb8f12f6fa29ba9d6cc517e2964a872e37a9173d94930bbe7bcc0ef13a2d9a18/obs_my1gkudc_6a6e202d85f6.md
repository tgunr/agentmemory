---
type: CommandRun
title: Inspected amazon-access virtualenv editable install
description: Terminal check of ~/.venvs/amazon-access site-packages and import location
resource: agentmemory://observation/obs_my1gkudc_6a6e202d85f6
tags: ["editable Python install", "site-packages", "amazon-access", "virtualenv", "commandrun"]
timestamp: 2026-12-24T11:08:42.048313+00:00
source: agentmemory
session_id: local-eb8f12f6fa29ba9d6cc517e2964a872e37a9173d94930bbe7bcc0ef13a2d9a18
importance: 3
confidence: 1
---
# Summary

A terminal command inspected the amazon-access virtualenv and confirmed an editable install pointing to the local source tree. This establishes where the installed package resolves from for subsequent development or debugging.

## Facts
- The ~/.venvs/amazon-access virtualenv site-packages contains __editable__.amazon_access-0.2.0.pth and amazon_access-0.2.0.dist-info.
- Running ~/.venvs/amazon-access/bin/python successfully imported amazon_access and reported its package path as /Users/davec/.hermes/amazon-access-src/amazon-access/src/amazon_access.
- The command was flagged for script execution via -e/-c and auto-approved by a saved 'always' approval.

## Concepts
- editable Python install
- site-packages
- amazon-access
- virtualenv

## Files
- `/Users/davec/.hermes/amazon-access-src/amazon-access/src/amazon_access`
- `/Users/davec/.hermes/amazon-access-src/amazon-access/src`

_Importance: 3 · Confidence: 1_
