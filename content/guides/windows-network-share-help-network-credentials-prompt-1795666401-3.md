---
title: "Network Credentials Prompt Rejects the Correct Account: Clear the Stale Cached Login"
description: "The network credentials prompt keeps rejecting the correct account when opening a LAN share. Clear stale cached credentials and verify access with a direct SMB test."
seo_title: "Network Credentials Prompt Rejects Correct Account: Fix Cached Login"
seo_description: "The network credentials prompt keeps rejecting the correct account when opening a LAN share. Clear stale cached credentials and verify access with a direct SMB test."
keywords:
  - "network credentials prompt"
date: 2026-12-09T11:14:08+08:00
publishDate: 2026-12-09T11:14:08+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared folder on another LAN PC, type the account you know is correct, and the **network credentials prompt** rejects it anyway.

## Check the cached credential first

Windows often reuses an old login for that server, so your new password never gets sent. Open Credential Manager, choose Windows Credentials, and look for entries containing the remote PC name or its IP. If one exists, expand it and select Remove. The result to expect: no saved entry remains for that host. If an entry stays, the old password will keep being retried.

## Confirm the account name format

On the sharing PC, check the exact username under Local Users. When you reconnect, enter it as REMOTEPC\username or username@REMOTEPC. A bare username can resolve to the wrong machine and be rejected even when the password is right.

## Verify with a direct connection

Open Command Prompt and run:

net use \\REMOTEPC\Share /user:REMOTEPC\username *

Enter the password at the prompt. If it connects, the cached credential was the cause. If access is denied, the account lacks share or NTFS permission, so add it on the sharing PC.

## Roll back safely

If clearing credentials locks out another working share, reconnect it once with the correct account and tick Remember my credentials. That restores the saved login without bringing back the bad one.

If the rejection persists after these checks, stop guessing and get a focused review:

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult).
