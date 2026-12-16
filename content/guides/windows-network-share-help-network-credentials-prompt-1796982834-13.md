---
title: "Network Credentials Prompt: Fix the Rejected Account on a LAN Share"
description: "Troubleshoot a rejected account at the network credentials prompt when opening a Windows LAN share. Step-by-step checks, verification, and rollback."
seo_title: "Network Credentials Prompt: Fix the Rejected Account on a LAN Share"
seo_description: "Troubleshoot a rejected account at the network credentials prompt when opening a Windows LAN share. Step-by-step checks, verification, and rollback."
keywords:
  - "network credentials prompt"
date: 2026-12-16T11:14:08+08:00
publishDate: 2026-12-16T11:14:08+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared folder from another LAN PC, type the correct account, and Windows rejects it at the **network credentials prompt**. This article isolates that single failure before you change anything broad.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## Confirm the account format and scope
First, type the username as `PCNAME\username` (the sharing PC's name, not yours). If the account is a Microsoft account, use the email address instead. A local account on the sharing PC must exist there and have a password; blank passwords are often blocked for network logon. Check on the sharing PC under Computer Management > Local Users and Groups. If the account is disabled or has no password, that alone explains the rejection. Do not reset the password yet; note the result.

## Test SMB directly
On the client PC, open Command Prompt and run `net use \\SHARINGPC\Share /user:SHARINGPC\username`. Enter the password when asked. If it still fails, the problem is account or policy on the sharing PC, not File Explorer. If it succeeds, the stored credential in Credential Manager is stale: open Credential Manager > Windows Credentials and remove entries for that server, then retry the share.

## Check share and NTFS permissions
On the sharing PC, right-click the folder > Properties > Sharing > Advanced Sharing > Permissions. Confirm the account (or its group) has at least Read. Then check the Security tab for the same account. A missing entry in either place produces rejection even with a correct password.

## Verification test
After each change, repeat the `net use` command from a fresh Command Prompt. Success means no error and the drive maps. Then open the share in File Explorer and confirm access without a prompt.

## Rollback note
If a change makes things worse, re-add the removed Credential Manager entry or restore the previous permission entry. Record what you changed so you can reverse it.

If the rejection persists after these checks, [Ask for help](/#consult).
