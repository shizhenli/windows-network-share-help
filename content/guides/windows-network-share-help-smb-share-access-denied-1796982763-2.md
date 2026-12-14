---
title: "SMB Share Access Denied: Why the Correct Account Fails at the Credential Prompt"
description: "Correct account rejected when opening a Windows SMB share? Diagnose credential rejection at the prompt, test SMB directly, and restore access with a clear rollback."
seo_title: "SMB Share Access Denied: Fix Rejected Credentials on Windows LAN Share"
seo_description: "Correct account rejected when opening a Windows SMB share? Diagnose credential rejection at the prompt, test SMB directly, and restore access with a clear rollback."
keywords:
  - "smb share access denied"
date: 2026-12-14T09:15:04+08:00
publishDate: 2026-12-14T09:15:04+08:00
draft: false
categories:
  - "File Sharing"
category_slug: "file-sharing"
---

You open a shared Windows folder from another LAN PC, type the correct username and password, and the credentials are rejected before you can diagnose the cause.

![Windows File Explorer showing a network share and credential prompt](/images/service-detail-960.webp "Windows SMB share and credential verification")

## Check the credential format first
At the prompt, enter the account as `PCNAME\username` or `username@PCNAME`, not just `username`. If the share host is a workgroup machine, the local account name must match exactly. A rejected prompt after using the short name usually means Windows is resolving the wrong account scope.

## Confirm the account is allowed on the share
On the host PC, right-click the shared folder, open Properties, then Sharing, then Advanced Sharing, then Permissions. Confirm the account or its group is listed with at least Read. If it is missing, add it and apply. A correct password cannot override missing share permissions.

## Test SMB directly from the client
Open Command Prompt and run `net use \\HOST\Share /user:HOST\username *`. Enter the password when prompted. If this returns System error 5, the rejection is at SMB authentication, not File Explorer. If it connects, the issue is stored credentials in Explorer. This is the clearest way to isolate an **smb share access denied** result.

## Clear stale stored credentials
Run `net use * /delete` on the client, then open Credential Manager and remove entries for the host. Reconnect and enter the password again. Stale cached credentials often cause repeated rejection even when the password is correct.

## Verification test
After each change, run the `net use` command again. Success shows the connection listed; error 5 means authentication still fails. Do not proceed until this test passes.

## Rollback note
If you changed share permissions, record the original entries before editing. To recover, restore those entries exactly and remove any test account you added. If the problem persists, [Ask for help](/#consult).
