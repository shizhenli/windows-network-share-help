---
title: "SMB Share Access Denied: Credentials Rejected When Opening a Windows Folder Share"
description: "Credentials for a Windows folder share are rejected even with the correct account. Run a controlled SMB test, interpret the error, and recover safely."
seo_title: "SMB Share Access Denied: Credentials Rejected When Opening a Windows Folder Share"
seo_description: "Credentials for a Windows folder share are rejected even with the correct account. Run a controlled SMB test, interpret the error, and recover safely."
keywords:
  - "smb share access denied"
date: 2026-12-04T11:14:31+08:00
publishDate: 2026-12-04T11:14:31+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You are opening a shared folder from another LAN PC, and Windows rejects the account you know is correct, leaving you stuck at the credentials prompt.

## Confirm the Account and Share Path

First, on the sharing PC, open the folder's Properties > Sharing and note the exact share name. Then check that the account you are typing exists locally or on the domain and is listed under Share permissions or Security. A common trap is typing a Microsoft account email when the share expects a local name such as PCNAME\username. Use the local form and retype the password slowly, watching for Caps Lock.

## Test SMB Directly

On the client PC, open Command Prompt and run:

net use \\PCNAME\ShareName /user:PCNAME\username

Enter the password when prompted. Read the result precisely. System error 5 means access is denied, so the credential reached the server but permissions or policy refused it. System error 1326 means logon failure, pointing to a wrong password or unknown account. System error 53 means the share name or network path is wrong.

If error 5 appears, return to the sharing PC and verify the account has both Share and NTFS permissions. If error 1326 appears, reset the account password on the sharing PC and retry.

## Verify the Fix

Run the same net use command again. A message that the command completed successfully confirms the credential is accepted. Then open \\PCNAME\ShareName in File Explorer and confirm the folder contents appear without a prompt.

## Rollback Note

If a change makes things worse, remove the test connection with net use \\PCNAME\ShareName /delete, restore the previous permission entries, and reconnect. If the rejection persists after these checks, this is a persistent **smb share access denied** condition that needs a closer look at policy and credential storage;

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult).
