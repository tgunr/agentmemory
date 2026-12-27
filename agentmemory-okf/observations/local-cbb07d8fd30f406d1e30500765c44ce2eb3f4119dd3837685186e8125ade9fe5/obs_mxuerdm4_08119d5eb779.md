---
type: file_edit
title: Add confirmation_authority and mint_confirmation functions to checkout.py
description: Patch inserted two new functions before GuardedCheckout class
resource: agentmemory://observation/obs_mxuerdm4_08119d5eb779
tags: ["confirmation token minting", "HMAC key from secret store", "audit log", "file_edit"]
timestamp: 2026-12-19T12:43:24.460558+00:00
source: agentmemory
session_id: local-cbb07d8fd30f406d1e30500765c44ce2eb3f4119dd3837685186e8125ade9fe5
importance: 5
confidence: 1
---
# Summary

A patch added two functions to checkout.py: confirmation_authority builds a token authority from an OS secret store key, and mint_confirmation mints a token for a recently previewed summary hash while recording the action in the audit log. The functions were inserted immediately before the GuardedCheckout class definition. The patch applied successfully and passed lint checks.

## Facts
- Added confirmation_authority(secrets: KeychainSecretStore, config: Config, clock: Callable[[], datetime] = utcnow) -> ConfirmationAuthority function
- Added mint_confirmation(summary_hash: str, *, ledger: Ledger, authority: ConfirmationAuthority, audit: AuditLog) -> str function
- mint_confirmation raises TokenInvalid if ledger.has_recent_preview(summary_hash) is false
- confirmation_authority retrieves SecretName.CONFIRM_HMAC_KEY from secrets.get_required
- mint_confirmation calls authority.mint(summary_hash) and audit.append("order.confirm", ...)
- Functions inserted before class GuardedCheckout in checkout.py
- Patch succeeded with lint status ok

## Concepts
- confirmation token minting
- HMAC key from secret store
- audit log

## Files
- `/home/davec/.hermes/kanban/workspaces/t_f40bd249/amazon-access/src/amazon_access/checkout.py`

_Importance: 5 · Confidence: 1_
