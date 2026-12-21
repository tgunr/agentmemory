---
type: CommandRun
title: Inspected email envelope JSON with jq
description: Ran jq against /tmp/h_a.json to list keys and print first envelope
resource: agentmemory://observation/obs_mxws1ljt_f7db89aa1d5d
tags: ["jq JSON parsing", "email envelope inspection", "Shopify email", "commandrun"]
timestamp: 2026-12-21T04:30:48.665062+00:00
source: agentmemory
session_id: local-19aeea2a780e5b9b4d4950e858a2c9d0e14bec6b44ec4cc1ce3e3312747d8de1
importance: 3
confidence: 1
---
# Summary

A terminal command inspected h_a.json in /tmp using jq, confirming the file contains an "envelopes" array. The first envelope is an email message from ACME DOLL via Shopify to davec@mac.com with a holiday-themed subject line dated 2026-12-20.

## Facts
- Command: cd /tmp; jq 'keys' h_a.json; jq '.envelopes[0]' h_a.json
- JSON top-level keys: ["envelopes"]
- First envelope id: 369797
- Subject: "Less than a week to go🎄Plus a Free Gift🎁"
- From: ACME DOLL <store+97427718427@m.shopifyemail.com>
- To: davec@mac.com
- Date: 2026-12-20T15:33:52Z, size: 119513 bytes
- Exit code: 0, status ok, no error

## Concepts
- jq JSON parsing
- email envelope inspection
- Shopify email

## Files
- `/tmp/h_a.json`

_Importance: 3 · Confidence: 1_
