---
title: "Correct Account Rejected by Windows Share? Test SMB Directly Before Changing Permissions"
description: "When Windows rejects the correct account for a shared folder, test SMB directly to isolate whether the problem is stored credentials, the share itself, or network authentication."
seo_title: "Correct Account Rejected by Windows Share? Test SMB Directly Before Changing Permissions"
seo_description: "When Windows rejects the correct account for a shared folder, test SMB directly to isolate whether the problem is stored credentials, the share itself, or network authentication."
keywords:
  - "Windows Share Not Showing or Asking for Credentials: Test SMB Directly"
date: 2026-12-05T09:14:23+08:00
publishDate: 2026-12-05T09:14:23+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You are opening a shared folder from another LAN PC, enter the correct username and password, and Windows still rejects the credentials. Before you change permissions or recreate the share, test SMB directly to see where authentication actually fails.

## Check the share from the host first

On the PC hosting the folder, open Command Prompt and run `net share`. Confirm the share name appears and note its path. Then run `net use \\localhost\ShareName /user:YourPC\YourUsername`. If this succeeds locally, the share and account are valid; the failure is in how the remote PC authenticates. If it fails locally, fix the share or account on the host first.

## Test SMB from the client PC

On the PC that is rejected, open Command Prompt and run `net use \\HostPC\ShareName /user:HostPC\Username`. Enter the password when prompted. Read the result exactly:

- System error 5 means the account is authenticated but lacks share or NTFS permission.
- System error 1326 means the username or password is wrong from this client, often due to a cached credential.
- System error 53 means the share name or network path is wrong.

If error 1326 appears, run `net use * /delete` to clear stored connections, then retry. This is your verification test: a successful `net use` proves SMB and credentials work, so the problem is File Explorer's cached session.

## Rollback and recovery

If clearing connections makes things worse, reconnect with `net use \\HostPC\ShareName /user:HostPC\Username` and re-enter the password. Do not delete the share or change NTFS permissions until the direct SMB test gives a clear error code. For a guided diagnosis of the rejected credentials, [ask for help](/#consult).

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

Once direct SMB succeeds, reopen the share in File Explorer. If it still rejects the account, disconnect the mapped drive and reconnect it. This **Windows Share Not Showing or Asking for Credentials: Test SMB Directly** approach keeps your changes reversible and points to the exact layer that is rejecting the correct account.
