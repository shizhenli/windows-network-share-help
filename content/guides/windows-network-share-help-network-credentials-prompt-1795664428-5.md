---
title: "Network Credentials Prompt Rejects the Correct Account: Check the Stored Credential First"
description: "The network credentials prompt rejects the correct account when opening a LAN share. Check the stored Windows credential, test SMB directly, and recover safely."
seo_title: "Network Credentials Prompt Rejects the Correct Account: Check the Stored Credential First"
seo_description: "The network credentials prompt rejects the correct account when opening a LAN share. Check the stored Windows credential, test SMB directly, and recover safely."
keywords:
  - "network credentials prompt"
date: 2026-11-29T11:11:49+08:00
lastmod: 2026-11-29T21:24:16+08:00
publishDate: 2026-11-29T11:11:49+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared folder on another LAN PC, type the account and password you know are correct, and the **network credentials prompt** rejects them anyway.

## Check the stored credential first

Windows often reuses a saved credential for that server, and an old password overrides what you type. Open Credential Manager, choose Windows Credentials, and look for entries matching the remote PC name or its IP address. If one exists, expand it and compare the user name. A mismatched domain prefix, such as a local account saved as a domain account, causes rejection even with the right password. Remove only that entry, then reopen the share and enter the account again. If the prompt still rejects it, do not assume the fault is on the sharing PC: record the exact error code, the target name/IP, whether an existing SMB session is connected, and the SMB dialect in use.

## Confirm the account on the sharing PC

On the PC hosting the folder, check that the account exists, is not disabled, and has been granted share and NTFS permissions. Also confirm the account has a password; blank-password accounts are blocked for network logon by default. If the account was renamed, the old name in your credential entry will fail.

## Verification test

From the client PC, open Command Prompt and run `net use \\REMOTE-PC\ShareName /user:REMOTE-PC\Username`. Enter the password when asked. A success message confirms the credential and permissions work for that exact target. An access-denied error can come from host permissions, the account state, an existing SMB session, or a protocol/name mismatch; record the error code and run `net use` to list existing sessions. Compare the host name and IP target before concluding the host account is wrong.

## Rollback note

If removing the stored credential does not help, recreate it with `cmdkey /generic:REMOTE-PC /user:REMOTE-PC\Username /pass`, so you can restore the previous saved state. If the direct test also fails, stop changing client settings and record the error code, SMB session list, target name/IP, and host/account state before diagnosing the host.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult) if the rejection persists after both checks.
