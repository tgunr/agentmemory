---
type: CommandRun
title: DNS DMARC Record Audit
description: Verifying DMARC TXT records across multiple domains
resource: agentmemory://observation/obs_mw22fl3e_c97d15dc0539
tags: ["DMARC", "DNS TXT records", "dig command", "email security policy", "commandrun"]
timestamp: 2026-11-04T12:01:03.619872+00:00
source: agentmemory
session_id: local-1da1cb48b02fa4aab69e76c22567805e283b8bc6bf698a759d52f26f30edc976
importance: 3
confidence: 1
---
# Summary

A shell loop was used to query DMARC TXT records via dig for a list of specific domains. This was done to verify the current DMARC policy (p=none) and reporting addresses (rua) across different DNS resolvers.

## Facts
- Domains audited: polymicro.net, carltontc.com, carltontechconsulting.com, carltoncrafted.com, calrtoncrafted.org, carltoncreation.com, mymultimaker.com
- All domains currently have p=none (monitoring mode) policies
- polymicro.net uses Cloudflare for DMARC reporting
- Other domains use davec@mac.com for DMARC reporting
- Comparison between Cloudflare nameservers and 1.1.1.1 shows consistency in record resolution

## Concepts
- DMARC
- DNS TXT records
- dig command
- email security policy

_Importance: 3 · Confidence: 1_
