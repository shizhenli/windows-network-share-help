---
title: "Windows Share Invisible to Another PC: Test SMB Directly Before Changing Permissions"
description: "When a Windows shared folder is invisible to another LAN PC, test SMB directly to isolate the cause before changing permissions or network settings."
seo_title: "Windows Share Invisible to Another PC? Test SMB Directly First"
seo_description: "When a Windows shared folder is invisible to another LAN PC, test SMB directly to isolate the cause before changing permissions or network settings."
keywords:
  - "Windows Share Not Showing or Asking for Credentials: Test SMB Directly"
date: 2026-12-14T11:14:12+08:00
publishDate: 2026-12-14T11:14:12+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You have shared a folder on one Windows PC, but the other computer cannot see it in File Explorer or by UNC path, and you want to fix this without guessing.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## Check the share exists and is reachable

On the sharing PC, open Command Prompt and run `net share`. Confirm your folder appears with its share name. If it is missing, the share was not created or was removed; recreate it from Folder Properties > Sharing. Next, on the other PC, open Command Prompt and run `ping <sharing-PC-IP>`. A reply means basic network reachability is fine; a timeout means you have a network or firewall problem, not a share problem.

## Test SMB directly

Still on the other PC, run `net use \\<sharing-PC-IP>\<share-name> /user:<sharing-PC>\<username>`. Enter the password when prompted. This is the controlled **Windows Share Not Showing or Asking for Credentials: Test SMB Directly** step. Interpret the result exactly: if it succeeds, SMB and credentials work, so the issue is Explorer discovery or a stale cached connection. If it fails with system error 53, the share name or SMB service is the problem. Error 5 means permissions. Error 64 means the network path is unavailable. If it prompts for credentials repeatedly, the account or stored credential is wrong.

## Verify and recover

After a successful `net use`, open `\\<sharing-PC-IP>\<share-name>` in Explorer; the folder should appear. To roll back, run `net use \\<sharing-PC-IP>\<share-name> /delete` so you do not leave a broken mapping. If the direct test fails, note the exact error before changing firewall or permission settings. For help interpreting the result, [Ask for help](/#consult).
