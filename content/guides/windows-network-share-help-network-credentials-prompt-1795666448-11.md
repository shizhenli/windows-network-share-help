---
title: "Network Credentials Prompt: Why the Correct Account Is Rejected and How to Fix It"
description: "Fix the Windows network credentials prompt that rejects the correct account when opening a LAN share. Step-by-step checks, verification test, and rollback note."
seo_title: "Network Credentials Prompt Rejects Correct Account: Fix Windows Share Login"
seo_description: "Fix the Windows network credentials prompt that rejects the correct account when opening a LAN share. Step-by-step checks, verification test, and rollback note."
keywords:
  - "network credentials prompt"
date: 2026-12-12T11:21:41+08:00
publishDate: 2026-12-12T11:21:41+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You are opening a shared Windows folder from another LAN PC, and the **network credentials prompt** keeps rejecting the correct account. This article isolates that specific rejection so you can confirm whether the cause is stored credentials, account format, or share permissions.

## Check Stored Credentials First

Open Credential Manager on the client PC and look under Windows Credentials for entries matching the server's name or IP. If an old entry exists, delete it. Then reopen the share. Result to interpret: if the prompt now accepts the account, the stored credential was stale. If it still rejects, move on.

## Verify the Account Format

At the prompt, enter the username as SERVERNAME\Username or .\Username if the account is local to the sharing PC. Avoid just the plain username. Result to interpret: if the domain-prefixed format works, the plain name was being resolved to the wrong machine.

## Confirm Share and NTFS Permissions

On the sharing PC, right-click the folder, open Properties, and check both the Sharing tab and the Security tab. The account must appear in both with at least Read. Result to interpret: if the account is missing from Security, the share-level permission alone is not enough and access will be denied.

## Verification Test

From the client, open Command Prompt and run: net use \\SERVER\Share /user:SERVER\Username. Enter the password when asked. A message that the command completed successfully confirms the account works outside File Explorer. If it fails with system error 5, permissions or policy are still blocking.

## Rollback Note

If you changed permissions or deleted credentials and need to undo it, re-add the original Credential Manager entry and restore the previous Security tab entries. Keep a note of the original settings before editing.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

If the rejection persists after these checks, [ask for help](/#consult) with the exact error text and the account format you used.
