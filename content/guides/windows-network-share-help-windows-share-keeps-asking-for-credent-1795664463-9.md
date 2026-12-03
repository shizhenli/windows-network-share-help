---
title: "Credentials Rejected on a Windows Share: Check the Account Before You Retry"
description: "When Windows rejects the correct account on a shared folder, stop retrying and verify the account name, stored credential, and share permissions in order."
seo_title: "Credentials Rejected on a Windows Share: Check the Account Before You Retry"
seo_description: "When Windows rejects the correct account on a shared folder, stop retrying and verify the account name, stored credential, and share permissions in order."
keywords:
  - "windows share keeps asking for credentials"
date: 2026-12-01T09:14:24+08:00
publishDate: 2026-12-01T09:14:24+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared folder on another LAN PC, type the account you know is right, and Windows rejects it and prompts again.

## Confirm the exact account format
On the PC hosting the folder, open Settings > Accounts and note the full user name. If it is a local account, the sign-in name is usually the PC name followed by a backslash and the user name, for example DESKTOP-01\alex. If it is a Microsoft account, use the email address. Type that exact string in the credentials box, including the backslash. A bare user name can be rejected even when the password is correct.

## Clear the stored credential
On the PC opening the share, open Control Panel > Credential Manager > Windows Credentials. Find any entry for the host PC name or its IP address and remove it. Windows may be resending an old password. Reopen the share and enter the account again. If the prompt still returns, this is the point where a **windows share keeps asking for credentials** because the stored entry was not the only cause.

## Check share and NTFS permissions
On the host PC, right-click the folder, choose Properties > Sharing > Advanced Sharing > Permissions, and confirm the account is listed with at least Read. Then check the Security tab for the same account. A missing entry on either tab produces a rejection that looks like a bad password.

## Verification test
From the second PC, open Command Prompt and run: net use \\HOSTPC\ShareName /user:HOSTPC\alex. Enter the password when asked. A message that the command completed successfully means the account works and the earlier failure was the stored credential or the typed format.

## Rollback note
If you changed permissions while testing, return them to the previous entries before you finish. If the account is still rejected after all three checks,

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult) with the exact account string and the error text.
