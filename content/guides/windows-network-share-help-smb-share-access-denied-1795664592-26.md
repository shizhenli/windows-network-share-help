---
title: "SMB Share Access Denied: Clear Stored Credentials and Verify the Account"
description: "Fix smb share access denied when the correct account is rejected. Clear stale credentials, check share and NTFS permissions, and verify with a direct SMB test."
seo_title: "SMB Share Access Denied: Clear Stored Credentials and Verify the Account"
seo_description: "Fix smb share access denied when the correct account is rejected. Clear stale credentials, check share and NTFS permissions, and verify with a direct SMB test."
keywords:
  - "smb share access denied"
date: 2026-12-07T11:14:04+08:00
publishDate: 2026-12-07T11:14:04+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared folder from another LAN PC, type the account you know is correct, and Windows rejects it immediately.

## Clear the stored credential first

Windows often reuses an old password for the same server name. On the PC that is being rejected, open Credential Manager, choose Windows Credentials, and remove any entry for the sharing PC's name or IP. Then reconnect and enter the account again. If the prompt still rejects it, the problem is on the sharing side, not the password you typed.

## Check the account and share permissions

On the sharing PC, confirm the account name exactly, including any domain or computer prefix. Open the folder's properties, go to Sharing, then Advanced Sharing, then Permissions, and confirm that account is listed with at least Read. Next check the Security tab and confirm the same account has NTFS access. A missing entry in either place produces the same rejection, so both must allow the account.

## Verify with a direct test

From the other PC, open Command Prompt and run net use \\\\SERVER\\ShareName /user:SERVER\Username. Enter the password when asked. A success message means the share and account now work. An error such as access denied confirms the rejection is still coming from permissions or the account itself, which is the expected **smb share access denied** result before diagnosis is complete.

## Roll back if needed

If a change makes things worse, re-add the original permission entry or restore the previous credential, then retest. Keep a note of what you changed so you can reverse it cleanly.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

If the rejection persists after these checks, [ask for help](/#consult) with the exact error text and the account name you used.
