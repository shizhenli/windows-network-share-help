---
title: "Windows Share Rejects Correct Credentials: Test SMB Directly to Confirm the Failure"
description: "When Windows rejects the correct account for a LAN share, test SMB directly to confirm the failure before changing credentials or permissions."
seo_title: "Windows Share Rejects Correct Credentials: Test SMB Directly to Confirm the Failure"
seo_description: "When Windows rejects the correct account for a LAN share, test SMB directly to confirm the failure before changing credentials or permissions."
keywords:
  - "Windows Share Not Showing or Asking for Credentials: Test SMB Directly"
date: 2026-12-09T09:15:10+08:00
publishDate: 2026-12-09T09:15:10+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared folder on another LAN PC, type the account you know is correct, and Windows rejects it before you can even begin a controlled diagnosis.

## Confirm the rejection with a direct SMB test

On the PC trying to connect, open Command Prompt and run:

`net use \\SERVER\Share /user:SERVER\Username`

Replace SERVER, Share, and Username with your actual values. Enter the password when prompted.

Read the result carefully. If you see System error 5 (access denied) or System error 1326 (logon failure), the credentials are being rejected at the SMB layer. That confirms the problem is authentication, not File Explorer or a missing share. If the command succeeds, the share is reachable and the issue is in how Explorer is presenting the prompt.

## Check the account name format

A common cause is the username format. Try the account as `SERVER\Username` and as `Username` alone. If the PC is on a workgroup, the local account on the sharing PC must match exactly. A Microsoft account email is not the same as the local username.

## Verify with a clean session

Run `net use * /delete` to clear existing connections, then repeat the direct test. If it now succeeds, a stored credential was overriding your input. If it still fails, the account itself is being rejected.

## Rollback note

If you changed permissions or account settings while testing, restore them before finishing. Removing a test connection with `net use \\SERVER\Share /delete` is safe and does not affect the share.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

For a guided review of the exact error, [ask for help](/#consult). This **Windows Share Not Showing or Asking for Credentials: Test SMB Directly** step keeps the diagnosis controlled and tells you whether to fix credentials or the connection.
