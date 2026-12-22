---
type: CommandRun
title: Email domain filter scan via Python script
description: Scanned icloud/gmail recent envelopes for candidate sender domains
resource: agentmemory://observation/obs_mxw2cnog_0ef8fe293c25
tags: ["email envelope filtering", "JSON mail scanning", "sender domain allowlist", "/tmp/icloud_recent.json", "/tmp/gmail_recent.json", "commandrun"]
timestamp: 2026-12-20T16:31:34.624357+00:00
source: agentmemory
session_id: local-d932e1b7811b9741257df1a3cfbba2376f8747fd4c08f4f148399723de983e21
importance: 4
confidence: 1
---
# Summary

A Python one-liner scanned /tmp/icloud_recent.json and /tmp/gmail_recent.json email envelopes, filtering for messages from a hardcoded list of candidate domains covering registrars, government, financial, cloud, and AI services. It printed matching icloud messages including GoDaddy domain expiry notices, Apple subscription/Find My alerts, Cloudflare certificate activity for polymicro.net, a VA appointment, and various service notifications; the gmail results were truncated in the output.

## Facts
- Ran python3 from /tmp reading /tmp/icloud_recent.json and /tmp/gmail_recent.json
- Filtered envelopes whose sender email contained any of: godaddy, voip.ms, citi.com, ssa.gov, rbwm.gov.uk, filefinity, va.gov, shopify.com, square.com, usaa.com, transunion, har.com, diyroadcasesstore, x.ai, q4inc, turnkeylinux, atlassian, dwave, perplexity, typesafe, apple.com, costco, postman.com, softorino, recime, spacexsi, starlink.com, klarna, cloudflare, openrouter
- Status ok, duration 250ms, task id cron:4146a8cc1cca:6dada757107143288c5107f2c14948ee
- icloud matches included Costco privacy rights, GoDaddy domain renewal/expiry notices, Apple Find My and subscription renewals, Cloudflare cert activity for polymicro.net, Perplexity ToS update, ReciMe, VA appointment Jan 19 2027, TurnKey 19.1 release, USAA DriveSafe, Filefinity/Onefinity CNC, x.ai Grok login, Citi TSC card, SSA lookup, TransUnion reset, Klarna Apple Upgrade lease, OpenRouter welcome, Apple Store order, Postman issue
- gmail portion of output was truncated

## Concepts
- email envelope filtering
- JSON mail scanning
- sender domain allowlist
- /tmp/icloud_recent.json
- /tmp/gmail_recent.json

## Files
- `/tmp/icloud_recent.json`
- `/tmp/gmail_recent.json`

_Importance: 4 · Confidence: 1_
