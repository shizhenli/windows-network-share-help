---
title: "Windows Share Credentials Rejected: Test SMB Directly to Confirm the Block"
description: "When the correct account is rejected opening a LAN share, test SMB directly to confirm the block before changing credentials or permissions."
seo_title: "Windows Share Credentials Rejected: Test SMB Directly to Confirm the Block"
seo_description: "When the correct account is rejected opening a LAN share, test SMB directly to confirm the block before changing credentials or permissions."
keywords:
  - "Windows Share Not Showing or Asking for Credentials: Test SMB Directly"
date: 2026-12-16T09:15:01+08:00
publishDate: 2026-12-16T09:15:01+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared folder from another PC, type the account you know is correct, and Windows rejects it — but you have not yet confirmed whether SMB itself is refusing the logon or something in File Explorer is. That distinction is the whole diagnosis, so test the protocol directly before touching accounts.

## Run a direct SMB test from the client

On the PC being rejected, open Command Prompt and run:

`net use \\SERVER\Share /user:SERVER\Username *`

Replace SERVER, Share, and Username with the real values. Enter the password at the prompt.

Read the result exactly:

- System error 5 (access denied): SMB received the credentials and refused them. The block is at the server — account name, password, or share/NTFS permission.
- System error 1326 (logon failure): the username or password is wrong as sent, or the account is disabled or locked.
- System error 53 or 67: the share name or server is wrong; credentials were never evaluated.
- The command succeeds: SMB accepts the account, so the rejection is coming from stored credentials or Explorer, not the share itself.

## Verify and recover

If the direct test succeeds but Explorer still rejects you, clear the cached entry with `net use \\SERVER\Share /delete`, then reopen the share and re-enter the password. If the test fails with error 5 or 1326, stop changing client settings and check the account on the server instead. This is the controlled step in **Windows Share Not Showing or Asking for Credentials: Test SMB Directly** — confirm the protocol result before editing permissions.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

If you need a second opinion on the error code, [Ask for help](/#consult).
