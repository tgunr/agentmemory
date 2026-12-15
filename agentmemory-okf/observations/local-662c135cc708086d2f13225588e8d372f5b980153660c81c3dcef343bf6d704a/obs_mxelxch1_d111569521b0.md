---
type: Search
title: Search for Amazon Business Account Name Change
description: Researching procedures to update AWS/Amazon business account names
resource: agentmemory://observation/obs_mxelxch1_d111569521b0
tags: ["AWS Account Management", "IAM permissions", "AWS Organizations", "AWS CLI", "account:PutAccountName", "search"]
timestamp: 2026-12-08T11:19:41.413396+00:00
source: agentmemory
session_id: local-662c135cc708086d2f13225588e8d372f5b980153660c81c3dcef343bf6d704a
importance: 3
confidence: 1
---
# Summary

The user searched for how to change a business account name. The search results provided detailed instructions for both standalone AWS accounts and accounts within an AWS Organization, including required IAM permissions and CLI commands.

## Facts
- AWS account names can be updated via the AWS Management Console, AWS CLI, or AWS SDKs.
- Required IAM permissions for non-root users: account:GetAccountInformation and account:PutAccountName.
- For standalone accounts, the process involves navigating to 'Account' settings and selecting 'Update account name' under 'Account details'.
- In AWS Organizations, a management or delegated admin account can centrally update member account names.
- Changes can take up to four hours to propagate throughout the system.
- CLI command: aws account put-account-name --account-name ""New-Account-Name""

## Concepts
- AWS Account Management
- IAM permissions
- AWS Organizations
- AWS CLI
- account:PutAccountName

## Files
- `https://docs.aws.amazon.com/accounts/latest/reference/manage-acct-update-acct-name.html`

_Importance: 3 · Confidence: 1_
