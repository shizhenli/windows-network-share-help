---
title: "SMB Share Access Denied: Fix Credentials Rejected by a Shared Folder"
description: "Step-by-step fix when a Windows shared folder rejects the correct account. Check stored credentials, share permissions, and SMB signing, then verify access."
seo_title: "SMB Share Access Denied: Fix Credentials Rejected by a Shared Folder"
seo_description: "Step-by-step fix when a Windows shared folder rejects the correct account. Check stored credentials, share permissions, and SMB signing, then verify access."
keywords:
  - "smb share access denied"
date: 2026-12-19T09:15:10+08:00
publishDate: 2026-12-19T09:15:10+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You are opening a shared folder from another LAN PC, but Windows keeps rejecting the correct account, so you cannot tell whether the problem is the password, the share, or a cached credential.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## Clear the stored credential first
Open Credential Manager on the client PC and remove any Windows Credentials entry for the server name or IP. Close File Explorer, reconnect, and enter the account as SERVERNAME\username or .\username if the account is local to the sharing PC. If the prompt now accepts the password, the old saved credential was the cause.

## Check share and NTFS permissions
On the sharing PC, right-click the folder, open Properties, Sharing, Advanced Sharing, Permissions. Confirm the account has Change or Read. Then open Security and confirm the same account has access there too. A correct password with missing share permission still produces **smb share access denied**, so both layers must allow the account.

## Confirm SMB signing and network profile
On both PCs, check that the network profile is Private and that file and printer sharing is enabled. On the client, open PowerShell as administrator and run Get-SmbClientConfiguration. If RequireSecuritySignature is True, the server must also require signing; a mismatch rejects valid credentials.

## Verification test
From the client, run net use \\SERVER\Share /user:SERVER\username in Command Prompt and enter the password when prompted. A message that the command completed successfully confirms the account works. If it still fails, note the exact error number before changing anything else.

## Rollback note
If you changed signing or permission settings and access worsens, restore the previous values and reconnect. For persistent rejection, [Ask for help](/#consult) with the exact error text and both PC names.
