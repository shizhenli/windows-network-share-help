---
title: "SMB Share Access Denied: Fix Credential Rejection on a LAN Folder"
description: "Credentials rejected when opening a Windows LAN share? Follow these targeted checks to isolate SMB access denied and restore access."
seo_title: "SMB Share Access Denied: Fix Rejected Credentials on Windows LAN"
seo_description: "Credentials rejected when opening a Windows LAN share? Follow these targeted checks to isolate SMB access denied and restore access."
keywords:
  - "smb share access denied"
date: 2026-12-17T09:14:58+08:00
publishDate: 2026-12-17T09:14:58+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You are opening a shared Windows folder from another LAN PC, and the account you know is correct is rejected at the credential prompt.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## Check the exact error text
Read the full message. "Access is denied" means authentication succeeded but authorization failed. "The user name or password is incorrect" means the credential itself was rejected. These lead to different fixes, so do not skip this.

## Test the account locally on the host
On the PC sharing the folder, open Command Prompt and run `net user <account>`. Confirm the name is spelled exactly as entered at the prompt. If the account is a Microsoft account, the username is usually the email address, not the display name. A local account uses the PC name prefix, for example `PCNAME\username`.

## Check share and NTFS permissions
Right-click the folder, open Properties, then Sharing, then Advanced Sharing, then Permissions. Confirm the account is listed with at least Read. Then open the Security tab and confirm the same account has access there too. A missing entry in either place produces **smb share access denied** even with a valid password.

## Clear stored credentials
On the client PC, open Credential Manager, Windows Credentials, and remove any saved entry for the host's name or IP. Reconnect and enter the credentials manually.

## Verification test
From the client, run `net use \\HOST\Share /user:HOST\username` in Command Prompt. A success message confirms the credential path works. An error code here narrows the cause before you change more settings.

## Rollback note
Record any permission changes before applying them. If access worsens, restore the previous entries exactly.

If the rejection persists after these checks, [Ask for help](/#consult) with the exact error text and the results of the `net use` test.
