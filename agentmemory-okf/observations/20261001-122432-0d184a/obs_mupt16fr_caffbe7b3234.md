---
type: CommandRun
title: GitHub CLI authentication verified for user tgunr
description: Terminal checked gh auth status and gh api user login
resource: agentmemory://observation/obs_mupt16fr_caffbe7b3234
tags: ["GitHub CLI authentication", "gh auth status", "GitHub API personal access token scopes", "commandrun"]
timestamp: 2026-10-01T17:24:58.451018+00:00
source: agentmemory
session_id: 20261001_122432_0d184a
importance: 3
confidence: 1
---
# Summary

The GitHub CLI was verified to be authenticated as user tgunr on github.com using keyring storage. SSH is the configured protocol for git operations, and the token carries scopes including repo, read:org, gist, delete_repo, and admin:public_key. The API call confirming the login returned tgunr successfully with exit code 0.

## Facts
- gh auth status shows logged in to github.com account tgunr via keyring
- Active account: true; Git operations protocol: ssh
- Token scopes: admin:public_key, delete_repo, gist, read:org, repo
- gh api user --jq '.login' returned tgunr
- Exit code: 0, no error

## Concepts
- GitHub CLI authentication
- gh auth status
- GitHub API personal access token scopes

_Importance: 3 · Confidence: 1_
