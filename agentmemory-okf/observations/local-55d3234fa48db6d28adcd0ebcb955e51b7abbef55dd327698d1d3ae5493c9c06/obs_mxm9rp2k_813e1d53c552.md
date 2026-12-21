---
type: discovery
title: Cloudflare DNS TXT lookup: Google Workspace DKIM for carltontc.com
description: Retrieved Cloudflare DNS record 824f2a7a37d177d4f93f4ce2258b7928 to verify Workspace DKIM signing setup
resource: agentmemory://observation/obs_mxm9rp2k_813e1d53c552
tags: ["Cloudflare DNS", "DKIM", "TXT record", "email authentication", "Google Workspace", "discovery"]
timestamp: 2026-12-13T20:01:31.820963+00:00
source: agentmemory
session_id: local-55d3234fa48db6d28adcd0ebcb955e51b7abbef55dd327698d1d3ae5493c9c06
importance: 2
confidence: 1
---
# Summary

A Cloudflare DNS lookup fetched the Google Workspace DKIM TXT record for the domain carltontc.com, confirming the DKIM public key is present and correctly published. This verifies outbound email signing configuration for the domain, useful for diagnosing deliverability or authentication issues.

## Facts
- DNS record id 824f2a7a37d177d4f93f4ce2258b7928 in zone id ad3f5e50c4294258b5bb7557c9a3a5a6 is a TXT record named google._domainkey.carltontc.com with comment "Google Workspace DKIM (RSA 2048)".
- Record content is "v=DKIM1;k=rsa;p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEA2GL2B4wc8n9+d8IqBdCFGhD+kciqYhDDyW4GsaiHQu6V1zdd5V4durFfuIoO3rPQqc/Avz+PUQOtvbbfqDSkhf1cwb6f5ng+4TJkhF9EnzDBWB7HpBknZo+hvUheBPm5SO8QW8NCy/a6FqVSfUCGLmrV/lPmFw299AO0nE0jmcEWbuUaJAeQZwr2M554G3A28R07FnhCjAGizq22ierTnAkY5CKf6m+qKoIP3rAhjL39Dya9G5VZxvn38JkvMNqeAOAygT23GOT2ULriLdCuXAJg+gT33Ro/WKkNs6a/Yg2LVwIoPc208ZukL/E64tYnQddN3ywPuncQ2lE1O3JZNwIDAQAB", i.e. a 2048-bit RSA DKIM public key.
- Record is non-proxied (proxiable=false, proxied=false) with TTL 60; created_on and modified_on are both 2026-10-21T13:11:03.388672Z; tags empty.
- Tool call succeeded with success=true, no errors or messages, duration 354 ms.

## Concepts
- Cloudflare DNS
- DKIM
- TXT record
- email authentication
- Google Workspace

_Importance: 2 · Confidence: 1_
