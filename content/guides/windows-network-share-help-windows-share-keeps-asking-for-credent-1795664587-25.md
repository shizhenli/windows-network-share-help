---
title: "Windows Share Keeps Asking for Credentials: Clear the Stored Login That Rejects the Correct Account"
description: "When a Windows share keeps asking for credentials and rejects the correct account, clear the stored login and test SMB directly to restore access."
seo_title: "Windows Share Keeps Asking for Credentials: Clear the Stored Login That Rejects the Correct Account"
seo_description: "When a Windows share keeps asking for credentials and rejects the correct account, clear the stored login and test SMB directly to restore access."
keywords:
  - "windows share keeps asking for credentials"
date: 2026-12-07T09:14:54+08:00
publishDate: 2026-12-07T09:14:54+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared folder on another LAN PC, type the correct username and password, and Windows immediately rejects them. This is a stored-credential conflict, not a wrong password.

## Check the Stored Credential First

Open Control Panel, then Credential Manager, then Windows Credentials. Look for an entry matching the remote PC's name or IP address. If one exists, expand it and choose Remove. The exact result to look for: after removal, the next connection attempt should show a fresh prompt rather than an instant rejection. If the entry reappears immediately after you remove it, a mapped drive or scheduled task is recreating it, so disconnect that drive before retrying.

## Test SMB Directly

Open Command Prompt and run: net use \\\\REMOTEPC\\Share /user:REMOTEPC\Username

Replace the placeholders with the actual PC name, share name, and account. Enter the password when prompted. If this succeeds, the share and account are fine and the problem was only the cached login. If it fails with system error 5, the account lacks share or NTFS permission on the host, so check the share permissions there.

## Verify and Recover

Reopen the share in File Explorer and confirm it opens without a prompt. If you removed a mapped drive earlier, reconnect it with net use and the same credentials. To roll back, simply re-add the credential in Credential Manager using the original username and password; no system setting is permanently changed by these steps.

If the rejection continues after clearing the credential and testing SMB directly, the cause is on the host side and needs a controlled review.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult) before changing share or policy settings. This is the point where most cases of **windows share keeps asking for credentials** are resolved, because the stale login is gone and the real permission state is visible.
