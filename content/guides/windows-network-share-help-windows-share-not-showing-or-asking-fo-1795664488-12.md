---
title: "SMB Direct Test: When Windows Share Rejects Correct Credentials"
description: "Troubleshoot a Windows share that rejects the correct account by testing SMB directly. Isolate credential vs. share permission issues with step-by-step checks."
seo_title: "Windows Share Credentials Rejected? Test SMB Directly"
seo_description: "Troubleshoot a Windows share that rejects the correct account by testing SMB directly. Isolate credential vs. share permission issues with step-by-step checks."
keywords:
  - "Windows Share Not Showing or Asking for Credentials: Test SMB Directly"
date: 2026-12-01T11:14:07+08:00
publishDate: 2026-12-01T11:14:07+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You are trying to open a shared folder on another LAN PC, but Windows keeps rejecting the correct account, and you are stuck before any controlled diagnosis. Let's test SMB directly to see where the rejection actually happens.

## Check Basic SMB Connectivity
First, confirm the share is reachable. On the client PC, open Command Prompt and run `net view \\SERVERNAME`. If you get system error 5 (access denied), SMB is reachable but authentication is failing. If you get error 53 or 64, the server name or network path is wrong. This tells you whether to focus on credentials or connectivity.

## Test SMB with Explicit Credentials
Use `net use \\SERVERNAME\ShareName /user:SERVERNAME\Username` and enter the password when prompted. If it fails with system error 5, the account is being rejected at the SMB layer. If it succeeds, the problem is in how File Explorer is passing stored credentials. This is the core of **Windows Share Not Showing or Asking for Credentials: Test SMB Directly**.

## Verify Share and NTFS Permissions
On the server, right-click the shared folder, go to Properties > Sharing > Advanced Sharing > Permissions. Ensure the account has at least Read. Then check the Security tab for NTFS permissions. A missing NTFS entry will reject the account even if share permissions allow it.

## Verification Test
After adjusting permissions, run the `net use` command again. A successful connection with no error confirms the fix. Then open the share in File Explorer to verify.

## Rollback Note
If changes make things worse, remove any test mappings with `net use \\SERVERNAME\ShareName /delete` and restore previous permission entries from the folder's Security tab.

If the rejection persists,

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

[Ask for help](/#consult) with your exact error code and `net use` output.
