---
type: conversation
title: Reopening a closed Google Cloud billing account
description: How to reopen a closed billing account or handle permanent closure
resource: agentmemory://observation/obs_mxxefms8_0d1a5437cbff
tags: ["Google Cloud Billing", "billing account reopen", "Cloud console Billing Overview", "AI Studio billing", "Google payments profile", "billing.accounts.reopen permission", "pending prepayment deposit", "Free Trial upgrade to paid", "conversation"]
timestamp: 2026-12-21T14:57:35Z
source: agentmemory
session_id: hermes-cfeb6275cc6443610bda3ba0f8ed11d6b069b2328a1c5d9736715188f6c56468
importance: 3
confidence: 1
---
# Summary

The user asked how to reopen a closed Google Cloud billing account. The answer separates a normal reopen workflow for self-closed or non-payment closures from the permanent-closure case involving a closed or deleted payments profile, and explains creating a new account and moving the Gemini key project billing. This matters because a closed billing account may not be reopenable, so the linked payments profile and prepayment status must be checked first.

## Facts
- The stated goal is to continue using linked projects after the billing account is closed.
- The banner comes from the Cloud console Billing Overview account-management flow, not AI Studio.
- If the account was closed by the user or for non-payment, open https://console.cloud.google.com/billing, go to Billing then Manage billing accounts, remove the Status: Active filter to show Closed accounts, click the closed account, and click Reopen billing account.
- A greyed-out Reopen button can be due to missing billing.accounts.reopen permission (Billing Account Administrator on that billing account), a suspended or closed linked Google payments profile that must be fixed on the Payment overview tab, or a pending prepayment where the button stays disabled until the deposit settles and the account reactivates automatically; a $0.00 balance alone does not block reopening.
- An expired Free Trial account must be upgraded to a paid account before reopening.
- A self-serve billing account tied to a closed or deleted payments profile is permanently closed and cannot be reopened even if the profile is recovered.
- If permanently closed, create a new Cloud Billing account at https://console.cloud.google.com/billing via Create account, or in AI Studio at https://aistudio.google.com/projects via Set up billing on the project that owns the Gemini key.
- Move the Gemini key project to the new billing account using Project then Billing then Change billing account.
- Add Prepay balance where Gemini draws from at https://aistudio.google.com/billing under Credit balance then Buy credits; the minimum is about $5, but the supplied answer is truncated after 'buying in the' so remaining purchase steps are incomplete.
- Documentation: https://cloud.google.com/billing/docs/how-to/close-or-reopen-billing-account

## Concepts
- Google Cloud Billing
- billing account reopen
- Cloud console Billing Overview
- AI Studio billing
- Google payments profile
- billing.accounts.reopen permission
- pending prepayment deposit
- Free Trial upgrade to paid
- Gemini key project billing
- Prepay credit balance

_Importance: 3 · Confidence: 1_
