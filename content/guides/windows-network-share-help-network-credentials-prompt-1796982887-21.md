---
title: "Network Credentials Prompt: Why the Correct Account Is Rejected"
description: "Fix the network credentials prompt rejecting the correct account on a Windows LAN share. Step-by-step checks, verification test, and rollback note."
seo_title: "Network Credentials Prompt Rejects Correct Account: Fix"
seo_description: "Fix the network credentials prompt rejecting the correct account on a Windows LAN share. Step-by-step checks, verification test, and rollback note."
keywords:
  - "network credentials prompt"
date: 2026-12-17T11:14:10+08:00
publishDate: 2026-12-17T11:14:10+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You are opening a shared Windows folder from another LAN PC, and the **network credentials prompt** keeps rejecting the account you know is correct.

## Check the Credential Cache First

On the PC opening the share, open Control Panel > Credential Manager > Windows Credentials. Look for entries matching the server name or IP. If one exists, expand it and confirm the username format is `SERVERNAME\Username` or `IP\Username`. A stale entry saved with a different password will be sent silently and rejected. Remove it, then reopen the share.

## Verify the Account on the Host

On the PC sharing the folder, run `net user` in Command Prompt and confirm the account name is spelled exactly as entered. Then check the share permissions with `net share` and the folder's Security tab. The account must appear in both. If it is missing from either, add it with at least Read access.

## Test SMB Directly

From the client PC, open Command Prompt and run `net use \\SERVERNAME\ShareName /user:SERVERNAME\Username`. Enter the password when prompted. If this succeeds, the credentials are valid and the failure is in the saved prompt; if it fails with error 1326, the account or password is wrong at the host level. If it fails with error 5, permissions are the issue.

## Rollback Note

If you removed a credential entry and access worsens, recreate it in Credential Manager with the exact host and username, then retest. Record the original settings before changing share permissions so you can restore them.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

If the prompt still rejects the correct account after these checks, [Ask for help](/#consult) with the exact error code from `net use`.
