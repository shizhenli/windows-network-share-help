---
title: "Network Credentials Prompt: Why the Correct Account Is Rejected Before Diagnosis"
description: "Stuck at the network credentials prompt where the correct account is rejected? Follow these targeted checks to isolate stored credentials, share permissions, and SMB settings before a controlled diagnosis."
seo_title: "Network Credentials Prompt Rejects Correct Account: Isolate the Cause"
seo_description: "Stuck at the network credentials prompt where the correct account is rejected? Follow these targeted checks to isolate stored credentials, share permissions, and SMB settings before a controlled diagnosis."
keywords:
  - "network credentials prompt"
date: 2026-12-19T11:14:12+08:00
publishDate: 2026-12-19T11:14:12+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open the shared folder from another LAN PC, type the correct account, and the **network credentials prompt** rejects it immediately, leaving you unable to proceed with a controlled diagnosis.

## Check Stored Credentials First

On the PC opening the share, open Credential Manager and inspect Windows Credentials. If an entry exists for the server name or IP, remove it. A stale entry with an old password is the most common reason the correct account is refused. After removal, reconnect and enter the credentials fresh. If the prompt now accepts them, the stored entry was the cause.

## Verify the Account Format and Share Permissions

Enter the username as SERVERNAME\Username or .\Username if the account is local to the sharing PC. On the sharing PC, right-click the folder, open Properties, then Sharing, and confirm the account is listed under Share Permissions with at least Read. Also check the Security tab for matching NTFS permissions. If the account is missing from either list, the rejection is permission-based, not a password error.

## Test SMB Directly

From the client PC, run `net use \\SERVER\Share /user:SERVER\Username` in Command Prompt. If it fails with system error 5, access is denied at the SMB layer. If it succeeds, the problem is in Explorer's cached session, so sign out and back in.

## Rollback Note

Before changing share or NTFS permissions, record the existing entries so you can restore them if access worsens. Re-add any removed Credential Manager entry if the original issue returns.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

If the rejection persists after these checks, [Ask for help](/#consult) with the exact error text and the account format you used.
