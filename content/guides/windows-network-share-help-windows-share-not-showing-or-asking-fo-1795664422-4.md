---
title: "Windows Share Not Showing or Asking for Credentials: Test SMB Directly When the Right Account Is Rejected"
description: "Fix a Windows share that rejects the correct account by testing SMB directly. Step-by-step checks to isolate credential rejection and restore access."
seo_title: "Windows Share Not Showing or Asking for Credentials: Test SMB Directly When the Right Account Is Rejected"
seo_description: "Fix a Windows share that rejects the correct account by testing SMB directly. Step-by-step checks to isolate credential rejection and restore access."
keywords:
  - "Windows Share Not Showing or Asking for Credentials: Test SMB Directly"
date: 2026-11-29T09:11:43+08:00
publishDate: 2026-11-29T09:11:43+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You are opening a shared folder from another LAN PC, and Windows rejects the account you know is correct.

## Confirm the share and account are reachable
On the PC hosting the folder, run `net share` in Command Prompt. The share name must appear. Then run `net user <account>` to confirm the account exists and is not locked out. If the share is missing, stop here and recreate it; credential testing is pointless.

## Test SMB directly from the client
On the PC being rejected, open Command Prompt and run `net use \\<host>\<share> /user:<host>\<account> *`. Enter the password when prompted. Read the result exactly: error 1326 means bad username or password; error 5 means the account authenticated but lacks share or NTFS permission; error 53 means the host or share name is wrong. This is the controlled diagnosis step in **Windows Share Not Showing or Asking for Credentials: Test SMB Directly**.

## Clear stored credentials and retest
If error 1326 appears despite a correct password, run `net use * /delete` and retry the command. Also open Credential Manager and remove any saved entry for the host. A stale saved credential is a common cause of rejection.

## Verification test
After clearing credentials, run the same `net use` command again. Success shows "The command completed successfully" and the share appears in `net use`. Then open the share in File Explorer without a prompt.

## Rollback and recovery
If the test fails, delete any partial mapping with `net use \\<host>\<share> /delete`. Re-enable any credential you removed only if you recorded it. If error 5 persists, check share and NTFS permissions on the host before changing anything else. For hands-on help,

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult).
