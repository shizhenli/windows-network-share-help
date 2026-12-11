---
title: "SMB Share Access Denied: Credentials Rejected – Fix the Account Mismatch"
description: "Credentials rejected when opening a Windows LAN share? Follow these checks to isolate the account mismatch and restore access."
seo_title: "SMB Share Access Denied: Credentials Rejected – Fix Account Mismatch"
seo_description: "Credentials rejected when opening a Windows LAN share? Follow these checks to isolate the account mismatch and restore access."
keywords:
  - "smb share access denied"
date: 2026-12-11T11:13:12+08:00
publishDate: 2026-12-11T11:13:12+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You are opening a shared folder from another LAN PC, and the correct account is rejected at the credentials prompt.

## Check the account name format

At the prompt, enter the username as `PCNAME\username` or `username@PCNAME`, where PCNAME is the sharing computer's name. A bare username can be resolved against the wrong machine. If the prompt still rejects it, move to the next check.

## Confirm the account exists and is enabled

On the sharing PC, open Computer Management > Local Users and Groups > Users. Double-click the account. Ensure 'Account is disabled' is unchecked. If the account is a Microsoft account, the local username may differ from the email address; use the local name shown here.

## Clear stored credentials on the client

On the PC opening the share, open Credential Manager > Windows Credentials. Remove any entry for the sharing PC's name or IP. Stale saved credentials are a common cause of an **smb share access denied** result even when the password is correct. Reopen the share and enter the credentials fresh.

## Verification test

From the client, run `net use \\PCNAME\Share /user:PCNAME\username` in Command Prompt. Enter the password when prompted. A message that the command completed successfully confirms the account works; an error 1326 or 5 means the account or password is still mismatched.

## Rollback note

If these changes do not help, re-add any credential you removed and re-enable the account if you disabled it. Record what you changed so you can reverse it.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

If the rejection persists after these checks, [ask for help](/#consult) with the exact error text and the account format you used.
