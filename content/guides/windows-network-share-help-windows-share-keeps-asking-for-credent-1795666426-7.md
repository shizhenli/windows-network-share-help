---
title: "Credentials Rejected on a Windows Share: Isolate the Stored Credential Before Resetting"
description: "When a Windows share rejects the correct account, isolate the stored credential, test SMB directly, and restore access without breaking other connections."
seo_title: "Credentials Rejected on a Windows Share: Isolate the Stored Credential Before Resetting"
seo_description: "When a Windows share rejects the correct account, isolate the stored credential, test SMB directly, and restore access without breaking other connections."
keywords:
  - "windows share keeps asking for credentials"
date: 2026-12-11T09:15:01+08:00
publishDate: 2026-12-11T09:15:01+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared folder on another LAN PC, type the correct username and password, and Windows rejects it anyway.

## Check the credential Windows is actually sending

On the PC opening the share, open Command Prompt and run `net use`. Look for the share path or server name. If an entry exists, Windows may be replaying an old password. Run `net use \\SERVERNAME\IPC$ /delete` for that server only, then reopen the share and enter the account again. If the prompt still rejects it, the problem is not the typed password.

## Confirm the account format

On the sharing PC, check the account name in Computer Management under Local Users and Groups. When prompted from the other PC, enter it as `SHARINGPC\username` or `username@sharingpc`. A bare username can resolve to the wrong local account. Also confirm the account is not locked or expired.

## Verify with a direct SMB test

From the client PC, run `net use \\SHARINGPC\ShareName /user:SHARINGPC\username *`. Enter the password at the prompt. If this succeeds, the share and account are fine and the failure is a stored credential in File Explorer. If it fails with system error 5, the account lacks share or NTFS permission, or the share name is wrong.

## Recovery note

Before deleting credentials, note any mapped drives that use the same server so you can reconnect them. If you changed share permissions during testing, restore the previous entries.

If the direct test also rejects the correct account, the remaining cause is usually permission or policy scope rather than the password.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult) with the exact error text and the `net use` output. This keeps the diagnosis controlled instead of resetting credentials blindly when **windows share keeps asking for credentials**.
