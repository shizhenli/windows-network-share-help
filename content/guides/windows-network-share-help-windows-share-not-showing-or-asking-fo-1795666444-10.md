---
title: "Credentials Rejected on a LAN Share? Test SMB Directly Before Changing Passwords"
description: "Correct account rejected when opening a Windows LAN share? Test SMB directly to isolate whether the failure is credential storage, SMB signing, or share permissions."
seo_title: "Windows Share Not Showing or Asking for Credentials: Test SMB Directly"
seo_description: "Correct account rejected when opening a Windows LAN share? Test SMB directly to isolate whether the failure is credential storage, SMB signing, or share permissions."
keywords:
  - "Windows Share Not Showing or Asking for Credentials: Test SMB Directly"
date: 2026-12-12T09:21:48+08:00
publishDate: 2026-12-12T09:21:48+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You are opening a shared folder from another LAN PC, and Windows rejects the account you know is correct. Before you reset another password, test SMB directly so you can see whether the rejection comes from the credential prompt, the SMB session, or the share itself. This is the controlled diagnosis for **Windows Share Not Showing or Asking for Credentials: Test SMB Directly**.

## Run the direct SMB test

On the client PC, open Command Prompt and run:

`net use \\SERVER\Share /user:SERVER\Username *`

Replace SERVER, Share, and Username with the real values. Enter the password when prompted.

## Read the exact result

- If it connects, the account and password are valid. The rejection is coming from stored credentials in Credential Manager or from File Explorer reusing an old session. Run `net use * /delete` and retry the share.
- If it returns System error 5, the account is being rejected at the SMB layer. Check the username format: use SERVER\Username, not just Username. Confirm the account is enabled on the host and has share and NTFS permissions.
- If it returns System error 53 or 67, the share name or server name is wrong, not the password.
- If it returns System error 86, the password is genuinely incorrect or the account is locked.

## Verify

After a successful direct connection, open the share in File Explorer. It should open without a prompt. If it prompts again, clear stored credentials and repeat the test.

## Rollback

If the test succeeds but Explorer still fails, run `net use * /delete /y` to remove test connections, then reconnect normally. If the direct test also fails, stop changing passwords and

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult) with the exact error number.
