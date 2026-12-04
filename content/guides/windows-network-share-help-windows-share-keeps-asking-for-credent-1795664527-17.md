---
title: "Windows Share Keeps Asking for Credentials: Fix the Rejected Account"
description: "Fix a Windows LAN share that rejects the correct account at the credentials prompt. Check stored credentials, SMB signing, and share permissions with clear tests."
seo_title: "Windows Share Keeps Asking for Credentials: Fix Rejected Account"
seo_description: "Fix a Windows LAN share that rejects the correct account at the credentials prompt. Check stored credentials, SMB signing, and share permissions with clear tests."
keywords:
  - "windows share keeps asking for credentials"
date: 2026-12-04T09:14:39+08:00
publishDate: 2026-12-04T09:14:39+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

**windows share keeps asking for credentials**. You open a shared folder on another LAN PC, type the correct username and password, and Windows rejects it—so the share keeps asking for credentials.

## Check the stored credential first
On the PC opening the share, open Credential Manager and look under Windows Credentials. If an entry exists for the remote PC name or IP, delete it. Then reopen the share and enter the account again. If the prompt now accepts the account, the old cached entry was the cause.

## Confirm the account format
At the prompt, enter the remote PC name followed by a backslash and the username, for example PC2\User. If the remote machine is domain-joined, use DOMAIN\User. A local account entered without the machine prefix is often rejected even when the password is right.

## Check share and NTFS permissions
On the hosting PC, open the folder properties, Sharing tab, Advanced Sharing, Permissions. Confirm the account or its group has Change or Read. Then check the Security tab and confirm the same account has access. If the account is missing from either list, add it and retry.

## Verification test
From the client PC, open Command Prompt and run: net use \\PC2\Share /user:PC2\User. Enter the password when prompted. A message that the command completed successfully confirms the account works. If it still fails, the rejection is on the host side, not the client.

## Rollback note
If a change makes access worse, remove any credential entry you added in Credential Manager and restore the previous share permission entries. Reconnect with net use /delete before retrying.

If the rejection persists after these checks, the cause may be SMB signing or a policy mismatch.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult) with the exact error text.
